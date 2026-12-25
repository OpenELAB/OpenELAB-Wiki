---
description: >-
  Deployment and commissioning guide for the WisMesh Repeater Mini V2, focused
  on workbook row 59 and the RAK10728 22 dBm variant: solar mounting, deep-sleep
  wake procedure, external LoRa antenna, Mesht
keywords:
  - WisMesh Repeater Mini V2
  - RAK10728
  - RAK10729
  - Meshtastic repeater
  - solar Meshtastic repeater
  - WisMesh repeater RAK10728
  - RAK10728 firmware
  - RAK10729 firmware
  - Meshtastic LoRa repeater
  - solar LoRa repeater
  - WisBlock Meshtastic Starter Kit
  - RAK4631 Meshtastic
  - Unify enclosure solar panel
  - RAK10728 22 dBm
  - RAK10729 30 dBm
  - outdoor Meshtastic node
  - Meshtastic firmware UF2
  - solar repeater installation
---

# WisMesh Repeater Mini V2 RAK10728: Solar Meshtastic Repeater Setup and Firmware

{% hint style="info" %}
**Exact variant and workbook mapping:** Workbook row 59, labelled “WisMesh Repeater Mini V2”, maps to the **RAK10728 WisMesh Repeater Mini V2** with a maximum LoRa transmit power of **22 dBm** and optional GPS. The family also includes the **RAK10729 WisMesh Repeater Mini V2 HP** at 1 W / 30 dBm, which has **no GPS**. Confirm the variant on the device label and order before applying firmware or planning RF coverage. The reviewed official pages do not publish an ingress-protection rating, solar-panel wattage, temperature range or current-consumption figure, so those values should not be assumed.
{% endhint %}

### What the WisMesh Repeater Mini V2 is — and what it is not

The WisMesh Repeater Mini V2 is a ready-to-use, solar-powered Meshtastic repeater intended to extend the range of an off-grid LoRa mesh. RAKwireless describes it as a combination of a WisBlock Meshtastic Starter Kit, a 3200 mAh battery and a Unify enclosure with a solar panel. It arrives assembled with the battery connected and is shipped in deep sleep to limit self-discharge during transport. It has an internal BLE antenna for phone configuration and an external LoRa antenna for mesh traffic, and it is designed for outdoor deployment with no field wiring.

It is **not** a LoRaWAN gateway, a cellular repeater, a Wi-Fi access point or a general-purpose solar power supply. It does not connect to TTN, ChirpStack or AWS IoT Core. It operates in a Meshtastic mesh, where nodes forward encrypted packets according to channel, role, hop and radio settings. It is also not the RAK10724 battery-powered WisMesh booster kit and it is not a generic RAK4631 development board. Flashing generic RAK4631 firmware or treating the repeater as a universal Meshtastic board will remove the product-specific behaviour that RAKwireless expects for this enclosure, power path and optional display configuration.

| Question                | Answer for the WisMesh Repeater Mini V2                                  | Planning consequence                                                       |
| ----------------------- | ------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| Product family          | Solar-powered Meshtastic repeater                                        | Design it as part of a LoRa mesh, not a LoRaWAN network                    |
| Workbook row 59 variant | RAK10728, 22 dBm maximum, optional GPS                                   | State this model in quotations, asset registers and firmware selection     |
| Second variant          | RAK10729 HP, 1 W / 30 dBm, no GPS                                        | Do not assume GPS or the same firmware file                                |
| Core hardware           | WisBlock Meshtastic Starter Kit                                          | It is a purpose-built RAK product, not a bare module                       |
| Energy source           | Solar panel in a Unify enclosure plus internal 3200 mAh battery          | Site and panel orientation strongly affect availability                    |
| Configuration           | BLE through the Meshtastic Android/iOS app; USB Web client or Python CLI | A phone or computer is required; the unit is not configured out of the box |
| Transport state         | Fully assembled, battery connected, deep sleep                           | A USB connection to a computer is needed to initiate automatic wake-up     |
| Antenna arrangement     | Internal BLE antenna; external LoRa antenna                              | Fit the LoRa antenna properly before power-up                              |
| Enclosure               | Unify enclosure with solar panel                                         | Keep it closed; opening risks water ingress                                |
| Firmware                | Pre-flashed Meshtastic; variant-specific UF2 files                       | Never use generic RAK4631 firmware                                         |
| GPS                     | Optional accessory on RAK10728; unsupported on RAK10729                  | Check the label and fitted hardware before configuring position            |
| Mounting                | Pole, wall and other options using Unify enclosure accessories           | Mounting hardware is not fully specified in the reviewed pages             |

### Variant selection: RAK10728 versus RAK10729 HP

The two V2 variants share the solar repeater concept but differ in transmit power and GPS support. RAKwireless states that the RAK10728 supports a maximum of 22 dBm and includes GPS as an optional accessory. The RAK10729 1 W supports a maximum of 30 dBm and does not support GPS, which the documentation associates with longer battery life.

| Attribute                                   | RAK10728 — workbook row 59                                 | RAK10729 — WisMesh Repeater Mini V2 HP                            |
| ------------------------------------------- | ---------------------------------------------------------- | ----------------------------------------------------------------- |
| Maximum LoRa transmit power                 | 22 dBm                                                     | 30 dBm (1 W)                                                      |
| Approximate linear RF power at those maxima | About 158 mW                                               | 1,000 mW                                                          |
| GPS                                         | Optional accessory                                         | Not supported                                                     |
| GPS battery-life implication                | GPS adds load if fitted and active                         | No GPS path, intended for longer battery life                     |
| Standard firmware pattern                   | `firmware-rak_wismesh_repeater_mini-w.x.yy.zzzzzz.uf2`     | `firmware-rak_wismesh_repeater_mini_hp-w.x.yy.zzzzzz.uf2`         |
| E-Ink display firmware                      | Use the E-Ink-specific build if a RAK14000 is fitted       | Use the E-Ink-specific build if a RAK14000 is fitted              |
| Typical selection reason                    | Lower power/regulatory margin, optional location reporting | Longer reach where 30 dBm is lawful and extra energy is available |
| Workbook row mapping                        | Yes — row 59                                               | No — separate variant                                             |

The 22 dBm and 30 dBm figures are conducted transmit-power classes, not a complete link budget. Antenna gain and cable loss change the effective radiated power, and regional rules may impose limits well below 30 dBm. The gain of the supplied external LoRa antenna, cable loss, EIRP limit and permitted duty cycle were not published in the reviewed pages. A 30 dBm radio can therefore be unsuitable for a region even if the hardware supports it. Check the current Meshtastic regional plan, local radio regulations and the exact antenna before choosing the HP model or setting maximum power.

### What changed from the Mini Repeater V1 to V2

RAKwireless provides a direct comparison in the V2 overview. The changes explain why a V1 procedure or firmware file should not be applied blindly to a V2 unit.

| Feature                     | Mini Repeater V1        | Mini Repeater V2                                              | Deployment significance                               |
| --------------------------- | ----------------------- | ------------------------------------------------------------- | ----------------------------------------------------- |
| Maximum LoRa transmit power | Only 22 dBm             | Two variants: RAK10728 at 22 dBm and RAK10729 at 1 W / 30 dBm | More model-choice and regulatory complexity           |
| Battery mounting adhesive   | 3M 1600T                | 3M VHB                                                        | More reliable battery fixing according to RAKwireless |
| USB/Type-C waterproofing    | Rubber on the enclosure | Dedicated waterproof connector with easier USB access         | Improved waterproofing and service access             |
| GPS                         | Not supported           | Optional on RAK10728; not supported on RAK10729               | GPS must not be assumed for every V2                  |
| Firmware identity           | V1-specific history     | V2-specific RAK10728 and RAK10729 HP files                    | Confirm filename before flashing                      |

The V2 USB arrangement is a service improvement, but it does not make the enclosure safe to open in wet or dusty conditions. The dedicated connector is accessed at the side of the enclosure according to the quickstart figures. Remove the rubber plug as shown, use the USB port for configuration or charging, and refit the plug carefully after use. Do not leave the plug dangling in rain and do not open the lid merely to reach the USB socket.

### Official construction, interfaces and hardware limits

| Item            | Official description                                                      | Practical interpretation                                                                                   |
| --------------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Core module     | WisBlock Meshtastic Starter Kit                                           | Pre-flashed Meshtastic platform with RAK-specific firmware target                                          |
| Battery         | 3200 mAh internal battery                                                 | Capacity is stated; battery voltage, chemistry and protection details are not stated in the reviewed pages |
| Enclosure       | Unify enclosure with solar panel                                          | Outdoor-oriented, waterproof in product wording; no IP number is published                                 |
| BLE antenna     | Internal BLE antenna                                                      | Phone app connects over BLE; enclosure and mounting position affect range                                  |
| LoRa antenna    | External LoRa antenna                                                     | Must be plugged in properly before power-up                                                                |
| Mounting        | Pole, wall and other locations using Unify enclosure mounting accessories | Check the accessory kit for the intended mast/wall interface                                               |
| USB             | Dedicated USB connector behind side rubber plug                           | Used for wake-up, USB configuration and battery charging                                                   |
| Solar charging  | Mount with solar panel facing direct sunlight without shadow              | No panel wattage, charger type, charge current or charge-time figure is published                          |
| Transport state | Assembled, battery connected, deep sleep                                  | Connect to a computer over USB to wake it before BLE setup                                                 |
| Display option  | RAK14000 WisBlock E-Ink Display supported only with E-Ink firmware        | Confirm display presence before choosing a firmware file                                                   |

### Images and physical references

![WisMesh Repeater Mini V2 solar-powered Meshtastic repeater in a waterproof Unify enclosure](https://images.docs.rakwireless.com/meshtastic/wismesh-repeater-mini.png)

_WisMesh Repeater Mini V2. The integrated solar panel, outdoor enclosure, external LoRa antenna and compact repeater form factor are the main physical planning elements. Source: RAKwireless WisMesh Repeater Mini V2 overview._

![Removing the rubber plug on the side of the WisMesh Repeater Mini V2 enclosure](https://images.docs.rakwireless.com/meshtastic/wismesh-repeater-mini-v2/quickstart/hubv2-mini-usb-plug-1.png)

_WisMesh Repeater Mini V2 USB access, step 1. Remove the rubber plug at the side of the enclosure as shown in the official quickstart. Source: RAKwireless WisMesh Repeater Mini V2 quickstart._

![Accessing the USB port inside the WisMesh Repeater Mini V2 enclosure](https://images.docs.rakwireless.com/meshtastic/wismesh-repeater-mini-v2/quickstart/hubv2-mini-usb-plug-2.png)

_WisMesh Repeater Mini V2 USB access, step 2. The dedicated USB port is used to wake the unit from deep sleep, configure it over USB or charge the battery. Refit the plug and keep the enclosure closed after service. Source: RAKwireless WisMesh Repeater Mini V2 quickstart._

### Package contents and what the reviewed pages do not state

The official quickstart prerequisite lists only the WisMesh Repeater Mini V2, and the overview says the unit is built from the WisBlock Meshtastic Starter Kit, a 3200 mAh battery and a Unify enclosure with solar panel. The quickstart also says the unit comes fully assembled with the battery already connected and refers to an external LoRa antenna that must be properly plugged in. The reviewed pages do not publish a tabulated packing list, antenna gain, mounting-bracket contents, screw sizes, mast diameter, cable length or a formal IP rating.

| Item                             | Evidence in reviewed pages                                               | Procurement/checklist note                                             |
| -------------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| Assembled repeater               | Stated: built from starter kit, battery and enclosure                    | Confirm the exact variant label                                        |
| 3200 mAh battery                 | Stated                                                                   | Do not assume a spare battery is included                              |
| Unify enclosure with solar panel | Stated                                                                   | Panel wattage is not published                                         |
| External LoRa antenna            | Stated and must be fitted before power-up                                | Gain, connector type and band variant are not given in these pages     |
| USB cable                        | Not confirmed in a packing list                                          | Source a suitable data-capable cable for wake-up and USB configuration |
| Mounting hardware                | Multiple mounting options described, with reference to Unify accessories | Confirm the pole/wall kit against the final installation               |
| GPS accessory                    | Optional on RAK10728 only                                                | Not standard unless explicitly ordered                                 |
| RAK14000 E-Ink Display           | Optional, with special firmware requirement                              | Confirm whether it is fitted before flashing                           |

### Site survey and positioning

A solar repeater works only when both the radio path and the energy path are viable. Survey the radio side and the solar side separately before mounting. For radio, identify the coverage gap, the nearby Meshtastic nodes, the expected direction and height, the terrain and the obstruction geometry. For solar, identify the sunniest position on the structure, check shading at several times of day and in different seasons, and look for future tree growth or new equipment. Do not hide the panel behind a parapet or under a roof overhang merely to keep the radio high.

Choose a mounting height and orientation that keep the enclosure and antenna clear of large metal surfaces and the panel exposed to direct sun. In general, a panel in the northern hemisphere is oriented toward the south and one in the southern hemisphere toward the north, with tilt adjusted to the site latitude and season; this is general solar practice, not a manufacturer-specified RAK figure. The official quickstart's hard requirement is simpler: face the solar panel toward direct sunlight with no shadow. Verify the actual sun path for the site rather than copying a compass heading from another installation.

| Survey question                        | Good answer                                                                   | Warning sign                                                   |
| -------------------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Is the panel in direct sun?            | Clear exposure around midday and for as much of the day as practical          | Trees, walls, roof edges or masts cast shadows                 |
| Is the radio in a useful position?     | Elevated, clear of dense metal, with line of sight to the mesh where possible | Inside a metal cabinet, behind a large dish or below a parapet |
| Is the mount serviceable?              | Safe access for inspection without opening the enclosure unnecessarily        | Requires climbing in wet weather or removing fixed cladding    |
| Is the location secure?                | Resistant to casual removal, tampering and water pooling                      | Loose straps, drip lines, animal access or vibration           |
| Is the external antenna protected?     | Properly seated and mechanically clear of damage                              | Connector bending under the lid, cable strain or impact        |
| Is the GPS position useful, if fitted? | Clear sky view                                                                | Under metal roof, dense foliage or deep wall recess            |

### Installation and commissioning sequence

#### Step 1 — Confirm the variant, identity and firmware before climbing

On the bench, read the label and record whether the unit is RAK10728 (22 dBm, optical GPS option) or RAK10729 HP (30 dBm, no GPS). Photograph the label and the antenna marking with secrets omitted. Confirm that the delivered accessory set matches the order. Do not assume that a generic “Repeater Mini V2” box contains the 22 dBm or HP variant. If the asset register uses firmware-based naming, match the whole unit to the correct filename pattern before any update.

#### Step 2 — Inspect the enclosure, antenna, solar panel and USB plug

Inspect the solar panel for cracks or delamination, the enclosure for deformities or damaged seals, the external LoRa antenna and connector for damage, and the side USB plug for correct seating. The quickstart warning is explicit: keep the unit closed at all times. Do not open the lid unless a defined service task requires it; if it is opened, reassemble the lid correctly to prevent water ingress. Check that the antenna is plugged in properly before powering up. A loose LoRa antenna can reduce range, detune the radio or create a high VSWR condition.

#### Step 3 — Wake the unit from deep sleep over USB

The unit is shipped with the battery connected in deep sleep. Connect it to a computer using a suitable USB cable to initiate automatic wake-up. RAKwireless warns that without this step the device will not advertise over BLE and cannot be set up. Remove the side rubber plug as shown in the quickstart, access the USB port, connect the cable and wait for the device to wake. Confirm that the computer sees the device and that BLE becomes discoverable before proceeding. Refit the rubber plug carefully when USB is no longer needed.

#### Step 4 — Charge or confirm the battery before firmware work

Charge the battery through the USB port or by placing the panel in direct sunlight with no shadow. The source does not publish a LED code, a full-charge indication or a minimum state of charge for flashing. Use the Meshtastic device screen or app, if available, to confirm a stable power state; otherwise allow a conservative charging period. Do not start a firmware update from a deeply discharged or unstable battery. Keep the unit in a dry place during bench charging, even though the deployed enclosure is described as waterproof.

#### Step 5 — Configure the Meshtastic region and radio settings

Install the current Meshtastic Android or iOS app and connect over BLE, or use the Web client/Python CLI over USB. Follow the official Meshtastic configuration guidance and RAKwireless's Meshtastic Basic Device Setup. In the app, confirm the regulatory region first, then the channel/network settings, device role, LoRa settings and telemetry/position settings. For a repeater installation, select the repeater role and configure only functions the site actually needs. A repeater should not be made a redundant position source unless GPS is fitted and useful; the RAK10729 has no GPS, and GPS on the RAK10728 is optional and should be configured to the deployment's power budget.

#### Step 6 — Set a channel plan and security

Load the correct channel name, key and primary/secondary channel configuration for the mesh. Use a private pre-shared key for closed networks and do not publish it in screenshots, tickets or public documentation. Confirm the region, modem preset, frequency slot, hop limit and transmit power with the network owner. Avoid maximum TX power when a lower setting closes the link: lower power reduces battery demand, can improve coexistence and makes regional EIRP compliance easier. Do not assume that the app's default channel is appropriate for a production or emergency network.

#### Step 7 — Verify radio operation before mounting

With the external LoRa antenna connected, test the repeater from another Meshtastic node on the bench or a short walk. Confirm that the node is visible, that messages traverse the expected number of hops, and that the repeater is not creating a routing loop or excessive traffic. Check the device's own status screen/app for battery voltage, GPS state if fitted, channel and firmware. If the unit already has a RAK14000 E-Ink Display fitted, confirm that the displayed behaviour matches the E-Ink-specific firmware; do not deploy it with the standard file merely because the display shows something.

#### Step 8 — Mount the enclosure, aim the panel and secure the antenna

Use a pole, wall or other mount supported by the WisBlock Unify enclosure accessories. Secure the enclosure so that wind cannot rotate it away from the sun and so that the solar panel cannot hit the mast, roof or antenna. Keep the lid closed. Position the external LoRa antenna so that it is vertical, clear of metal and protected from impact; route it so that water runs away from the connector rather than into it. Tighten mounting fasteners to a sensible mechanical standard without crushing the plastic enclosure. Confirm that the side USB plug is fully seated.

#### Step 9 — Apply solar charging and observe the first deployment day

Mount the panel facing direct sunlight with no shadow. Do not cover the panel with the antenna, mounting bracket or safety signage. Allow the repeater to operate through at least one full day-night cycle and check that the battery state remains healthy. A unit that looks healthy at noon may fail after a cloudy night if the panel is shaded for part of the day. Record the first-day battery trend, the solar exposure and any mesh performance observations. If the battery falls continuously in clear weather, investigate shading, panel damage, USB load, firmware settings or a hardware fault.

#### Step 10 — Validate the mesh and document the installation

Test from multiple nodes, not just one phone beside the repeater. Confirm that packets traverse the intended route, that other repeaters and routers have not been pushed into a loop, and that the location and channel plan are correct. Record coordinates, photos before closing the service access, serial/model, firmware filename, channel/key reference (never the secret itself), antenna, mount, panel orientation, height, output power and commissioning date. Leave the enclosure closed and the USB plug fitted.

### Meshtastic configuration checklist

RAKwireless does not replace the Meshtastic documentation; the quickstart explicitly directs users to the Meshtastic Getting Started and Basic Device Setup material. The exact labels in the mobile app and Web client move between versions, so the following checklist focuses on decisions rather than hard-coded screen names. Confirm menu names in the current client.

| Configuration area        | What to decide                                                              | Verification                                                                               |
| ------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Device role               | Use the repeater role for a dedicated forwarding node                       | Confirm that the role is not set to an unintended client or router mode                    |
| Region                    | The legal frequency plan for the deployment country                         | Confirm all nodes share the same region; test that the unit transmits on the expected plan |
| Channel and key           | Private or shared mesh channel, suitable PSK                                | Never publish the key; verify a second node can join and communicate                       |
| Primary/secondary channel | Whether a second slot is needed                                             | Avoid unnecessary scanning and airtime                                                     |
| LoRa preset               | Bandwidth, spreading factor and coding rate suitable for reach and capacity | Check range and airtime effects; do not assume fastest equals farthest                     |
| Frequency slot            | Matching slot across the mesh                                               | A slot mismatch can make a healthy node invisible                                          |
| Hop limit                 | Enough hops for the mesh diameter without floods                            | Check for loops and excess repeats                                                         |
| TX power                  | Start conservatively and raise only if required                             | Confirm regional EIRP limits and measure battery impact                                    |
| GPS / position            | Enabled only if the optional GPS is fitted and the position is useful       | Check fix quality, update interval and power cost                                          |
| Telemetry                 | Only the intervals the application needs                                    | Excessive telemetry increases airtime and battery drain                                    |
| Admin/security            | Unique admin key, controlled physical access                                | Change defaults where the deployment requires it; protect credentials                      |
| Display                   | Standard or E-Ink-specific firmware as appropriate                          | Confirm the firmware target and displayed status after reboot                              |

### Firmware selection and upgrade procedure

The WisMesh Repeater Mini V2 comes with Meshtastic firmware pre-flashed, but a firmware update may be needed for a security fix, a feature, a recoverable configuration problem or a new Meshtastic release. The reviewed quickstart gives exact filename patterns, which are the safest defence against choosing the wrong image.

| Variant                         | Standard firmware file pattern                            | Display or configuration note                                 |
| ------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------- |
| RAK10728 — 22 dBm, optional GPS | `firmware-rak_wismesh_repeater_mini-w.x.yy.zzzzzz.uf2`    | Use the E-Ink-specific file if the RAK14000 display is fitted |
| RAK10729 — 1 W / 30 dBm, no GPS | `firmware-rak_wismesh_repeater_mini_hp-w.x.yy.zzzzzz.uf2` | Use the E-Ink-specific file if the RAK14000 display is fitted |
| Generic RAK4631 board           | Different firmware target                                 | Do not use this on the WisMesh Repeater Mini V2               |

The documented sequence is to obtain the Meshtastic firmware package, extract it, locate the file that exactly matches the variant and then follow Meshtastic's “Guide to flash nRF52 devices”. Before flashing, read and record the current model, firmware version and configuration; keep a backup/export of channel settings if the client supports it. Use a reliable USB data cable, a charged battery and a dry bench. Do not disconnect during the write. Do not rename a file to make it appear compatible, and do not flash a generic RAK4631 image, a RAK10729 HP image to a RAK10728 or an E-Ink build to a unit without the display unless the release notes explicitly require it.

After flashing, the unit normally restarts. Confirm the firmware version in the Meshtastic client, check that the variant-specific features (GPS presence/absence, display, output-power ceiling) match the hardware, and run a short mesh test. If the unit does not boot, does not advertise after USB wake or reports the wrong board, stop and follow the nRF52 recovery guide rather than repeatedly writing different images. Restore the channel/key configuration only from a trusted backup and confirm that no secret was copied into a public file.

#### What “E-Ink-specific firmware” means

The official quickstart note says that a RAK14000 WisBlock E-Ink Display requires firmware specifically built for the E-Ink Display, while all other configurations use the standard WisMesh Repeater Mini V2 firmware. The E-Ink requirement is a display/board-support difference, not a cosmetic option. If a display is visible on the device, verify the exact file before flashing. If there is no display, do not install an E-Ink build merely because one is available in the same release package.

### Solar, battery and energy calculations

The reviewed pages give only the 3200 mAh battery capacity and the instruction to face the panel at direct sunlight with no shadow. They do not publish panel wattage, panel voltage, charger topology, charge current, battery voltage, average current draw, deep-sleep current, GPS current or an autonomy figure. Any numerical autonomy estimate must therefore state its assumptions. The equations below are useful for planning a measurement campaign and for explaining why a small panel can support a low-power repeater only when the duty cycle and standby consumption are controlled.

#### Battery energy illustration

Assume, for illustration only, a single-cell 3.7 V lithium battery. The source states 3200 mAh but does not state this voltage; confirm the actual battery data before using the result. Nominal energy is `3.2 Ah × 3.7 V = 11.84 Wh`. A conservative usable fraction might be 80%, giving about 9.47 Wh, but the Battery/Ui cutoff and cold-temperature behaviour are not published.

| Assumed average current at 3.7 V | Nominal runtime at 3200 mAh | Usable time at 80% | Illustrative draw                                |
| -------------------------------- | --------------------------- | ------------------ | ------------------------------------------------ |
| 5 mA                             | 640 h                       | 512 h              | Very low duty cycle, no GPS                      |
| 10 mA                            | 320 h                       | 256 h              | Low-power listening/forwarding                   |
| 20 mA                            | 160 h                       | 128 h              | Moderate mesh activity                           |
| 50 mA                            | 64 h                        | 51 h               | Higher transmit/receive activity                 |
| 100 mA                           | 32 h                        | 25.6 h             | Short, heavy activity; not a solar autonomy plan |

These rows are not measured repeater current. They show the shape of the trade-off. A practical solar installation is sized around average energy per day, not a bench idle reading. The battery bridges clouds and night; the panel must replenish both the daily load and conversion/charging losses.

#### Solar-energy illustration

A simple planning equation is `daily energy = panel rating × effective peak-sun hours × derating`. “Peak-sun hours” are equivalent hours at standard irradiance, not clock hours of daylight. Derating accounts for temperature, dust, charge-converter efficiency, wiring, battery charging and mismatch. Because the official panel rating is not published, the following table uses hypothetical panel sizes and is not a property of the product.

| Assumed panel rating | Assumed effective peak-sun hours | Derating | Illustrated energy/day | What it can mean                                                   |
| -------------------- | -------------------------------- | -------- | ---------------------- | ------------------------------------------------------------------ |
| 1 W                  | 4 h                              | 0.70     | 2.8 Wh/day             | May cover a very low daily load, but little margin                 |
| 2 W                  | 4 h                              | 0.70     | 5.6 Wh/day             | More margin for clouds and charging losses                         |
| 5 W                  | 4 h                              | 0.70     | 14.0 Wh/day            | Potentially covers a larger load; verify the real panel            |
| 5 W                  | 2 h                              | 0.70     | 7.0 Wh/day             | Poor winter or shaded site                                         |
| 10 W                 | 4 h                              | 0.70     | 28.0 Wh/day            | Large illustrative margin, only if the installed panel supports it |

Without a published panel rating or load profile, no honest “days of autonomy” can be calculated. Use the equations with measured irradiance/panel data and measured device current once available. Do not assume that a 3200 mAh battery plus an unknown panel guarantees operation through winter. If the deployment is safety-critical, add energy monitoring, choose a sunny position, test through the worst expected season and keep a maintenance plan for shadow growth and dirty panels.

#### Transmit power comparison

The nominal linear power ratio between 30 dBm and 22 dBm is `10^((30−22)/10) = 6.31`. The 30 dBm HP variant therefore has about 6.3 times the maximum conducted RF power and an 8 dB advantage before antenna and regulatory limits. Doubling range in ideal free space would require 6 dB extra path loss, so the raw power difference is significant, but it also increases DC current and thermal load. The antenna gain of the installed external LoRa antenna is not published in the reviewed pages, so EIRP cannot be computed directly from the data sheet. A site-specific EIRP calculation also needs cable loss and the regulator's permitted limit.

| Comparison               | Calculation                               | Result                                             | Qualification                                                    |
| ------------------------ | ----------------------------------------- | -------------------------------------------------- | ---------------------------------------------------------------- |
| Power difference         | 30 − 22 dB                                | 8 dB                                               | Conducted-power class, before antenna                            |
| Linear ratio             | 10^(8/10)                                 | 6.31×                                              | The HP radio can use substantially more RF power                 |
| Battery-life implication | Higher transmit power raises TX current   | Not quantified in reviewed pages                   | Duty cycle and channel activity dominate the average             |
| Coverage implication     | +8 dB conducted power                     | Up to 6 dB more path-loss margin in ideal planning | Real terrain, antenna pattern and interference limit the benefit |
| Regulatory implication   | EIRP includes antenna gain and cable loss | Cannot be finalised without antenna data           | Confirm local rules before selecting or setting 30 dBm           |

### Typical deployment scenarios

#### Ridge-top solar repeater for a valley mesh

A ridge or roof-top site with a clear horizon can bridge a valley or a separated campus. Place the panel above roof shadows, secure the enclosure against wind and fit the external LoRa antenna clear of metal. Use the RAK10728 where 22 dBm provides adequate margin and regulatory simplicity; consider RAK10729 only after checking that 30 dBm plus antenna gain is lawful and that the extra energy demand can be met. Test with nodes on both sides of the ridge rather than only at the lift and ensure that the repeater does not create an unintended loop.

#### Building-mounted community relay

A community mesh may need one central building to connect clusters. A roof or high wall position with an unobstructed panel and antenna is preferable to a shaded balcony. Ensure that the mount is safe to inspect and that the solar panel is not blocked by a new sign or ventilation duct. Configure a private channel key for a closed community network, document the channel plan and plan to inspect the panel after storms. If the building has a lightning-protection or antenna-bonding system, obtain a competent RF/electrical assessment before adding equipment.

#### Remote trail or emergency relay

For remote or emergency use, autonomy and physical access matter more than peak range. Choose a positively sunny, low-shading site, use a conservative packet load, disable unnecessary telemetry and avoid adding GPS unless it improves the response and the battery calculation supports it. The RAK10729 has no GPS specifically in the interest of battery life; do not buy it expecting location reporting. Confirm that the repeater remains visible through at least one overcast cycle and that its channel, hop and role settings match the incident or community network. Pre-stage a second unit for rapid swap if the site is difficult to service.

#### Industrial yard or agricultural site

Solar panels attract dust, and a repeater mounted near machinery can suffer vibration and shadow from moving arms. Select a panel position with a clear view of the sun, protect the antenna from impact and inspect connectors for strain. Keep the enclosure closed and check the external LoRa connector during routine maintenance. In an agricultural setting, consider seasonal vegetation growth and equipment movement; a panel that is clear at commissioning may be shaded during harvest. Confirm that the radio's frequency plan and output power are legal in the country and compatible with the wider mesh.

#### Indoor relay for a large building

The product is described as outdoor-deployable, not indoor-optimised. If it must be used indoors, solar charging is usually impractical and a mains/USB charging plan is required, which may not be supported by the product's intended installation description. Do not rely on window light as a guaranteed charge source. For a building deployment, first verify whether a genuinely outdoor position can bridge the required path; if not, a separate indoor Meshtastic node with a suitable power supply may be the better engineering choice. Do not present an indoor use case as an officially rated configuration without confirming it with RAKwireless.

### Mounting and weather protection

The overview lists pole, wall and other mounting options and points to the WisBlock Unify enclosure mounting accessories for details. The quickstart does not reproduce those instructions, so this guide does not invent screw sizes, torque values, clamp diameters or an ingress-protection grade. Use the Unify accessory instructions and inspect how the enclosure seals, how the solar panel is supported and how the external antenna is routed.

| Aspect            | Practical guidance                                                         | Source status                                                       |
| ----------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Pole mounting     | Use the compatible Unify pole accessory and secure against rotation        | Specific pole diameter and hardware not stated in reviewed V2 pages |
| Wall mounting     | Use the appropriate Unify wall bracket and fasteners for the wall material | Fastener type not stated                                            |
| Other mounting    | Follow accessory instructions and keep the panel clear                     | Variants not listed in reviewed V2 pages                            |
| Panel orientation | Face direct sunlight with no shadow                                        | Explicitly stated                                                   |
| Enclosure closure | Keep closed at all times; if opened, refit the lid properly                | Explicitly stated                                                   |
| External antenna  | Plug in properly before power-up                                           | Explicitly stated                                                   |
| USB plug          | Remove only for service and refit afterwards                               | Shown in quickstart; not a permanent open port                      |
| Water drainage    | Avoid cable loops and positions where water can pool at the connector      | General installation prudence, not a published rating               |
| Corrosion         | Inspect connectors, fasteners and panel edges periodically                 | General maintenance practice                                        |

If the enclosure is opened for a service task, work in a dry environment, inspect the gasket and lid mating surfaces, check that no cable is trapped, and reassemble exactly as instructed before returning it outdoors. Do not use the lid as a work bench or over-compress fasteners. If the unit has been flooded, remove it from service, disconnect any USB/charging source and do not power it again until it has been inspected and cleared by a competent technician. Water inside a repeater can corrode the radio, battery or solar connection even if the unit later powers up.

### Acceptance testing and baseline

A repeater should be accepted against both radio and energy criteria. Define the test nodes, message types, payload sizes, interval, channel settings and physical locations before testing. Record the firmware, variant, output setting, antenna, GPS state and weather. Do not accept a unit merely because it appears on the phone's node list; prove that traffic traverses the intended mesh and that the repeater remains powered through a representative period.

| Acceptance area  | Test                                                                    | Target and evidence                                                   |
| ---------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Identity         | Read label, app/CLI model and firmware filename                         | RAK10728 or RAK10729 and exact firmware match the asset record        |
| Wake/config      | Connect USB, confirm BLE advert, configure with app or USB              | Device wakes from deep sleep and accepts configuration                |
| Antenna          | Inspect and confirm external LoRa antenna fitted before power-up        | No loose connector, no damage, expected variant                       |
| Radio            | Send test messages from two or more nodes                               | Messages traverse the intended path with acceptable hops and signal   |
| Channel security | Join a second node using the intended channel/key                       | Works only with the authorised configuration; key not disclosed       |
| Solar            | Observe panel with no shadow and check battery over a day               | Battery stable or charging in clear sun; no continuous downward trend |
| GPS (optional)   | Confirm whether GPS is fitted on RAK10728; expect none on RAK10729      | Position status matches the hardware; GPS not falsely enabled         |
| Enclosure        | Inspect lid, plug, antenna and mount before/after a rain-free checklist | Closed, sealed, mechanically secure and free of strain                |
| Documentation    | Asset sheet, photos, channel plan and maintenance contact               | Complete, with secrets redacted                                       |
| Recovery         | Confirm USB and firmware update path on the bench                       | Recoverable with the correct variant file and guide                   |

A practical baseline is a one-day energy and radio check: record the battery at the start and end of a clear day, test at morning, midday and late afternoon, and note whether the battery recovers. In winter or monsoon climates, extend the observation to an overcast period if the deployment is important. Do not claim a specific autonomous runtime from a successful hour-long bench test.

### Maintenance and inspection

The official documentation does not publish a maintenance interval, so establish a schedule based on site access, weather and criticality. A reasonable programme inspects the panel monthly or after major storms, checks the antenna and enclosure every quarter, reviews the battery trend at least seasonally and tests the mesh when firmware or channel settings change. Clean the panel gently with a soft, non-abrasive cloth; avoid harsh solvents that could damage the surface. Do not open the enclosure for cleaning.

| Maintenance check                   | Frequency                                       | Action                                                                     |
| ----------------------------------- | ----------------------------------------------- | -------------------------------------------------------------------------- |
| Solar panel cleanliness and shading | Monthly and after storms                        | Remove leaves, dust and bird droppings; correct new shading                |
| Enclosure, lid, gasket and USB plug | Quarterly and after any impact                  | Inspect for cracks, water, deformation and incomplete seating              |
| External LoRa antenna and connector | Quarterly                                       | Re-seat only when unpowered and per instructions; replace damaged antenna  |
| Mounting hardware and orientation   | Quarterly or after wind events                  | Tighten safely, restore sun-facing position and check for movement         |
| Battery state/trend                 | Monthly via app, and seasonally in detail       | Investigate a sustained decline; charge by USB if required                 |
| Firmware/security review            | At least annually and after critical advisories | Check RAKwireless/Meshtastic notes; use the correct variant file           |
| Radio/channel plan                  | When the mesh changes                           | Re-test nodes, hops, power and interference                                |
| GPS performance, if fitted          | Seasonally                                      | Check sky view, fix quality and whether location reporting is still needed |
| Record audit                        | Annually                                        | Update asset register, photos, credentials reference and service log       |

Do not open the enclosure merely to measure the battery or inspect the board. If a service task requires opening, do it in a dry environment and follow the Unify enclosure instructions. If the unit shows water ingress, physical damage, a swollen battery, intermittent power or repeated boot failure, remove it from service and seek RAKwireless support or a qualified technician.

### Troubleshooting

| Symptom                                 | Likely cause                                                                                     | Fix                                                                                                    |
| --------------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| No BLE advertisement after unboxing     | Unit is in transport deep sleep                                                                  | Connect it to a computer through the side USB port to trigger automatic wake-up                        |
| BLE advertises but phone cannot connect | Phone BLE state, pairing state, range, old app cache or active USB session                       | Toggle BLE, restart the app, move closer, disconnect USB and retry                                     |
| USB port cannot be found                | Side rubber plug not removed or enclosure not as assumed                                         | Follow the two quickstart figures; remove only the rubber plug and keep the lid closed                 |
| USB connection not recognised           | Charge-only cable, port/driver issue or device asleep                                            | Use a data-capable USB cable, wake the device and try another computer/port                            |
| Repeater does not appear in the mesh    | Wrong region, channel, PSK, frequency slot, hop setting or antenna issue                         | Compare settings with a known node, verify region/channel/key and check the external antenna           |
| Messages loop or network floods         | Role, hop limit or channel plan unsuitable                                                       | Review repeater role, hop limit and redundancy with the network owner                                  |
| Poor range or intermittent links        | Antenna loose/wrong, low TX, obstruction, interference or insufficient height                    | Check antenna before power-up, verify variant/power, improve line of sight and test with a second node |
| GPS not available                       | RAK10729 has no GPS; RAK10728 GPS is optional and may not be fitted                              | Confirm hardware; if fitted, give sky view and enable position only as required                        |
| Battery does not charge in sun          | Panel shaded, dirty, damaged, failing light, connector issue or unit not waking                  | Verify direct sun with no shadow, clean gently, inspect panel/connector and charge via USB             |
| Battery drains unexpectedly             | GPS active, high TX, frequent telemetry, heavy mesh traffic or weak solar                        | Reduce non-essential functions, lower TX where lawful, check panel and measure battery trend           |
| Firmware upload fails                   | Wrong file, charge-only cable, unstable power, wrong bootloader procedure or interrupted session | Confirm exact variant/E-Ink filename, charge battery, use reliable cable and follow the nRF52 guide    |
| Device does not boot after a flash      | Wrong firmware target, corrupted file or power interruption                                      | Stop repeated blind attempts; use the correct RAK10728/HP file and the Meshtastic recovery guide       |
| E-Ink display behaves incorrectly       | Standard firmware used with a RAK14000, or wrong E-Ink build                                     | Confirm display hardware and install the E-Ink-specific firmware from the correct variant              |
| Water inside or around the enclosure    | Opened lid, mis-seated gasket, disturbed USB plug, cable entry or impact damage                  | Remove from service, dry and inspect; do not deploy until the enclosure is correctly sealed            |
| Solar panel produces little even in sun | Shadow moves across panel, panel angle poor, dirty surface or damaged panel                      | Observe through the day, reposition to direct sun, clean gently and inspect for damage                 |
| Device resets when transmitting         | Weak battery, charging instability, poor solar or firmware fault                                 | Charge via USB, reduce load/telemetry, check supply and re-test with correct firmware                  |

### Security, privacy and regulatory notes

Meshtastic encryption protects channel traffic, but the physical device and its configuration are part of the security boundary. Set a unique private channel key where the deployment requires confidentiality, protect the admin key, control who can connect over BLE and USB, and keep screenshots of channel settings out of public tickets. If a unit is lost or stolen, rotate affected keys according to the network's incident procedure. A repeater placed on a building may reveal its location through position reports if GPS is fitted and position sharing is enabled; decide deliberately whether that is acceptable. The RAK10729 has no GPS, which can be an advantage for a location-private installation and for battery life.

The radio must operate within the frequency plan and EIRP limits of the country. Region selection is not a user preference to be copied from a random internet tutorial. The 30 dBm RAK10729 is not automatically legal everywhere, and antenna gain can push EIRP above a limit even when the conducted setting is compliant. Duty-cycle, channel occupancy, listen-before-talk and licence requirements vary by region and by frequency. The integrator is responsible for checking the current rules and for keeping the external antenna as specified. Do not modify the antenna, add a high-gain replacement without recalculating EIRP, or change regional settings to bypass local restrictions.

### Frequently asked questions

**Is workbook row 59 the 22 dBm model or the 1 W model?** The row maps to the **RAK10728**, the 22 dBm WisMesh Repeater Mini V2 with optional GPS. The 1 W model is the separate RAK10729 HP, which has no GPS and uses a different firmware filename. Confirm the label before configuring or flashing.

**Why doesn't my new repeater appear over BLE?** It ships fully assembled with the battery connected in deep sleep. Connect it to a computer through the side USB port to initiate automatic wake-up. RAKwireless states that without this step it will not advertise over BLE and cannot be set up.

**Where is the USB port?** It is at the side of the enclosure behind a rubber plug. The quickstart shows the plug being removed and the USB port being accessed. Use a data-capable cable, then refit the plug and keep the enclosure closed.

**Should I leave the enclosure open for cooling or access?** No. RAKwireless strongly recommends keeping it closed at all times. If a service task requires opening, reassemble the lid properly to avoid water ingress. There is no published thermal reason to leave the lid open, and doing so compromises the environmental design.

**Does the repeater include GPS?** The RAK10728 supports GPS as an optional accessory. The RAK10729 does not support GPS at all, which the overview links to longer battery life. Check the label and fitted hardware rather than assuming every V2 has GPS.

**Which firmware file should I use?** For RAK10728 use the file matching `firmware-rak_wismesh_repeater_mini-w.x.yy.zzzzzz.uf2`. For RAK10729 HP use `firmware-rak_wismesh_repeater_mini_hp-w.x.yy.zzzzzz.uf2`. If a RAK14000 E-Ink Display is connected, use the E-Ink-specific build. Never use generic RAK4631 firmware.

**Can I configure it over USB instead of BLE?** Yes. The quickstart says the USB connector enables configuration with the Meshtastic Web client or Python CLI, while the recommended phone workflow uses the Android or iOS app over BLE. Both paths still require the device to be awake and the correct Meshtastic configuration.

**How long will the battery last?** No current-consumption or autonomy figure is published in the reviewed pages. The answer depends on the region, channel activity, hop limit, transmit power, GPS, telemetry interval and solar input. Use the provided energy equations with measurements or manufacturer data; do not rely on a generic runtime claim.

**How do I charge it?** Mount the panel facing direct sunlight with no shadow, or charge the battery through the USB port. The official pages do not publish the panel wattage, charge current or charge time, so the panel must be evaluated at the actual site.

**Can I mount it on a wall or pole?** Yes. The overview lists pole, wall and other mounting options and points to the WisBlock Unify enclosure mounting accessories for details. The reviewed V2 pages do not specify bracket dimensions, screw sizes or pole diameter; obtain the compatible accessory instructions.

**Is the enclosure waterproof?** The product is described as waterproof and outdoor-oriented, but no IP rating is published in the reviewed pages. Keep it closed, seat the USB plug and antenna correctly, and avoid modifying cable entries. Do not add an IP claim to a specification or tender without confirmation from RAKwireless.

**Can I use it as a LoRaWAN gateway?** No. It is a Meshtastic repeater, not a LoRaWAN gateway. It does not join TTN, ChirpStack or AWS IoT Core and does not replace a WisGate gateway.

**Can I run the RAK10729 at 30 dBm everywhere?** No. The radio's maximum is a hardware capability, not a regulatory permission. Check the regional frequency plan, duty-cycle rules, antenna gain, cable loss and EIRP limit, and choose a compliant setting. Higher power also consumes more energy.

**Why is a shadow on the solar panel such a problem?** A small shadow can disproportionately reduce a panel's output, and the official instruction is to face the panel at direct sunlight with no shadow. Observe the panel at different times of day and in different seasons; do not accept a position that is only sunny at midday.

### Downloads and technical documents

| Resource                                     | Link                                                                                                         | Purpose                                                                                     |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| WisMesh Repeater Mini V2 overview            | https://docs.rakwireless.com/product-categories/meshtastic/wismesh-repeater-mini-v2/overview/                | Product description, variants, V1/V2 differences and mounting concept                       |
| WisMesh Repeater Mini V2 quickstart          | https://docs.rakwireless.com/product-categories/meshtastic/wismesh-repeater-mini-v2/quickstart/              | Package prerequisite, deep-sleep wake, USB access, antenna, solar and firmware instructions |
| Meshtastic Basic Device Setup guide          | https://docs.rakwireless.com/product-categories/meshtastic/meshtastic-basic-device-setup/                    | RAKwireless guidance for Meshtastic configuration                                           |
| Meshtastic project documentation             | https://meshtastic.org/docs/                                                                                 | Getting Started, app, channel, region and role documentation                                |
| Meshtastic firmware project                  | https://meshtastic.org/docs/software/                                                                        | Firmware packages and flashing guidance                                                     |
| WisMesh Repeater Mini V2 product image       | https://images.docs.rakwireless.com/meshtastic/wismesh-repeater-mini.png                                     | Product and solar enclosure appearance                                                      |
| USB plug removal image                       | https://images.docs.rakwireless.com/meshtastic/wismesh-repeater-mini-v2/quickstart/hubv2-mini-usb-plug-1.png | Service access, step 1                                                                      |
| USB port access image                        | https://images.docs.rakwireless.com/meshtastic/wismesh-repeater-mini-v2/quickstart/hubv2-mini-usb-plug-2.png | Service access, step 2                                                                      |
| RAK4631 WisMesh Meshtastic Starter Kit       | /pages/jLGLM9V69gkRLb9AtpVz                                                                                  | Core WisBlock platform context                                                              |
| RAK10724 battery-powered WisMesh booster kit | /pages/rKsh6d1hw4Qg6LcFYta2                                                                                  | Alternative Meshtastic range-extension product                                              |

### References and validation

This guide is based on the official RAKwireless WisMesh Repeater Mini V2 overview and quickstart pages, their published images, the supplied workbook row and the RAKwireless Meshtastic setup references. No repeater, solar panel, battery, GPS accessory or E-Ink display was physically tested for this review. The source pages do not state a solar-panel wattage, battery chemistry, current consumption, autonomy, temperature range, ingress-protection number, antenna gain, cable loss or mounting-hardware dimensions; those items are explicitly left open rather than filled into a specification. Calculations involving battery voltage, current, panel power, irradiance, derating and charge time are labelled examples with stated assumptions. The workbook row's RAK10728 mapping is stated because the retail family name alone does not distinguish the 22 dBm and 30 dBm variants.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK4631 WisMesh Meshtastic Starter Kit](rak-rak4631-wisblock-meshtastic-starter-kit-for-lora.md) · [RAK10724 battery-powered WisMesh booster kit](rak10724-battery-powered.md) · [RAK4631 WisBlock LPWAN Module](rak-rak4631-wisblock-lpwan-module-arduino.md) · [RAK 910311 80 W Solar Panel Kit](rak-rak910311-solar-panel-for-battery-plus-with-mounting-kit.md) · [RAK 3 dBi Fiberglass Antenna 860–930 MHz](rak-3-dbi-fiberglass-antenna-860-930-mhz-n-male.md) · [RAK9155 Battery Plus](rak-rak9155-battery-plus-solar-kit-for-lorawan-gateways.md)
