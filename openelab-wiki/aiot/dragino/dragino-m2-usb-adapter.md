---
description: >-
  Dragino M.2 to USB adapter guide: NB-ST and LoRa-ST debugging, RUN and ISP
  modes, CP2102 versus CP1202 typo, USB-TTL pads, schematic, driver setup, baud
  rates, firmware recovery, limits and troublesho
keywords:
  - Dragino M.2 to USB adapter
  - Dragino M2-USB
  - M.2 to USB Adapter
  - NB-ST USB adapter
  - LoRa-ST USB adapter
  - Dragino CP2102
  - Dragino CP1202 typo
  - M2-USB schematic
  - NB-ST AT commands
  - LoRa-ST firmware update
  - Dragino ISP switch
  - LSN50v2 debug
  - NBSN95 debug
  - M.2 Key E USB adapter
---

# Dragino M.2 to USB Adapter: NB-ST and LoRa-ST Debugging, RUN/ISP Modes, CP2102 Driver and Schematic

{% hint style="info" %}
**A small debug and UART-programming adapter for Dragino NB-ST and LoRa-ST radio modules removed from products such as the NBSN95 or LSN50v2.** It is not a general-purpose M.2 NVMe enclosure or a LoRaWAN node. The page calls the bridge “CP1202” but the schematic shows **CP2102**, so install the Silicon Labs CP210x VCP driver. The documented firmware-update support is limited to LoRa-ST v3.x and NB-ST.
{% endhint %}

### What the Dragino M.2 to USB adapter is — and what it is not

The **Dragino M.2 to USB Adapter** is a USB-A circuit board with an M.2-style socket for a Dragino **NB-ST** or **LoRa-ST** module. Its stated purpose is “to fast debug the NB-ST and LoRa-ST module from Dragino.” A slide switch selects **RUN** for normal serial output and AT commands, or **ISP** for UART firmware updating. The page supplies a driver instruction, two operating procedures and a schematic; it does not present the adapter as an end-user product with an enclosure or as a way to use an arbitrary M.2 card.

The adapter is **not an M.2 NVMe-to-USB SSD dock**. The schematic names the socket `NGFF_M2_KEY_E_SHIELD`, a Key-E socket, and the only documented modules are the NB-ST and LoRa-ST. It does not say that PCIe, SATA, USB 3.x, Wi-Fi or cellular Key-E cards are supported, and it does not expose a general high-speed USB host for them. It is also **not the LA66-USB-LoRaWAN-Adapter**: the LA66 USB product is for the LA66 module family, while this board is the separate M2-USB debug accessory for NB-ST/LoRa-ST. The LTS5 is unrelated except that it is another Dragino product whose radio programming uses a separate port.

The adapter has **two images and no published packing list, price, enclosure, weight, dimensions, power rating, supported operating system list or full schematic BOM**. No `M2-USB` row appears in the 18 December 2026 Dragino retailer comparison workbook, and the official page quotes no price or detailed accessory bundle, so buyers must request a quotation and confirm the contents. Treat its role as a bench tool: open PCB, USB-A plug, slide switch and UART test pads. For field deployment, a bare board is not an enclosure or a production programmer.

The critical legal and electrical caution is also simple: remove the radio module only when the product is disconnected and the module is being handled with ESD precautions. The adapter documents the module types, not a hot-swap procedure. Do not insert a module while USB power is applied and do not assume every card has the same socket key, supply requirement or pin mapping.

### Variant, switch and interface matrix

| Element                   | What the official page and schematic show                                                 | What a buyer must confirm                                                                             |
| ------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Product name              | **M.2 to USB Adapter**                                                                    | Retail listing may call it `M2-USB`; verify it is this board, not an M.2 SSD enclosure                |
| Host connection           | USB-A plug on the PCB                                                                     | USB 2.0 Full-Speed USB-UART device; host port must supply bus power                                   |
| USB-UART bridge           | Page text says **CP1202**; schematic marks **U5 = CP2102**                                | Treat CP1202 as a typo and install the Silicon Labs CP210x VCP driver                                 |
| Module socket             | Schematic: `NGFF_M2_KEY_E_SHIELD`                                                         | Confirm the Dragino module's notch and pinout; Key-E does not imply general card support              |
| Supported module families | **NB-ST** and **LoRa-ST**, removed from products such as **NBSN95** or **LSN50v2**        | Check the specific module firmware and version before use                                             |
| Mode control              | Slide switch labelled **ISP / RUN**                                                       | Use RUN for serial/AT; use ISP only for the documented UART update path                               |
| UART test pads            | `USB-TTL-RXD`, `USB-TTL-TXD`, `GND`                                                       | The pads are labelled from the USB bridge side; verify TX/RX direction before adding a logic analyser |
| Expansion header          | `CON2`, four pins in the photo                                                            | No pinout or supported accessory is printed on the page                                               |
| Power and protection      | Schematic shows USB VBUS fuse `F1`, diode `D1` (US1M), and `BL8071CLAT33` 3.3 V regulator | Do not assume protection ratings or maximum current are published; inspect the actual board revision  |
| Status indication         | Photo shows onboard components/LED region; schematic includes an LED path                 | The page does not define LED colour or blink meaning                                                  |
| Firmware update scope     | **LoRa-ST v3.x and NB-ST** only                                                           | Do not attempt to flash an unsupported module merely because it physically fits                       |
| Driver                    | Silicon Labs USB-to-UART bridge VCP drivers                                               | The page's “CP2101” wording refers to the CP210x family; the schematic part is CP2102                 |

The board silkscreen in the photo reads **M2-USB Adapter V1.2**. That revision is useful for support, but the page does not publish a revision history or say whether all revisions use the same bridge. Match the physical marking to the schematic and ask Dragino before assuming a different revision is electrically identical.

### Official operating procedure

The page has four short sections, which can be turned into a careful bench sequence without adding unsupported settings.

#### RUN mode — inspect the module and send AT commands

1. Ensure the USB plug is disconnected and the switch is not being moved under power.
2. Remove the LoRa-ST or NB-ST module from a compatible Dragino product such as an NBSN95 or LSN50v2. Handle the module by its edges, observe ESD precautions and keep the connector clean.
3. Insert the module into the adapter's M.2 Key-E socket. Check that it is seated and that the notch and key align; do not force it.
4. Move the switch to **RUN**.
5. Plug the adapter into a USB port. Install the Silicon Labs CP210x driver first if the computer has not already enumerated a virtual COM port.
6. Open a serial terminal and select the baud rate required by the installed module firmware. The page explicitly says the baud rate “depends on the module firmware” and points to the specific device manual. It does **not** say 9600 baud for this adapter, so do not blindly reuse the LA66 baud.
7. Confirm that module output appears and that AT commands can be sent. If using the UART test pads, verify the bridge-side TX/RX labels before wiring an external analyser.

RUN mode is for observation and normal module operation. The adapter does not add a sensor, a power supply with published current rating, an antenna, a network server or a payload decoder. The module's own product manual remains the source for AT syntax, pin state, baud, band, sensor wiring and join procedure.

#### ISP mode — UART firmware update

1. Disconnect USB power before moving the switch.
2. Set the switch to **ISP**.
3. Plug the adapter into the PC and install/open the Dragino-provided update process for the module.
4. Follow the UART update steps in the applicable module documentation.
5. Do not interrupt power or unplug the adapter during writing.
6. After the update, disconnect, return the switch to RUN, reconnect and verify version, identity and normal AT output.

The notice on the page is narrow: **“The update only support LoRaST v3.x and NB-ST module.”** It does not say that the adapter can update every M.2-shaped Dragino module, an LA66, an arbitrary cellular module or a newer LoRa-ST version outside v3.x. It also does not reproduce the update tool, bootloader prompt, timeout, image format or recovery instruction. Obtain those from the exact module's manual and release package. If a module will not enter update mode, treat it as a compatibility or procedure question for Dragino rather than repeatedly toggling the switch under power.

### The CP1202 / CP2102 conflict — resolved by the schematic

Section 1.1 says: **“The USB TTL Chip of the adapter is CP1202. User need to install driver for CP2101 in PC first.”** Those two names are not a consistent chip family. The schematic image labels the USB-UART bridge **U5 as CP2102**. The driver link in the page is the Silicon Labs USB to UART Bridge VCP driver page, which is the correct family for CP2102. Together, the schematic and driver link resolve the practical instruction: **install the Silicon Labs CP210x VCP driver**.

This is a documentation typo rather than an unsolved chipset mystery. Still, verify the USB VID/PID and chip marking on the delivered board if the driver behaves unexpectedly. A CP2102 normally enumerates as a Silicon Labs virtual COM port; a CP2101/CP2102/CP210x driver package should support it, while a generic “USB serial” driver may not expose the right port or may fail on Windows. No firmware or driver package should be downloaded from an unofficial mirror. Use Silicon Labs and Dragino sources, keep the installer with the bench record and note the adapter revision.

The page does not publish a maximum baud rate, flow-control requirement, USB suspend behaviour or Windows/macOS/Linux compatibility matrix. Those depend on the bridge, driver and module. Start at the module manual's default speed, confirm a clean log at low baud, then change speed only if the firmware supports it. For long logs or firmware uploads, use a powered USB hub or a direct port rather than an unpowered passive hub.

### The official illustrations: what each figure shows

![Dragino M.2 to USB adapter photo showing the Key-E socket, USB-A plug, ISP/RUN switch and UART pads](https://wiki.dragino.com/assets/images/image-20240204105341-1-d910caddbc836c45a3fd58df1c1d5364.png)

_The adapter photograph shows the green M2-USB V1.2 board with an NB-ST module fitted, a USB-A plug, the ISP/RUN slide switch and the labelled USB-TTL-RXD, USB-TTL-TXD and GND pads._

The photograph is the only visual guide to the board layout. Confirm the switch position before inserting a module and treat the labelled pads as a convenient probe point, not as a published external-connector pinout. The module in the photo is illustrative; the page says the adapter is for NB-ST and LoRa-ST modules.

![Dragino M.2 to USB adapter schematic showing CP2102, Key-E socket, 3.3 V regulator and USB protection](https://wiki.dragino.com/assets/images/image-20230407172025-4-24cb4dab6ef5def8fc6ef11c97bc3372.png)

_The official schematic identifies U5 as a CP2102 USB-UART bridge and U1 as the NGFF M.2 Key-E socket, with USB power feeding a BL8071CLAT33 3.3 V regulator, fuse and diode protection, and the mode/reset network._

The schematic is the stronger authority for the bridge part and power path. Its title block says `STM32 Base / USB NB-IoT Ada...`, but the visible functional chain is the USB-UART bridge and M.2 socket; the page does not describe an STM32 application processor. Use the figure to trace the CP2102 resolution and ask Dragino for the revision-specific BOM before relying on JP5 or CON2.

### Schematic: what the circuit actually suggests

The second official image is titled **“STM32 Base”** in its title block and has `MODEL: USB NB-IoT Ada...` text. That title block is not a guarantee that the adapter is an STM32 board; the visible circuit is dominated by the USB-to-UART bridge, the M.2 socket, regulator and protection components. Read the figure as the manufacturer's circuit reference for this PCB.

| Part / net                       | Visible schematic role                    | Practical meaning                                                                                       |
| -------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **U5: CP2102**                   | USB-to-UART bridge                        | Explains the virtual COM port and the correct CP210x driver                                             |
| **U1: NGFF\_M2\_KEY\_E\_SHIELD** | M.2 Key-E socket with shield              | Mechanical and electrical interface to the Dragino NB-ST/LoRa-ST module                                 |
| **U2**                           | USB-A connection                          | Bus power and USB data to the bridge                                                                    |
| **F1 and D1 (US1M)**             | Fuse and diode on the USB/VBUS path       | Basic input protection; ratings are not stated on the product page                                      |
| **BL8071CLAT33**                 | 3.3 V regulator from USB VBUS             | Adapter/module rail is derived from USB; the module current demand and thermal margin are not published |
| **SW1**                          | Boot/mode switch associated with ISP/RUN  | Used to put the module into its UART update state rather than hot-swapping the radio                    |
| **RST/NRST network**             | Reset pull-up and related control         | A reset network is present; do not assume the switch alone replaces the module's required reset timing  |
| **JP5 header**                   | Test/jumper header                        | No usage procedure is printed; probe only with the schematic and a known ground                         |
| **UART on PA2/PA3**              | Bridge UART connected to module-side pins | The image shows the bridge's UART route; confirm test-pad TX/RX orientation before connection           |
| **USB-TTL pads**                 | `USB-TTL-RXD`, `USB-TTL-TXD`, `GND`       | Useful for a logic analyser or external UART, but not a substitute for the module pinout                |
| **CON2**                         | Four-pin header                           | No pin function is published in the page text                                                           |

The adapter is bus-powered. That makes bench use convenient but does not prove it can supply every module mode, especially TX current bursts. If the radio resets when it transmits, use a known-good USB port/hub with adequate current and ask Dragino for the board's current budget; do not connect an external supply to an unknown header without a schematic review. Keep the adapter on a non-conductive surface, avoid touching the socket or module while powered, and disconnect USB before changing the module or the ISP switch.

The circuit title and the page's `CP1202` typo also illustrate why the official text must be read with the figure. The schematic is the stronger source for the bridge part, while the module manuals are the stronger source for UART speed, AT commands, firmware scope and electrical limits. Neither source should be stretched to cover PCIe, NVMe, general M.2 Key-E, LA66 or LTS5 functionality that the page never claims.

### Which Dragino products use removable NB-ST or LoRa-ST modules?

The page names the **NBSN95** and **LSN50v2** as examples of Dragino products from which a LoRa-ST or NB-ST module can be removed. It does not provide a complete compatibility list. A product may contain a module that looks similar but has a different firmware, band, pinout or mechanical key. Check the product label and the module marking, remove power, and verify the module is the documented NB-ST or LoRa-ST before inserting it into the adapter.

The adapter is therefore a **service and development accessory**, not a field upgrade kit. A customer who wants to update a deployed LSN50v2 or NBSN95 should normally use that product's documented field-update path rather than opening an enclosure and removing the radio. If removal is required, record the serial number, module marking, firmware version and physical orientation. Take a photo before removal. Use an ESD mat and wrist strap, avoid touching the gold fingers and do not bend the module while releasing the latch.

There is no `M2-USB` row in the 18 December 2026 retailer comparison workbook to confirm that a given reseller stocks the adapter or what a reseller includes. Ask the seller to confirm the exact board revision and connector, whether a USB cable is included, and whether an M.2 module is supplied; keep the adapter's role in the quotation clear if it is being bought only for one debug session.

### Drivers, serial ports and host setup

Install the **Silicon Labs CP210x VCP driver** from the manufacturer's official download page or the link in Dragino's article. On Windows, confirm that a new COM port appears in Device Manager under Ports. On macOS, look for a `/dev/cu.SLAB_USBtoUART` or similar device; on Linux, check `dmesg`, `lsusb` and `/dev/ttyUSB*`. Do not install a random “CP1202” driver found by search, because the part named in the prose is not the bridge shown in the schematic.

Open the serial terminal with the module's documented baud rate, data bits, parity, stop bits and flow control. The adapter page intentionally leaves baud to the module manual. If no output appears, try the normal RUN mode, verify the module is seated, check that the switch is not in ISP, and test a loopback or logic-analyser connection at the labelled `USB-TTL-TXD`/`USB-TTL-RXD` pads. Do not short the test pads while USB power is on unless you know the output type and voltage.

For a logic analyser, connect the analyser ground to the labelled `GND` pad and probe the bridge-side test pads. The labels are named from the USB-UART side, so the pad marked `USB-TTL-RXD` may not be the signal you expect on the module's TX line. Confirm with the schematic and a known idle-high UART. If you need to decode module traffic, trigger on the first byte after reset and record both directions; the module may emit a banner before accepting commands.

On Linux, permission errors are a host policy issue, not evidence that the adapter is broken. Add the user to the serial dialout/uucp group or use a udev rule with appropriate permissions. On macOS, choose the `/dev/cu.*` call-out device rather than a Bluetooth or unrelated port. On Windows, close vendor utilities before opening a second terminal; two programs cannot normally own the COM port at once. Keep driver version, OS and adapter revision in the support ticket.

### Firmware update scope and recovery

The page says the update path is for **LoRa-ST v3.x and NB-ST**. That scope is narrow enough to put in a pre-flight checklist. Before entering ISP mode, confirm the module family, firmware version, band and the update image from the module's own documentation. Do not flash an image merely because the filename resembles the module name. Do not assume that a newer LoRa-ST outside v3.x is supported, and do not use ISP mode to experiment with an LA66 or LTS5 image.

The adapter page does not print the bootloader entry timing, flash tool, image checksum, erase policy or recovery instructions. Consequently, this guide cannot honestly supply a universal “hold reset, press switch, wait two seconds” recipe. Get the exact procedure for the module revision from Dragino. Use a stable USB port and a short known-good cable, close other serial applications, and do not interrupt power during erase or write. If the tool warns about the wrong target or image, stop and check compatibility before retrying.

Recovery after a failed update depends on the module's bootloader. Some UART bootloaders can be re-entered with the ISP switch and reset sequence; others need a factory image or a programming fixture. Because the page does not state this for every NB-ST/LoRa-ST revision, ask Dragino before assuming a bricked module can be recovered from the adapter alone. Keep a known-good module and a backup image available for the bench. If a unit repeatedly fails at the same address, compare the checksum and power supply rather than increasing retries.

### Bench workflow: from unknown module to verified state

#### Step 1 — Prepare a controlled workspace

Use an ESD-safe mat, an antistatic wrist strap and a non-conductive surface. Have the module's product manual, the adapter revision, a known-good USB cable and a labelled container for the module. Do not open the source product until it is disconnected from power and from any sensor or battery. Photograph the module orientation and connector before removal.

#### Step 2 — Record the identity safely

Record the source product, serial number, module marking and firmware version if readable. Do not publish a photograph containing an IMEI, SIM identifier, network key or other personal data. The adapter is a diagnostic tool; the asset record should identify which radio was removed, when and why. If the module has a SIM or antenna, isolate it according to the product manual.

#### Step 3 — Connect in RUN mode and establish a baseline

Insert the module with the key aligned, move the switch to RUN and connect USB. Confirm the CP210x serial port. Set the module's documented baud and framing, open the terminal and capture the reset banner. If the module emits no banner, confirm it is not in a low-power state and check the module's AT wake or reset sequence. Save the raw log before changing any setting.

#### Step 4 — Confirm AT communication and identity

Send only the commands listed in the specific module manual. Confirm a response, check version, band and identity fields, and note any error codes. Do not send a join, network or destructive firmware command until the module is on the intended antenna and the test network server is prepared. The adapter does not create an RF load; an unconnected antenna port is not a safe place to transmit.

#### Step 5 — Prove the host sees the intended bytes

If a logic analyser or second UART is available, probe the labelled USB-TTL pads and confirm the terminal echo matches the module's TX/RX traffic. This step is especially useful when the terminal shows garbage: it separates a baud/framing error from a cable or driver problem. Do not use the adapter's `CON2` or `JP5` pins as a generic power output without the schematic and Dragino's guide.

#### Step 6 — Update only a supported module

For an NB-ST or LoRa-ST v3.x, disconnect USB, move to ISP, reconnect and start the module-specific update tool. Verify the port and image, start the transfer, leave the board untouched and wait for completion. If the tool fails, capture the exact error and stop; do not switch modes while power is applied. Save the log and the old/new version record.

#### Step 7 — Return to RUN and re-test

Disconnect, set RUN, reconnect and open the terminal at the module's baud. Verify the version and identity, then run a harmless AT query and, if appropriate, a test uplink through a proper antenna. Record the result. The update is not complete until the module passes the same basic checks that were captured before the procedure.

#### Step 8 — Reinstall and label

Disconnect USB, remove the module carefully, reinsert it into the source product or store it in an ESD bag. Restore the product's power and sensor connections; confirm normal operation before closing the enclosure. Label the adapter with its revision and the last test date. Store the driver/installer, module manual, update log and any recovery notes with the test bench.

### Worked examples

#### Worked example 1 — distinguishing the bridge typo

A Windows PC does not recognise the adapter and the user searches for “CP1202 driver”. The search returns unrelated chipsets. Read the schematic: **U5 is CP2102**. Install the Silicon Labs CP210x VCP driver, then check Device Manager. The failure was caused by treating a typo as a part number; the schematic and official driver link resolve it. If the board still does not enumerate, check the USB cable/port and board revision rather than downloading another driver.

#### Worked example 2 — baud-rate selection

Module A's manual says its serial interface runs at 9600 baud; Module B's manual says 115200. The M2-USB page only says “set the correct baud rate” and points to the device manual. Start with the exact module's documented value. If the terminal shows readable bursts at 9600, record that; if it shows stable garbage at 9600 and the manual says 115200, change both ends to 115200. Do not assume that a generic serial terminal default is correct.

#### Worked example 3 — update scope check

A bench technician has a LoRa-ST marked v3.x, an NB-ST and an unrelated M.2 Key-E cellular module. The page permits ISP updates for **LoRa-ST v3.x and NB-ST** only. The cellular module is outside the documented scope even if it fits physically. Stop and ask Dragino for its own programming fixture and firmware process. This avoids damaging a module or writing an incompatible bootloader.

#### Worked example 4 — USB bus power and TX transient

The module transmits at high power while the adapter is on a cheap unpowered hub. The module resets or the COM port disappears. The schematic takes power from USB VBUS through a fuse and a 3.3 V regulator, but the page publishes no current rating. Try a direct USB port or a powered hub, use a short data cable and measure the 3.3 V rail if possible. Do not assume that the adapter's regulator can support every module and antenna combination. If the problem repeats, ask Dragino for the regulator's current margin and the module's peak current.

### Acceptance testing and performance baseline

For a newly received adapter, inspect the PCB for damaged pads, bent connector pins, loose switch and correct revision marking. With USB applied and no module fitted, confirm that the computer enumerates the CP210x bridge and that no port appears as an unknown device. Check that the board does not overheat. Do not insert a module while powered.

With a known-good supported module in RUN mode, verify that the serial port opens at the module's baud, the boot banner and AT responses are stable, and a long idle session does not drop the port. Exercise the switch only with USB disconnected. For an intended update, perform a sacrificial update on a spare module, confirm the tool's completion message and verify the version after returning to RUN. Record the exact board revision, bridge VID/PID, driver version and image checksum.

For a production or service bench, define a pass/fail checklist: port enumeration, RUN-mode AT response, identity/version capture, ISP-mode update result and post-update smoke test. Keep a spare known-good module and a known-good USB cable. If the adapter will be used for many modules, add a labelled test board and record which module was last processed. The page gives no environmental or EMC rating, so keep it in a dry, ESD-controlled bench environment rather than a field kit.

### Maintenance and lifecycle

The adapter is a bare PCB; maintenance is mostly inspection and clean handling. Check the USB plug, switch, socket and test pads for mechanical damage. Clean dust with a dry antistatic brush; do not use solvents that may damage the connector or silkscreen. Do not touch the gold contacts. Store it in an antistatic bag or a dry bench drawer, away from loose metal and heavy objects that can pressure the switch or connector. Keep the official driver installer and the schematic with the bench record.

Because the product page does not publish a firmware update for the adapter itself, do not assume there is one. The CP2102 is a USB-UART bridge; its driver is a host-side VCP driver, not a module firmware image. If a new OS release removes the old driver, check Silicon Labs' current signed driver and test enumeration before a service visit. Do not flash the adapter as if it were a radio. If the bridge is damaged, replace the board or send it to Dragino rather than reworking the USB-A plug.

Asset lifecycle should also include the source products. A module removed from an LSN50v2 or NBSN95 should be reinstalled with the correct orientation and gasket/seal if the enclosure has one. If a module or serial number is retired, remove its network-server entry and archive the record. Do not leave a debug adapter connected to a live product as a permanent antenna or power path; the adapter is for service, not for extending the radio's enclosure or RF performance.

### Deployment scenarios

#### Scenario 1 — bench diagnostics for an NBSN95

An NBSN95 is not responding as expected. Remove its NB-ST module after disconnecting power, insert it into the M2-USB, select RUN and capture the serial banner at the baud in the NBSN95 module manual. Confirm power, AT responder and identity before assuming a cellular-network fault. Remember that the adapter does not provide the antenna, SIM environment or enclosure of the original product; it only exposes the module's UART.

#### Scenario 2 — LoRa-ST v3.x firmware recovery

A LoRa-ST v3.x module needs a firmware update. Put the module in the adapter, disconnect USB, set ISP, reconnect and use the module-specific UART update tool. Confirm the image and band before starting. Return to RUN and verify the version and the normal AT or sensor output. Do not generalise this procedure to a different LoRa-ST version without confirming support.

#### Scenario 3 — logic-analyser investigation

A host product's serial log is unstable. Use the adapter's labelled USB-TTL pads and ground to inspect the bridge-side UART with a logic analyser. This is useful for separating a driver/host issue from a module issue. It does not expose every module pin, so consult the relevant product schematic for module-side signals and never connect an analyser beyond its voltage rating.

#### Scenario 4 — distributor or repair bench

A repair centre receives modules from several Dragino products. It creates a bench station with the correct driver, a grounded mat, a powered hub, a known-good USB cable, a sacrificial supported module and a log template. Each module is recorded by product, serial, firmware, mode, test result and return status. The adapter is not used to test unknown M.2 cards; those are referred to their own manufacturer. This controlled process is more valuable than adding an unverified “universal” socket.

### Troubleshooting

| Symptom                                                   | Likely cause                                                                       | Check and corrective action                                                                                                      |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| No COM port appears                                       | Driver not installed, bad USB port/cable, board not powered or PCB fault           | Install the Silicon Labs CP210x VCP driver, try a direct port and known-good cable, check the board revision and USB enumeration |
| Device appears as unknown                                 | Wrong or unsigned driver, USB hub issue or damaged bridge                          | Check VID/PID, use the official driver, remove hub and test another computer                                                     |
| Port opens but no output                                  | Switch in ISP, module not seated, wrong baud/framing or module asleep              | Set RUN with USB disconnected, reseat the module, use the module manual's baud and check its wake/reset procedure                |
| Garbled output                                            | Wrong baud, parity/stop bits or logic level; possible serial contention            | Start at the documented default, close other terminals and probe the labelled UART pads with a logic analyser                    |
| AT commands do not respond                                | Module not in normal application, wrong RX/TX or command unsupported               | Confirm the module manual, verify bridge-side test pads and use only supported syntax; do not assume LA66 commands apply         |
| Update tool rejects the module                            | Not an NB-ST/LoRa-ST v3.x, wrong image, wrong port or wrong boot mode              | Check the page's update scope, disconnect and set ISP, verify the exact module manual and image checksum                         |
| Update stops midway                                       | Power/USB interruption, hub load, tool timeout or damaged module                   | Keep the adapter on a stable direct/powered port, do not touch it, record the error and follow the module's recovery procedure   |
| Module resets during radio activity                       | USB bus current limit, regulator margin, poor cable or RF mismatch                 | Use a proper antenna/load, a direct or powered USB port, short cable; ask Dragino for current ratings before adding a supply     |
| Module physically will not fit                            | Wrong M.2 key/notch, shield or connector height, module not the documented type    | Compare with the NB-ST/LoRa-ST drawings; do not force the socket or file the PCB                                                 |
| Adapter works, but the product fails after reinstallation | Module not fully seated, connector/wire disturbed, ESD damage or wrong orientation | Reopen power-off, inspect and reseat, verify the product's manual and restore the original configuration                         |

### Downloads and technical documents

| Resource                                                                                                        | Use                                                                                                       |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| [Dragino M.2 to USB Adapter page](https://wiki.dragino.com/docs/LoRa-Modules-and-Accessories/m2-usb-adapter)    | Official source, operating sections and schematic figure                                                  |
| [Silicon Labs USB-to-UART bridge VCP drivers](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers) | CP210x host driver page linked from the Dragino article; the schematic identifies CP2102                  |
| [Dragino downloads](https://www.dragino.com/downloads/)                                                         | Locate the NB-ST, LoRa-ST and source-product manuals and update tools                                     |
| [Dragino GitHub](https://github.com/dragino)                                                                    | Firmware and example material where published                                                             |
| [Dragino support](mailto:support@dragino.com)                                                                   | Confirm board revision, supported module versions and recovery procedure; Monday–Friday 09:00–18:00 GMT+8 |

The M2-USB article has **no separate datasheet, packing list, price table or firmware download** in its extracted body. Its schematic is the second image, and the photo is the first. This guide does not invent a driver version, firmware file or pinout that the article does not supply. Ask Dragino for the current PCB schematic/BOM if you need to use `CON2`, `JP5` or an external supply.

### References and validation

* **CP1202 versus CP2102 conflict.** §1.1 calls the chip “CP1202” and says to install the “CP2101” driver. The official schematic marks **U5 = CP2102**, and the linked Silicon Labs page is the CP210x VCP driver. The practical resolution is CP2102/CP210x; confirm the physical revision before troubleshooting.
* **No published electrical limits.** The page names the regulator `BL8071CLAT33` and shows USB power, a fuse and a diode in the schematic, but gives no input current, 3.3 V current limit, USB speed, baud ceiling, temperature range or protection rating. Do not assume it can power every module or antenna condition.
* **Limited update scope.** The page says firmware update applies only to **LoRa-ST v3.x and NB-ST**. The update tool and boot-entry procedure are not printed, and other modules are not declared compatible.
* **No general M.2 support.** The schematic says Key-E, but the article only describes Dragino NB-ST and LoRa-ST debugging. It is not an NVMe enclosure, a cellular modem dock or a general-purpose M.2 USB reader.
* **No workbook price or bundle evidence.** `M2-USB` has no row in the 18 December 2026 retailer comparison workbook, and the official page does not list a price, cable, enclosure, module or accessory bundle. Confirm what is actually shipped with the seller.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino LA66 LoRaWAN module](dragino-la66-lorawan-module-shield-usb-adapter.md) · [Dragino SN50v3](dragino-sn50v3-generic-sensor-node.md) · [Dragino LTS5 LoRa HMI](dragino-lts5-lora-hmi-touch-screen.md) · [Dragino LoRaWAN IoT Kit v3](dragino-lorawan-iot-kit-v3.md) · [OpenELAB Wiki home](../../)
