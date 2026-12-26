---
description: >-
  Dragino LA66s LoRaWAN module guide: v1.0.4 stack, 1.8–3.7 V supply, 62-pad
  pinout, dimensions, land pattern, band order codes, AT/UART integration, power
  budget, firmware, coexistence and troubleshoot
keywords:
  - Dragino LA66s
  - LA66s LoRaWAN module
  - LA66s pinout
  - LA66s datasheet
  - LA66s dimensions
  - LA66s frequency bands
  - LA66s AT commands
  - LA66s power consumption
  - Dragino LoRaWAN module
  - LA66s land pattern
  - LA66s 1.8V 3.7V
  - LA66s SMD module
  - LA66s UART
  - LA66s firmware update
---

# Dragino LA66s LoRaWAN Module: Pinout, Power, Band Codes, AT Integration and Firmware

{% hint style="info" %}
**A compact SMD LoRaWAN module for a host microcontroller that supplies 1.8–3.7 V and talks over UART at 9600 baud.** The LA66s is not a sensor node or a finished radio dongle. Its published 150–960 MHz range and eight band-order suffixes describe a family variant, not one universal radio; the pinout, antenna layout, supply current, reset wiring and regional firmware must be checked before committing a PCB.
{% endhint %}

### What the Dragino LA66s is — and what it is not

The **LA66s** is a surface-mount wireless module that includes a LoRaWAN **v1.0.4** protocol stack, a 32-bit 48 MHz processor, 256 KB flash, 64 KB RAM, a TCXO, an SMD antenna pad and an i-pex antenna connector. An external microcontroller controls it with AT commands over a UART-TTL interface. Dragino says the stack has been deployed in more than one million LoRaWAN end devices, that every module carries a world-unique OTAA key, and that firmware can be updated through UART.

The product is a **radio subsystem**, not a complete IoT product. It has no temperature sensor, relay, battery, enclosure, display or mobile app, and no fixed application payload format. The host MCU chooses FPort, payload bytes and alarm policy. The module's inputs and outputs are the UART, power, reset, boot and general-purpose pads, plus RF. Dragino’s §1.4 note is concise because the H2 section is only one sentence long: AT commands are valid on **Main TXD/Main RXD at 9600 baud**. It should not be read as permission to expect the complete command reference to be printed on the product page; §1.4 points to a separate AT command document that is not embedded in the extracted article.

The **LA66s**, the original **LA66**, the LA66 Arduino shield, the LA66 USB adapter, the M2-to-USB adapter and the LTS5 are related but not interchangeable. The earlier OpenELAB LA66 guide covers the original LA66’s v1.0.3 page, shield and USB adapter. This page keeps the LA66s-specific claims separate: here Dragino says **v1.0.4**, and the order code is **`LA66s-XXX`**. The M2-to-USB adapter is a debug accessory for NB-ST and LoRa-ST modules, not a carrier for the LA66s. The LTS5 is an HMI product that may contain an LA66-family radio, not an LA66s order code.

Finally, the LA66s is **not a plug-in XBee footprint** and not a USB stick. Its pin drawing shows a castellated/dense board-edge footprint that must be matched to the land pattern and the antenna design. It is not a certified end product in the sense of an enclosure-level radio: the FCC section addresses the module, and the host PCB, antenna, supply and enclosure still need the compliance work appropriate to the final assembly.

### Variant and order-code matrix

Dragino lists **Part Number `LA66s-XXX`**, where `XXX` is the default LoRaWAN frequency band. The eight printed suffixes are **AS923, AU915, EU433, EU868, KR920, US915, IN865 and CN470**. The page does not list a `PP` peer-to-peer suffix for LA66s or a separate module version. If a reseller advertises a different code, check whether it is an older LA66, a shield, a USB adapter or a module with a custom firmware build.

| Order code    | Default band  | Practical commissioning note                                                         |
| ------------- | ------------- | ------------------------------------------------------------------------------------ |
| `LA66s-AS923` | LoRaWAN AS923 | Confirm the national subscriber band and any AS923 sub-band before RF testing        |
| `LA66s-AU915` | LoRaWAN AU915 | Match the gateway and regional channel plan; antenna and RF path must cover the band |
| `LA66s-EU433` | LoRaWAN EU433 | Separate RF and regulatory plan from EU868; do not assume one antenna matches both   |
| `LA66s-EU868` | LoRaWAN EU868 | Common European band; confirm duty-cycle and network-server configuration            |
| `LA66s-KR920` | LoRaWAN KR920 | Regional channel plan and gateway settings must match                                |
| `LA66s-US915` | LoRaWAN US915 | Confirm sub-band/Frequency Plan and gateway configuration                            |
| `LA66s-IN865` | LoRaWAN IN865 | Regional band; confirm local regulatory requirements                                 |
| `LA66s-CN470` | LoRaWAN CN470 | Regional band and channel plan; do not assume worldwide interoperability             |

The page does not publish a standalone price, a retailer row or a packing quantity. There is no LA66s row in the 18 December 2026 Dragino retailer comparison workbook used for the wider OpenELAB series, so this guide makes no price claim. Buy the exact band code from a traceable supplier and request the marking, firmware version and antenna recommendation in writing.

### Official specifications

| Parameter             | Dragino-published value              | Engineering interpretation                                                                                              |
| --------------------- | ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| Wireless protocol     | LoRaWAN v1.0.4                       | The page names v1.0.4; check the actual firmware with the AT command set                                                |
| CPU                   | 32-bit, 48 MHz                       | Host-side AT processor; no user application details are printed                                                         |
| Flash                 | 256 KB                               | Shared by stack and firmware; preserve a known-good image                                                               |
| RAM                   | 64 KB                                | No application memory budget is published                                                                               |
| Input supply          | **1.8–3.7 V**                        | Do not apply 5 V. Confirm the host rail tolerance and transient headroom                                                |
| Power consumption     | **<4 µA**                            | The page does not state sleep mode, measured conditions, temperature or whether the number excludes an external pull-up |
| Frequency range       | 150–960 MHz                          | Family capability statement; order-code band and RF matching determine actual operation                                 |
| Maximum output        | +22 dBm constant                     | Regional limits and firmware power settings still apply                                                                 |
| Sensitivity           | −148 dBm                             | No SF/BW or packet-error qualifier is printed                                                                           |
| Storage temperature   | −55 to +125 °C                       | Non-operating range                                                                                                     |
| Operating temperature | −40 to +85 °C                        | Bare-module range; carrier PCB and enclosure may reduce it                                                              |
| Storage humidity      | 5–95 %, non-condensing               | Keep the reel and assembled board dry                                                                                   |
| Operating humidity    | 10–95 %, non-condensing              | Condensation is excluded                                                                                                |
| TX current            | <90 mA at +17 dBm; 108 mA at +22 dBm | Size the 1.8–3.7 V regulator for transients, not only the <4 µA sleep claim                                             |
| RX current            | <9 mA                                | Receive windows and Class behaviour affect average consumption                                                          |
| I/O voltage           | 3.3 V                                | The 3.3 V I/O statement is separate from the 1.8–3.7 V supply; confirm logic thresholds and level shifting              |

The storage and operating temperature/humidity lines are duplicated in the source article. That duplication is a copy-editing problem, not evidence of two different ratings. More importantly, the page gives a **<4 µA** figure with no mode annotation. A designer should ask Dragino for the exact sleep state and test current on the final carrier, including pull-ups, UART leakage and any regulator quiescent current.

### Specifications and integration facts the manual does not publish

The LA66s article is unusually short. It does not print **dimension values in the article text**, a complete pin-function table in text, the land-pattern tolerances in text, an antenna gain or impedance plot, a recommended matching network, a reference schematic, a reset timing diagram, a UART voltage-level specification beyond “3.3 V I/O”, or a precise bootloader entry sequence. Those values are present only in figures or require the linked AT command and reference documents.

It also omits **sleep-mode definition**, wake time, TX-to-RX turnaround, join airtime, maximum payload, channel-plan defaults, ADR policy, LoRaWAN regional parameters revision, Class B/C support, duty-cycle behaviour, FUOTA support, secure-element details, OTAA key storage and key-readback command. There is no package drawing in the text, no MSL/reflow profile, no ESD rating, no RoHS statement, no product packing list and no standalone price. No MAC/regional configuration table is reproduced on the page.

These gaps should be closed before a custom board is released. The pin names and footprint drawing are enough to start a schematic, but not enough to claim production readiness. Request the latest LA66s datasheet, AT command manual, reference design and firmware release note from Dragino, record the document revision, and make a design review against the exact module marking.

### Retailer and workbook context

Unlike many Dragino products in the OpenELAB series, this page is not priced in the 18 December 2026 retailer comparison workbook. The workbook includes LTS5 and M2-USB rows in other areas, but no LA66s row; absence from a reseller sheet is not evidence that the part is discontinued. It means the buyer must obtain a current quotation and confirm whether the delivery is a tray, tape-and-reel or sample quantity, and whether the ordered suffix is the band that the gateway uses.

The naming `LA66s` is easy to confuse with `LA66` in search results. Ask the seller to quote the full suffix, for example `LA66s-EU868`, and a photo of the label if the unit is not factory sealed. If the reseller can only quote “LA66”, verify whether it is the older LA66 product or the LA66s page. The electrical and protocol differences matter enough that replacing one with the other without review is not change control.

### The official illustrations: what each figure shows

![Dragino LA66s module photo showing the castellated PCB, RF shield and i-pex connector](https://wiki.dragino.com/assets/images/LA66S-190607d0c770b1a9547288590becf571.png)

_The LA66s module is a dense red PCB with a metal RF shield, printed marking and a small coaxial connector. The photo identifies the physical part but does not replace the land pattern or antenna review._

The label in the photo includes a serial number, a DevEUI and FCC ID. Do not assume that the photographed sample's identifiers are a fixed part number or that a DevEUI printed on a sample is the one supplied in a tray. Record the identifiers from the actual delivered units if your asset process depends on them.

![LA66s mechanical dimensions drawing with length, width, height and weight callouts](https://wiki.dragino.com/assets/images/LA66S-dimensions-FCC-28f575bed4a3018da76090b68ee7b37f.png)

_The dimension figure prints **23.6 mm length (±0.15), 19.9 mm width (±0.15), 2.2 mm height (±0.2)** and **approximately 2.15 g**. These values are in the figure, not in the article prose._

Use the figure's tolerances for a mechanical envelope check, then reserve clearance for solder fillets, the shield, the i-pex mating height and any conformal coating. A 2.2 mm nominal height is not a final enclosure stack-up; the antenna connector and cable need separate height and bend-radius planning. The 2.15 g mass is a module figure, not a carrier-board or product mass.

![LA66s 62 pad pinout drawing with GPIO, supply, reset, boot and antenna labels](https://wiki.dragino.com/assets/images/LA66S-pinout-FCC-7545fd814573244c58c2540d861c66ce.png)

_The official pin figure numbers the module pads and identifies power, ground, reset, boot, UART and GPIO functions. It should be used together with the land pattern and the exact datasheet revision._

The figure is dense and some pad numbers are not legible in a reduced web image. Do not guess missing labels from the low-resolution rendering. Build a symbol from the current PDF or CAD file and have a second engineer check every supply, ground, antenna and boot pad. The image does show, among others, **VCC** pads, multiple **GND** pads, **RSTN**, **BOOT0**, **PA13/PA14**, **PA12/PA11**, **PA0**, **PA9/PA10**, **PB13/PB12/PB14/PB15**, **PB7/PB6**, **PB8**, **PA3/PA2**, **PB3**, **PA15**, **PB4/PB5**, **PA8**, **PC1**, **PC4**, **PA1**, **PB11/PB10** and **ANT**. Treat that list as a visual reading aid, not as a substitute for the vendor's table; several peripheral, supply and ground pads are not safely readable from the published figure alone.

![LA66s land pattern and footprint drawing with outline dimensions and pin-one marker](https://wiki.dragino.com/assets/images/LA66%E6%A0%BC%E5%B1%80-b1a036e38c0231936c78a9b36107ad00.png)

_The land-pattern figure repeats the **19.90 ±0.20 mm by 23.60 ±0.20 mm** board outline and marks pin 1. It is the starting point for a footprint, not a substitute for a paste-stencil and assembly review._

The land pattern is the most important check before fabricating a carrier. Confirm pad numbering direction, paste aperture, solder-mask clearance, ground-pad treatment, minimum via and stack-up assumptions with the PCB fabricator. If the layout requires an impedance-controlled RF trace from the `ANT` pad, ask Dragino for the recommended matching and reference-plane guidance; the image shows pad geometry but does not prove that a 50 Ω trace can be dropped onto any layer without a redesign.

### Power, decoupling and RF layout

The LA66s accepts **1.8–3.7 V**. A nominal 3.3 V rail is within range, but the DC-DC converter or LDO must stay in regulation when the radio draws **108 mA at +22 dBm** and when the host asserts reset or drives GPIO. Do not power the module from a 5 V pin, a USB data line or a lithium cell without checking the cell's full charge/discharge window and protection circuit. If the host is 5 V logic, use a suitable level shifter; the module's stated 3.3 V I/O is not a tolerance for 5 V.

Place local decoupling close to each VCC/GND pair. The page does not publish a decoupling value or reference layout, so ask for the reference schematic and follow the manufacturer's recommendation. Keep the RF ground return short and continuous, avoid long stubs, and keep digital UART edges and power-switching nodes away from the antenna feed. The i-pex connector and SMD antenna pad are two antenna options, not two antennas to populate simultaneously unless the datasheet explicitly permits it.

The **<4 µA** headline needs a measurement plan. Build a current-sense path in the 1.8–3.7 V rail, measure sleep, receive and transmit windows at the actual firmware settings, and calculate average current from the join and uplink schedule. A product that wakes frequently, runs a high current sensor or drives a persistent external pull-up will not see the headline number. Account for battery self-discharge, regulator quiescent current and temperature. The module's −40…+85 °C operating range does not automatically qualify the battery or the enclosure.

### Host UART, reset, boot and GPIO

The main host interface is **Main TXD / Main RXD at 9600 baud**, according to §1.4. The page does not print flow control, parity, stop bits or an explicit 8N1 statement; 8N1 is the normal default for the LA66 family and should be confirmed from the AT command document and a scope/logic capture on the first build. Keep the UART lines short, put a known pull-up on the host RX if the module may be unpowered, and avoid back-powering the module through UART protection diodes when the host is on and the radio rail is off.

`RSTN` is the reset-related pad shown in the pinout. The page does not give polarity, pulse width, drive strength or whether it is open-drain. Do not assume it is identical to an older LA66 or to an active-high reset without checking. `BOOT0` appears in the figure, and the page says firmware is upgradable through UART, but §1 supplies no bootloader button, jumper or timing procedure. A production carrier should expose test points or a controlled boot path and document how recovery will be performed. Do not connect a pushbutton directly to a pad until the pad's electrical role and allowed voltage are confirmed.

The GPIO names in the pin figure are a hardware capability map, not a software guarantee. The article does not say which pads are 5 V tolerant, which have alternate UART/I²C/SPI functions, which are driven by the LoRaWAN stack or which are safe during boot. Reserve a pad only after checking the datasheet's alternate-function table. Inputs should be default-safe if floating, and outputs should not back-drive a powered-down host. If the design uses `ANT` and a coaxial cable, keep the feed's return path and mechanical strain relief in the enclosure design.

### AT commands, payloads and joining: verify on the exact firmware

The LA66s page itself does not list the AT command syntax. That is a documentation limitation, not a reason to invent a command set. The shared LA66 command family is documented on the original LA66 page and in Dragino's AT command manual. For example, the LA66 guide documents `AT+CFG`, `AT+NJM`, `AT+JOIN`, `AT+NJS`, `AT+SEND` and `AT+SENDB`; the LA66s host should use only the commands its own firmware release supports. The following examples are therefore **protocol checks to run after reading the LA66s AT manual**, not commands copied from the LA66s page.

A useful bench sequence is:

1. Send a plain `AT` and confirm a response; this proves UART wiring, baud and power before any radio action.
2. Query the version/band information supported by the module, then read the configured DevEUI, AppEUI/JoinEUI, AppKey, network join mode and region.
3. Register the values in the network server, select OTAA, and issue the documented join command.
4. Wait for a joined indication; if using a host state machine, implement a timeout and a bounded retry policy rather than blocking forever.
5. Send a short test payload on a known FPort and confirm the server decoder shows the exact bytes and port.
6. Disconnect the antenna? Never. Instead, connect a proper antenna or a shielded attenuator and check RSSI/SNR; a bare transmitter is not a valid test load.
7. Queue a downlink, keep the receive path open as required by the class, log the result and verify that the host receives the expected bytes.

A typical host-side uplink frame is constructed by the MCU, not by the LA66s. If the project uses FPort 2 and eight bytes, for example, the host must call the AT command with those bytes and then pass the same eight bytes to its network-server decoder. The LA66s page gives no payload map, so do not describe a byte as temperature, humidity or battery unless the host firmware defines it. Likewise, the LA66s does not provide a special “LA66s sensor decoder” for a universal payload.

OTAA keys are described as world-unique per module. Still, a production process must read and record the real identifiers from each unit, protect them from logs and spreadsheets, and avoid cloning a golden image that contains one unit's keys. Keep the join/EUI values in a secure manufacturing record. If the firmware supports key readback, control access; if it does not, plan a provisioning procedure with the vendor. The page gives no secure-element claim, so do not market the module as having one.

### Firmware update and recovery

The LA66s feature list says **firmware is upgradable via UART**. The article does not reproduce the bootloader entry sequence, tool, binary format, address, CRC, timeout, rollback behaviour or recovery mode. Treat the update path as a manufacturer-controlled procedure: get the current application note and tool, use a stable 3.3 V supply capable of radio current, preserve the original binary, and test on a sacrificial unit before production. Do not interrupt power during an update, and do not assume that a failed application image can always be recovered through the same UART pins without a boot pin.

A practical update record contains the module band code, old firmware version, new firmware version, tool version, host OS/driver, image checksum, operator, date and post-update `AT` results. After the update, repeat the join and payload test. If the host and radio are updated as a pair, record both versions; the LTS5 page specifically recommends keeping its ESP32 and LA66 firmware aligned. The LA66s page does not state such a cross-version rule, so derive one from the release note and validate it.

For production programming, ask Dragino whether the module can be flashed before board assembly and whether the tool supports a batch workflow. The public article does not state a factory-programming service. If the carrier board hides the boot/test pads, add accessible test points during design rather than cutting the enclosure later. Store recovery instructions with the asset record.

### Worked examples

#### Worked example 1 — current and battery life from the published numbers

Suppose a firmware schedule sends one 50-byte-class uplink every 15 minutes and otherwise sleeps. Use the module figures as a first approximation: 108 mA for the transmit burst, <9 mA during receive windows, and <4 µA in sleep. The average is `(I_tx × t_tx + I_rx × t_rx + I_sleep × t_sleep) / 900 s`, plus join retries and any host current. If `t_tx` is 0.4 s and `t_rx` is 0.1 s, the active charge is about `43.2 mC + 0.9 mC = 44.1 mC`, or 49 µA average before sleep, far above the <4 µA headline. Add a 3.3 V regulator's quiescent current and the host MCU; the result is an estimate, not a guaranteed battery life. The lesson is to budget the duty cycle, not quote the sleep figure.

#### Worked example 2 — supply window

A 3.3 V rail has a 3.0–3.6 V tolerance window. The LA66s needs 1.8–3.7 V, so the steady-state window fits, but the 108 mA +22 dBm transient can cause a poorly decoupled LDO to droop. Design the regulator with margin and measure the rail at the module's VCC/GND pads during a join and a maximum-power transmit. If the host uses a 5 V rail, level-shift the UART and do not power the radio from the 5 V pin. The module's 3.3 V I/O rating does not make the VCC pin 5 V tolerant.

#### Worked example 3 — dimension and keep-out check

Use the figure values 23.6 × 19.9 × 2.2 mm and allow the stated ±0.15 mm length/width and ±0.2 mm height tolerances. Add solder-fillet allowance, shield height and i-pex mating height; keep copper and components away from the antenna pad and the feed. The 2.15 g figure is the module mass, not the carrier assembly. If the enclosure has only 3 mm internal clearance, a 2.2 mm module plus a connector and cable will not fit, so revise the stack-up or choose a different antenna path. This is a mechanical sanity check, not a substitute for the manufacturer's drawing.

#### Worked example 4 — OTAA registration record

Create one row per module: asset ID, band suffix, DevEUI, JoinEUI/AppEUI, AppKey reference, firmware version, carrier revision, antenna type, test gateway, first-join date, RSSI/SNR and operator. Do not copy a DevEUI from a sample photo. If a module is replaced, destroy or revoke the old server registration, update the asset record and re-test the join. The LA66s's “world-wide unique OTAA keys” claim reduces accidental collision risk but does not remove the need for provisioning and secret handling.

### Acceptance testing and performance baseline

At board bring-up, verify continuity and polarity before applying power: VCC to the intended rail, all GND pads grounded, RSTN and BOOT0 in a known safe state, UART TX/RX crossed correctly, and the antenna path connected through a matching network or approved connector. Apply a current-limited 3.3 V supply, check for abnormal heating and confirm the module draws the expected sleep current once the firmware is idle.

Run a UART test at 9600 baud, then query version/band and OTAA configuration. Register the unit on a test network server and join through a known-good gateway with the antenna fitted. Send a small host-defined payload and verify the exact FPort and bytes. Queue a downlink and confirm that the host receives it and that the radio returns to the expected class behaviour. Repeat after a reset and after a power cycle to catch volatile settings.

Record RF performance at several positions with a controlled antenna and at least one representative enclosure. RSSI/SNR is more useful than a claimed metre range. Check that the TX current pulse does not brown out the carrier, that the host UART does not lock up during transmit, and that the module recovers from a gateway outage. Test the low and high ends of the intended temperature range if the product will be deployed there; the module's −40…+85 °C rating is a component claim, while the battery, enclosure and host may be the limiting parts.

For a production batch, sample the GPIO pins and antenna path on a flying-probe or bed-of-nails fixture if volume justifies it. Confirm the band suffix and firmware version, run a join/payload smoke test, and keep the log. The public page gives no factory test limits; agree them with Dragino and the contract manufacturer. Do not ship a unit whose only evidence is an LED blink or a serial banner.

### Maintenance and lifecycle

The LA66s is a soldered component, so field maintenance is usually board-level: inspect the antenna connector and cable for strain, check the enclosure for condensation and dust, verify the 3.3 V rail and ground integrity, and review the network-server record for silent devices. A board that stops joining after a firmware or gateway change should be checked at the UART with the same commands that passed at acceptance; a replacement module should not be fitted until the host rail, antenna and provisioning are proven.

Keep a lifecycle record for the module's band, firmware and antenna. When Dragino issues a new firmware release, read the changes for the LoRaWAN stack, regional parameters, UART bootloader and pin behaviour before rolling it out. Preserve the previous image and a recovery method. Because the LA66s is a bare SMD part, rework requires ESR/ESD controls and a reflow profile; do not attempt hot-air removal on a populated board without a documented process. Return suspect RF units to the distributor with the supply and antenna measurements.

For security, treat OTAA keys and DevEUIs as secrets where appropriate, protect manufacturing files, and remove test units from the production server after validation. If the host sends application data with personal or safety implications, add authentication and replay handling at the host/application layer; LoRaWAN network security protects the radio link, not every application-level misuse. The LA66s page makes no claim about a secure element, so do not invent one in a datasheet.

### Deployment scenarios

#### Scenario 1 — custom sensor board with a host MCU

A battery-powered sensor uses a host MCU to sample a probe, then wakes the LA66s over UART, sends a compact payload and returns to sleep. The host must power the 1.8–3.7 V rail, level-shift UART if needed, manage reset/boot, and budget the radio's TX and RX current. The LA66s handles LoRaWAN join and framing; the host handles the sensor's calibration, units, alarm thresholds and payload decoder. Use a local antenna matching review because the carrier ground plane is part of the RF design.

#### Scenario 2 — retrofit a legacy LoRaWAN device

An existing MCU board has a UART and a 3.3 V rail but an obsolete radio module. The LA66s can be a replacement only if the footprint, pin functions, antenna path, supply current, boot/reset and firmware command set are compatible. The pin names in the figure are not a drop-in guarantee. Build a comparison table against the old module, check the regional band and network-server configuration, and validate the new module's join and downlink behaviour before production.

#### Scenario 3 — Class A telemetry

Most battery sensors use Class A: the receiver opens after an uplink. The LA66s can support the appropriate class according to the firmware and AT command document; the public page does not enumerate classes, so verify this in the actual release note. Schedule uplinks according to the sensor and duty-cycle rule, and do not promise continuous downlink availability unless the class and network server are explicitly configured for it.

#### Scenario 4 — prototype on a breakout or evaluation carrier

For early work, buy the correct `LA66s-XXX` suffix and fit it to a carrier board that exposes UART, reset, boot, power and the antenna connector. Use a bench supply with current sensing and a proper antenna or attenuator. Do not solder the module onto a final board until the pinout has been checked against the current datasheet. If the plan is only to test a sensor concept, the existing LA66 USB adapter or Arduino shield may be faster than designing a carrier; those products use the older LA66 family, so confirm compatibility before mixing guides.

### Troubleshooting

| Symptom                                           | Likely cause                                                                                           | Check and corrective action                                                                                                               |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| No response to `AT`                               | Wrong TX/RX, wrong baud, module unpowered, reset/boot state or UART level mismatch                     | Confirm 9600 baud and Main TXD/Main RXD, 1.8–3.7 V VCC, common ground, safe reset/boot levels and 3.3 V logic                             |
| Module resets or distorts during transmit         | Regulator droop, long supply trace, insufficient decoupling or 5 V applied by mistake                  | Measure VCC at the pad during a +22 dBm burst, add local decoupling, use a properly sized regulator and never apply 5 V                   |
| Join never succeeds                               | Wrong band suffix, wrong keys, gateway channel plan or antenna not connected                           | Read the module's OTAA/version values, use a known-good gateway, confirm `LA66s-XXX` matches the region and fit a proper antenna          |
| Current is far above 4 µA in sleep                | A mode not entered, host pulls a pin high, UART leakage or measurement includes regulator/host         | Measure only the module rail with a suitable instrument, inspect pull-ups and ask Dragino which state the <4 µA figure describes          |
| GPIO works at bench but fails in product          | Boot-state load, host back-powering, missing level shift or a pin with a restricted alternate function | Review the datasheet pin table and power sequencing; remove loads that pull a boot pad high and add protection                            |
| Footprint does not fit                            | Used a web image as CAD, ignored tolerances or connector/shield height                                 | Use the current datasheet/land pattern, check pin-one orientation, add solder and connector clearances and review with the assembly house |
| RF range is poor                                  | Wrong antenna band, long feed, missing matching network, ground-plane cut or module in a metal box     | Compare with a known-good antenna, inspect the feed and reference plane, keep the antenna clear and measure RSSI/SNR                      |
| UART update fails                                 | Wrong tool/boot state, unstable supply, wrong image or missing recovery sequence                       | Obtain Dragino's current update note, use a stable 3.3 V supply, preserve the old image and test on a sacrificial board                   |
| Cannot find the full AT command list on this page | The LA66s article points to a separate AT command document and does not reproduce it                   | Use the current LA66s/LA66 AT manual, confirm commands against the firmware version and do not assume older LA66 syntax is identical      |

### Downloads and technical documents

| Resource                                                                                                     | Use                                                                                                             |
| ------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| [Dragino LA66s module page](https://wiki.dragino.com/docs/LoRa-Modules-and-Accessories/la66s-lorawan-module) | Official source, four figures, order codes and specifications                                                   |
| [Dragino LA66 module guide](https://wiki.dragino.com/docs/LoRaWAN-End-Node/LA66-LoRaWAN-Module/)             | Shared LA66 family background and AT command reference, to be checked against the LA66s firmware                |
| [Dragino downloads](https://www.dragino.com/downloads/)                                                      | Locate current LA66s datasheet, AT command manual, firmware and reference files                                 |
| [Dragino GitHub](https://github.com/dragino)                                                                 | Example code and release material where published                                                               |
| [Dragino support](mailto:support@dragino.com)                                                                | Ask for the exact LA66s reference schematic, land pattern and firmware release; Monday–Friday 09:00–18:00 GMT+8 |

The LA66s page itself is mostly specifications and four images. It does not offer a complete download table in the extracted body, so the links above deliberately point to the product page and Dragino's general download/support channels. Do not assume that a file titled “LA66” is the LA66s firmware; verify the product name, band and version before flashing.

### References and validation

* **Version difference from the older LA66 page.** The LA66s page states LoRaWAN **v1.0.4**, while the existing LA66 guide records v1.0.3 on the older product. Do not treat the two pages as interchangeable for firmware or certification.
* **Band range versus order code.** The specification line says 150–960 MHz, while order codes define eight named regional bands. The wide range is a family statement; the ordered suffix, antenna and regional plan determine the legal operating band.
* **Figure-only dimensions and pinout.** The prose gives no dimension table or full pin table. The numbers 23.6 × 19.9 × 2.2 mm and approximately 2.15 g come from the dimension figure; the pin drawing must be read with the current datasheet.
* **Power headline lacks a mode definition.** `<4 µA` is printed without a sleep-mode condition, while TX current reaches 108 mA at +22 dBm. Budget from measured duty cycle and do not quote the sleep number as average consumption.
* **AT document not embedded.** §1.4 names Main TXD/RXD at 9600 baud and points to an AT command document, but the page does not reproduce the commands or the UART framing. The examples in this guide are checks to confirm against the current LA66s manual.
* **No price or workbook row.** The LA66s is not listed in the 18 December 2026 retailer comparison workbook used for the other Dragino pages; this article makes no price claim and asks buyers to obtain a band-specific quotation.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino LA66 LoRaWAN module](dragino-la66-lorawan-module-shield-usb-adapter.md) · [Dragino LTS5 LoRa HMI](dragino-lts5-lora-hmi-touch-screen.md) · [Dragino LHT65N and LHT65S](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino RS485 converters](dragino-rs485-lb-rs485-ln-lorawan-converter.md) · [Dragino LoRaWAN IoT Kit v3](dragino-lorawan-iot-kit-v3.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
