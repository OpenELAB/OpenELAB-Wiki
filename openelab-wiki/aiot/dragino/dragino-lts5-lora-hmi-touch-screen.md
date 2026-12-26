---
description: >-
  Dragino LTS5 LoRa HMI touch-screen guide: ESP32-S3 and LA66 architecture,
  SquareLine and ESP-IDF workflow, firmware ports, P2P and LoRaWAN Class C panel
  frames, payload examples, downloads, order code
keywords:
  - Dragino LTS5
  - LTS5 LoRa HMI
  - LTS5 touch screen
  - Dragino LoRa HMI
  - LTS5 ESP32 LA66
  - LTS5 SquareLine Studio
  - LTS5 firmware flashing
  - LTS5 LoRaWAN Class C
  - LTS5 P2P panel data
  - LTS5 AT+SEND
  - Dragino LA66 display
  - LTS5 panel type
  - LTS5 datasheet
  - LoRa HMI display
---

# Dragino LTS5 LoRa HMI Touch Screen: ESP32-S3, LA66, SquareLine, P2P and LoRaWAN Class C

{% hint style="info" %}
**A wall-mountable 5-inch HMI panel with an ESP32, a Dragino LA66 LoRa radio and an open-source UI project.** It is a development platform, not a finished dashboard appliance: Dragino explicitly asks buyers to confirm that they can develop the firmware and interface they need. Pay close attention to ESP-IDF 5.2.x, SquareLine Studio 1.4.2/1.5.0, the separate ESP32 and LA66 USB ports, and the documented gaps in the two application examples.
{% endhint %}

### What the Dragino LTS5 is — and what it is not

The **LTS5** is a 5.0-inch colour touch-screen display built around an ESP32 MCU and a **Dragino LA66 LoRa module**. The ESP32 runs the graphical interface, Wi-Fi and Bluetooth functions and the application logic; the LA66 handles private-LoRa or LoRaWAN communication. The display has an 800 × 480 IPS capacitive panel, an RS485 interface, a 5 V DC input and a wall-mountable enclosure rated **IP52** by the manual. Its software is open source, and the UI can be designed in SquareLine Studio and built with ESP-IDF.

The important qualification appears in §1.1: _“This product is open source product. It required customer to do future development for their own project, please confirm if you have the ability to do this before purchase.”_ The shipped examples demonstrate mechanisms — a two-screen local UI, peer-to-peer panel messages and a LoRaWAN Class C dashboard — but they are not a polished, installer-configurable product with a web setup wizard. A systems integrator is expected to compile, brand and test the final application.

Three distinctions prevent most procurement mistakes:

1. **LTS5 is not a LoRaWAN sensor.** It has no temperature sensor and no OTAA identity of its own. In the examples it displays data sent by an LHT65N, a switch input or a network-server downlink. The internal LA66 has the radio and the LoRaWAN stack.
2. **The two USB ports are not interchangeable.** The shell exposes **USB2 for the ESP32** and **USB1 for the LA66**. Dragino warns that connecting the wrong interface during programming prevents the burn.
3. **The example UI and production UI are different projects.** The Hello World exercise teaches SquareLine export and ESP-IDF integration. A customer dashboard needs its own screen design, state handling, validation, versioning and update policy.

The LTS5 is also not an industrial panel PC: the manual publishes no shock, vibration, EMC immunity, touch-glove, chemical-cleaner or four-corner ESD rating, and the IP52 rating protects against limited dust ingress and dripping water rather than washdown. It has no published battery, PoE supply or relay output. Those missing qualifications matter when comparing it with a commercial HMI.

### Variant, hardware and order-code matrix

The wiki lists one finished product part number, **LTS5**, with no band suffix. That is unusual because the LA66 family is normally ordered by frequency band. Before ordering, ask the supplier which LA66 variant and antenna connector are fitted, and confirm that the regional band matches the intended gateway. The radio section quotes **870–960 MHz**, which spans several regional allocations but does not identify a single legal band plan.

| Item             | LTS5 implementation                                                                                  | What to verify before purchase                                                                                                                                  |
| ---------------- | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Core processor   | §1.1 calls it an ESP32; §1.2 calls it **ESP32-WROOM**; §5.1.1 selects **ESP32-S3** in the flash tool | Ask Dragino for the board revision and exact module; do not assume generic ESP32 binaries will boot                                                             |
| Memory claim     | §1.2 prints **8 MB RAM and 16 MB ROM**                                                               | Treat as a marketing/specification line until the module and schematic confirm it; standard ESP32-WROOM and ESP32-S3 parts do not normally use that combination |
| LoRa radio       | Dragino LA66, external antenna path not described in the page text                                   | Confirm LA66 band, firmware version, antenna supplied and connector type                                                                                        |
| Display          | 5.0-inch, 800 × 480, RGB, capacitive touch, active area 120.7 × 75.80 mm                             | No glass, brightness, contrast, viewing-angle or surface-hardness figure is published                                                                           |
| Wireless LAN     | 802.11b/g/n, 2.4 GHz, up to 150 Mbit/s in 802.11n                                                    | No WPA mode, antenna gain, max clients or CE/FCC statement is given on this page                                                                                |
| Bluetooth        | V4.2 BR/EDR and LE, Class 1/2/3, AFH, CVSD and SBC                                                   | No radio power, range or BLE profile is published                                                                                                               |
| Wired interface  | RS485 is listed in Features; §4 says “LoRaWAN RS485 Alarm” but provides no body text                 | Confirm connector pinout, transceiver, termination, bias and supply from the schematic                                                                          |
| Supply           | External 5 V DC adapter                                                                              | No current draw, hold-up, brown-out or PoE figure is published                                                                                                  |
| Enclosure        | Wall attachable; IP52; −20…+70 °C operation; −30…+70 °C storage                                      | No enclosure material, dimensions, weight, IK rating or condensation rating is published                                                                        |
| Packing list     | LTS5 screen, **5 V 2 A DC power adapter**, USB Type-C program cable                                  | No antenna, mounting screws, RS485 plug or screwdriver is listed                                                                                                |
| Order code       | **LTS5**                                                                                             | No frequency band or accessory suffix is shown                                                                                                                  |
| Open-source code | `dragino/LoRa-HMI-Touch-Screen`                                                                      | Pin the commit or release; confirm licence and toolchain versions yourself                                                                                      |

The workbook row adds buyer useful but non-official price context. On the 18 December 2026 Dragino retailer comparison workbook, **IoT-Shop** lists `DG-LTS5` at **€89.13 including VAT** and **Antratek** lists `LTS5` at **€94.01 including VAT / €79 excl. VAT**. **EXP-Tech** lists `LTS5` at **€68.70 excl. VAT**. These are snapshots, not list prices, and differing VAT treatment means the columns should not be compared without normalising tax. No workbook column proves that a power supply, antenna or the correct regional LA66 variant is included; use Dragino's packing list and obtain the bundle in writing.

### Official specifications

| Subsystem             | Dragino-published value                                          | Practical interpretation                                                                                                       |
| --------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| LoRa frequency        | 870–960 MHz                                                      | Covers multiple bands; order/delivery band must be confirmed                                                                   |
| LoRa transmit power   | +22 dBm constant maximum                                         | Depends on band, regional limit and active LA66 firmware setting                                                               |
| LoRa sensitivity      | −148 dBm                                                         | No spreading factor, bandwidth or packet error rate is stated; cannot be used as an SX1276-style comparison without qualifiers |
| TCXO                  | Yes                                                              | Aids RF stability at temperature; no ppm or frequency-error figure is printed                                                  |
| LoRa TX current       | <90 mA at +17 dBm; 108 mA at +22 dBm                             | LA66-radio figures, not complete LTS5 input current                                                                            |
| LoRa RX current       | <9 mA                                                            | Does not include ESP32, display backlight or RS485 load                                                                        |
| Wi-Fi                 | 802.11b/g/n; 150 Mbit/s in 802.11n; A-MPDU/A-MSDU; 2412–2484 MHz | 2.4 GHz only; page prints “zero point four μ S” protection interval, presumably 0.4 µs                                         |
| Bluetooth             | V4.2 BR/EDR and LE; Class 1/2/3                                  | Class is an endpoint capability claim, not a measured range                                                                    |
| Display               | 5.0 inch; 800 × 480; IPS capacitive; RGB                         | UI project must be exported at 800 × 480                                                                                       |
| Display active area   | 120.7 × 75.80 mm                                                 | Do not print overlays from another 5-inch panel's glass without checking this                                                  |
| Power                 | External 5 V DC adapter                                          | Supply current and barrel-jack polarity are not printed in the accessible article text                                         |
| Operating temperature | −20 to +70 °C, no dew                                            | No humidity curve or solar-loading derating is supplied                                                                        |
| Storage temperature   | −30 to +70 °C, no dew                                            | Confirm before cold-chain or unheated-enclosure deployment                                                                     |
| Enclosure rating      | IP52                                                             | Dust-protected and dripping-water protected; not outdoor rain- or washdown-rated                                               |
| RS485                 | Listed as a feature                                              | Electrical standard alone does not establish Modbus master/slave role, speed or register map                                   |

### Specifications the manual does not publish

The manual leaves a number of procurement-critical values unstated. **Input current** is the largest gap: the LA66 radio current is given, but the 5-inch backlight and ESP32 can dominate a 5 V supply, especially during Wi-Fi transmission and full-brightness rendering. No peak, average, sleep or backlight-off value is printed. Nor is there a battery, charger, PoE input or supply-hold-up specification.

The page does not state **processor part number**, RAM/flash configuration beyond the inconsistent heading, flash size, PSRAM use, display controller, touch controller, RS485 transceiver, ESD protection, buzzer, relays, digital I/O, microSD, speaker, microphone, RTC or watchdog. It gives no **mechanical drawing**, front-panel cut-out, enclosure material, mass, cable-entry or mounting-hole dimensions. The visible reference list links a mechanical drawing, but its values are not reproduced in the article text.

On software, the article names VS Code, ESP-IDF, SquareLine Studio and LVGL, but publishes no **factory firmware version**, recovery-image procedure, secure-boot policy, partition table, OTA rollback rule, licence inventory or supported commit of the example repository. It does not say whether the 5 V supply is applied through the shell connector, USB-C power, a terminal block or more than one of these. These are document gaps, not proof that the hardware lacks the feature.

### Retailer claims versus the official manual

The workbook confirms LTS5 as a distinct product and gives three reseller prices. It does not add a frequency-band suffix, an antenna, an RS485 plug or a software licence. The name `DG-LTS5` at IoT-Shop is a reseller SKU; Dragino's part number remains `LTS5`.

There is also overlap between the workbook's “Dragino” category and earlier pages. LTS5 is not a LoRaWAN gateway, sensor or RS485 bridge. Its LA66 can be programmed for LoRaWAN or private LoRa, and its RS485 interface appears only as a feature heading: the page provides no Modbus register map and no working RS485 example body. If a project must convert RS485 registers into uplinks, a tested converter such as an RS485-LB/LS/LN or a documented host firmware build is the lower-risk path.

### The official illustrations: what each figure shows

![Dragino LTS5 front panel showing alarm, button, occupancy, water-leak, door and temperature-humidity cards](https://wiki.dragino.com/assets/images/image-20241226135550-1-93074b4a5980584d7062415987e912d8.png)

_The LTS5 product view: a white wall-mounted panel with a green RS485 connector/cable, showing example facility-status cards rather than a fixed factory UI._

The photo is illustrative. The cards shown in it are project examples; the wiki expects the integrator to design their own screens in SquareLine Studio. The green connector demonstrates the presence of an RS485 path, but the photo cannot establish pinout or whether termination is fitted.

![LTS5 LoRa central display architecture with LHT65N, door sensor and push button feeding a cloud and the HMI panel](https://wiki.dragino.com/assets/images/image-20240916101737-1-593d5dbede453bb6d2fd3e84301feeff.png)

_The official “LoRa Central Display” concept for Example Project 1: field devices send data through LoRa and a cloud path to the LTS5, which presents status and can drive an alarm beacon._

This is the only content under §3. The article has no prose, payload table, code path or wiring for Example Project 1, so the figure should be treated as a concept diagram rather than an implementation specification.

![SquareLine Studio launcher and project setup for an 800 by 480 desktop LVGL project](https://wiki.dragino.com/assets/images/1727229582471-566-e6d0c818dfd502810028b10e01fe5318.png)

_Selecting the desktop “Eclipse with SDL” target, LVGL 8.3.11 and 800 × 480 resolution in SquareLine Studio._

The settings matter because generated code is tied to the LVGL API version and the output geometry. A newer SquareLine release may generate a different file layout or API usage that Dragino's example project does not consume directly.

![LTS5 example panel showing received LoRa information after a peer-to-peer AT command](https://wiki.dragino.com/assets/images/image-20250208181700-8-88859b57c1d5728a3a0cf3cdf5028bd6.jpeg)

_The P2P demonstration result: after the LA66 receives the test message, the LTS5 renders the Kitchen-Fridge1 sensor panel on its 800 × 480 screen._

The displayed values come from the example AT command in §5.2, not from a live LHT65N transmission. It is a useful end-to-end loopback: serial command into one LA66, RF reception by the LA66 inside the LTS5, then rendering by the ESP32.

![Dragino flash download tool configured for ESP32-S3 UART firmware download](https://wiki.dragino.com/assets/images/image-20250505122103-4-8a1bff2fc2b6e33e2a6c7d55b821ab72.png)

_The ESP32 side uses the flash download tool with Chip Type ESP32-S3, Develop/UART mode, 40 MHz DIO and the combined P2P application binary._

The default-file option must remain selected when loading a pre-combined image. For a self-built project, the procedure selects four build artefacts and uses CombineBin to create the image at the expected offsets.

![Dragino Sensor Manager Utility uploading LA66 firmware over the LA66 UART port](https://wiki.dragino.com/assets/images/image-20250505121328-2-f54ea3143db3c3b20d23d2ad3fb980d9.png)

_The LA66 is programmed separately with Dragino's utility on USB1; the ESP32 is programmed on USB2._

Because the two processors have separate firmware images, an application release must record both versions. Dragino recommends matching the ESP32 and LA66 versions — for example both v1.1.0 — so that the automatic activation and panel protocol agree.

![TTN console showing three-phase Class C downlinks for device EUI, device name and sensor data](https://wiki.dragino.com/assets/images/image-20250208175819-1-18ffffab04882bf254414f0d9dabe13b.png)

_The LoRaWAN Class C example delivers panel identity and sensor data through separate downlinks; the displayed panel is matched from the DevEUI suffix, name and panel type._

The page gives example frames but does not define a general byte-parser specification. Preserve the exact instruction order and verify the result on the target firmware before extending the format.

### Download and software workflow

The Hello World path is the only complete, text-described build sequence. It uses **VS Code with the ESP-IDF extension**, **ESP-IDF 5.2.x**, **SquareLine Studio 1.4.2 (recommended) or 1.5.0**, and LVGL **8.3.11**. The manual explicitly warns that ESP-IDF 5.3.x or 5.4.x “may not be compatible” and that UI files exported from SquareLine versions later than 1.5.0 “may have some formatting changes and cannot be directly incorporated into the sample project.” Build with a pinned toolchain in a clean environment before changing either version.

SquareLine Studio can be activated with a free **PERSONAL** licence using an email account and no payment card, but that licence is limited to **10 screens, 150 widgets, 5 global colours, 2 themes and 1 component**. A commercial dashboard that exceeds these limits may require a different SquareLine plan; that is a software-licence cost separate from the LTS5 hardware.

The basic integration sequence is:

1. Create a SquareLine project with target _Eclipse with SDL_, LVGL 8.3.11 and resolution 800 × 480.
2. Export **UI Files**. The generated project contains screen, style, font, image and helper files.
3. Create `ui` under `basic_prj/app_components/ui/` and copy the exported files there.
4. Add the new sources and include path to `app_components/ui/CMakeLists.txt` as the screenshots indicate.
5. In `main.c`, add `#include "ui.h"` and call `ui_init();` after the display driver is ready.
6. Build, flash on **USB2**, and test both screen transitions before adding radio logic.

`basic_prj` is described as the unmodified base that contains the board drivers but no exported UI. The linked **HelloWorld** project is already integrated. Starting from the completed project is useful for checking tools, but a production fork should be created from source control rather than by editing a downloaded archive.

### Panel data, AT commands and the off-by-one details

The P2P demonstration defines two panel classes: **temperature/humidity** and a generic **switch** whose meaning changes with panel type. The ESP32 does not infer a model from the radio packet; it parses the same payload and selects a card by the panel-type byte.

The header is: prefix, 16-byte device name, 8-byte DevEUI, panel type and sensor body. The first byte is documented as an “encrypt” flag, but the page now says this byte is invalid and must simply be **0x01**. Build new frames with `01`; do not copy old examples that use another first byte.

| Field                | Length | Example                            | Rule                                                                                   |
| -------------------- | ------ | ---------------------------------- | -------------------------------------------------------------------------------------- |
| Encrypt/pad          | 1      | `01`                               | Fixed in current example; “no encryption” and now “invalid”                            |
| Device name          | 16     | `4b69746368656e2d467269676531FFFF` | `Kitchen-Frige1` plus `FFFF`; shorter names are accepted according to §5.2             |
| DevEUI               | 8      | `A84041000181D4A8`                 | Last three bytes are extracted for the card identity                                   |
| Panel type           | 1      | `01`                               | `01` temp/humidity; `02` door; `03` water leak; `04` occupied; `05` button; `06` alarm |
| Battery              | 2      | `A4CB`                             | Stored little-endian as `CBA4`; `& 0x3FFF` gives `0BA4` = 2980 mV                      |
| Internal temperature | 2      | `BB0A`                             | `0ABB` ÷ 100 = 27.47 °C                                                                |
| External temperature | 2      | `8E08`                             | `088E` ÷ 100 = 21.90 °C                                                                |
| Humidity             | 2      | `5C02`                             | `025C` ÷ 10 = 60.4 %RH                                                                 |
| Switch status        | 1      | `00`                               | Depends on type: open/free/off/normal versus close/occupied/on/alarm/leak              |

For a temperature/humidity update, a complete example is `AT+SEND=1,014b69746368656e2d467269676531FFFFA84041000181D4A8 01 A4CBBB0A8E085C02,0,3`. For a door update, `AT+SEND=1,014b69746368656e2d467269676531FFFFA84041000181D4A8 02 A4CB00,0,3`; the same short body with type `03` means normal/leaking, `04` free/occupied, `05` off/on and `06` off/alarm. Whether spaces survive the serial utility matters: send the compact example from the list and inspect the `AT+SEND` response and received bytes, not merely the on-screen card.

The page calls the message peer-to-peer and shows a separate LA66 on a PC sending to the LA66 inside the LTS5. That setup isolates the display path, but it does not say how multiple transmitters share the RF channel, how duplicate packets are suppressed, how a lost reading ages out, or how a panel is removed. Those are application-level questions for the integrator.

### LoRaWAN Class C example and downlink composition

Example Project 4 uses a LoRaWAN network server such as TTN. Two conditions are mandatory: the network server must enable **Class C**, and the LA66 inside the LTS5 must run Class C firmware. With v1.1.0, the page says auto-activation was added and the manual steps in §6.3.2–§6.3.4 are no longer required. For older firmware, check `AT+CFG`, set `AT+CLASS=C`, confirm with `AT+CLASS=?`, check join with `AT+NJS=?`, and join with `AT+JOIN` if needed. Keep both processors on the same release family.

A working activation uplink in the older procedure is `AT+SENDB=01,02,8,05820802581ea0a5`, which sends eight bytes on FPort 2. That string is a test value, not a fixed LTS5 sensor format.

The TTN downlink example uses three phases:

1. **Device EUI:** `F1A84041000181D4A8` — prefix `F1`, then the 8-byte EUI.
2. **Device name:** `F24B69746368656E2D467269676531FFFF` — prefix `F2`, then the 16-byte padded name.
3. **Sensor data:** `5501A4CBBB0A8E085C02` for temperature/humidity, or `5504A4CB01` for an occupied-state update.

The `F1`, `F2` and `F3` values are reserved for control phases. The manual then says `0x55` or “any other prefix except `0xF1`, `0xF2`, `0xF3`” is sensor data. That sentence is internally loose: a parser cannot safely treat every unknown byte as a valid sensor body without checking length and panel type. The conservative implementation accepts the documented `55` prefix, validates the expected body length for the type, rejects unknown prefixes and logs them, then verifies the exact firmware release. New panel types update an existing card when type, EUI suffix and name match; a different type creates another card.

Class C also changes power and network behaviour. A Class C device opens its receive window between uplinks instead of only after transmitting, so mains power is appropriate and a battery would need a separate duty-cycle assessment. The LTS5 has no published battery or power-consumption figure, reinforcing that this is a 5 V mains application. In a private LoRa deployment, the same display project can use P2P, but the network server's panel identity and reserved-prefix rules do not apply.

### Extending the UI with a new panel type

Section 7 is a long, screenshot-led walkthrough using a `water_leak` card as the example. It is advanced firmware modification, not ordinary SquareLine work. Its steps are:

1. Design the new card in SquareLine Studio at 800 × 480.
2. Export the UI and place it in `app_components/extra_lib/ui_water_leak/`.
3. Delete the generated `components` directory, `filelist.txt`, `ui_helpers.c` and `ui_helpers.h`.
4. Rename the screen source to `ui_water_leak_style.c` and the `screens` directory to `styles`.
5. Add the `ui_water_leak` include path to `extra_lib/CMakeLists.txt`.
6. Change `#include "../ui.h"` to `#include "../ui_water_leak.h"` in the new font and image C files.
7. Add the new sources to the local `CMakeLists.txt` and adapt `ui_water_leak.h`.
8. Replace four visibility lines in `ui_water_leak.c` with the documented `_ui_flag_modify` call.
9. In `ui_water_leak_events.c`, include the new header and, in `delete_object()`, call `find_upper_by_SensorPanel(&arr, ...)` and `deleteElement(&arr, index)`.
10. In `ui_water_leak_style.c`, include `../../sort.h` and `ui.h`, replace the generated screen-init function with `create_water_leak(uint8_t index)`, and copy/create the position and union code shown in the screenshots.
11. Add the type and state constants to `extra_lib/sort.h`, including `WATER_LEAK_TYPE` and the status definitions shown in Image 7.39.
12. Add `#include "ui_water_leak.h"` to `sort.c`.

The manual then stops: _“There are still some changes need to be done in sort.c, and omit here for the moment.”_ That sentence means the tutorial is not a complete patch. A developer must diff a working implementation or finish the parser, allocation, removal and type-dispatch code in `sort.c`. The page also contains figure-number slips (`7.36` called `7.37`, and `5.39` inside §7), so follow the described file and code operation rather than trusting the printed number. Back up or branch the project before starting.

### Frequently asked questions

**Is LTS5 ready to use out of the box?** Not as a general-purpose end product. It arrives with a demonstration firmware and project ecosystem, but §1.1 tells the buyer to confirm that they can develop their own application. Treat the purchase as a development kit in an enclosure and display assembly.

**Which ESP-IDF version should I install?** Use **5.2.x**. The page warns that 5.3.x and 5.4.x may not be compatible. Document the exact patch level with the firmware release.

**Which SquareLine version should I install?** **1.4.2** is recommended; **1.5.0** was also used. Files exported by versions later than 1.5.0 may not import directly. The free PERSONAL licence has limits, so check screen and widget count before designing a large dashboard.

**Why did the firmware flash fail?** Confirm that you selected **USB2 for ESP32** and **USB1 for LA66**, and that the USB data cable is not charge-only. For the ESP32, use the flash tool's ESP32-S3 mode with 40 MHz DIO, DoNotChgBin enabled and 1152000 baud for the supplied example. Check the port in macOS/Linux/Windows rather than assuming the lowest COM number.

**Why does the screen not show a new card?** First confirm that the LA66 receives the expected bytes and echoes a valid `AT+SEND` result. Check the fixed `01` first byte, the 16- and 8-byte fields, the panel type and the exact body length. In LoRaWAN, remember that control downlinks `F1`, `F2` and `F3` are reserved and should not be treated as sensor data.

**Why is a temperature or voltage value wrong by a factor of ten?** The manual's hex words are little-endian when decoded: `A4CB` becomes `CBA4`, masked to `0BA4`, giving 2980 mV; `BB0A` becomes `0ABB` = 2747, divided by 100 = 27.47 °C; `5C02` becomes `025C` = 604, divided by 10 = 60.4 %RH. Confirm whether a negative temperature is represented in two's complement in the version you use; the page prints only positive examples.

**Can I use the panel without a LoRaWAN server?** Yes for local or private-LoRa experiments; the ESP32 is a general application processor. The documented private-LoRa path is the P2P example with suitably programmed LA66 firmware. The page does not describe a built-in Wi-Fi dashboard, MQTT client or web configuration portal.

**Can I change the band after delivery?** The wiki does not describe a band-change procedure. RF matching, regulatory certification and the LA66 firmware build are tied to frequency; order the correct regional build instead of assuming a software setting is sufficient.

**Does IP52 make it safe outdoors?** No. IP52 addresses limited dust ingress and dripping water; it does not establish rain, jet-wash, UV, condensation or salt-fog suitability. An outdoor enclosure must be designed separately and tested for sun load and the −20…+70 °C range.

**How many screens can I make?** The hardware page gives no application limit. The free SquareLine licence is limited to 10 screens, 150 widgets, 5 global colours, 2 themes and 1 component; LVGL memory and rendering performance on the actual firmware are separate constraints that must be measured.

### Step-by-step commissioning of a development unit

#### Step 1 — Confirm the hardware revision and software baseline

Record the label, enclosure and PCB revision, identify the ESP32 module and LA66 band, photograph the USB1/USB2 labels, and ask the supplier for the matching schematic and mechanical drawing. Create a project folder containing the datasheet, current wiki capture, example repository commit and a table of firmware versions. Do not begin with a production build you cannot reproduce.

#### Step 2 — Install a pinned toolchain

Install VS Code and the ESP-IDF extension, then select ESP-IDF **5.2.x**. Install SquareLine Studio **1.4.2** (or test 1.5.0), sign in for the PERSONAL licence if its limits suit the project, and record the OS, extension and LVGL versions. Build the unmodified HelloWorld example before changing anything; a clean baseline separates environment faults from application faults.

#### Step 3 — Build and flash the two processors separately

Connect the ESP32 port (USB2), select the correct serial device and flash the ESP32 image with the prescribed ESP32-S3 settings. Then connect USB1, open Dragino's update utility, select the LA66 firmware and wait for completion. Reconnect both ports and read their version information. Keep a log of port names and image filenames; swapping ports is the most common misleading failure.

#### Step 4 — Prove the display path with a local screen change

Open SquareLine, create the two-screen test with a button, label and PNG image, and preview it on the desktop. Export UI files, copy them into `ui`, update `CMakeLists.txt`, call `ui_init()` in `main.c`, rebuild and flash. Verify the button coordinates, the label parenting, the fade transition and the image size on the physical panel, not only in the editor preview.

#### Step 5 — Prove the LA66 serial link before radio traffic

With the LA66 port open at its documented baud rate (the LA66 family uses 9600 for AT commands; confirm the LTS5 build), send a harmless query and verify a response. Check the firmware with the page's `AT+CFG`-style commands, confirm the band and check whether v1.1.0 automatic activation applies. Do not calibrate RF performance from a bench cable or a board lying on a metal desk.

#### Step 6 — Run the P2P panel-format loopback

Load matching P2P firmware on a separate LA66 sender and on the LTS5 radio. Send the exact Kitchen-Fridge1 command with compact hex, observe the LTS5 screen, then change only one field at a time: device name, EUI suffix, panel type, battery, temperatures and humidity. Confirm each expected decode and record any byte the parser rejects.

#### Step 7 — Test the chosen network model

For LoRaWAN, enable Class C on the network server, register the correct DevEUI/AppEUI/AppKey, verify join and confirm that downlinks arrive in the order expected by the firmware. For private LoRa, no network server is needed, but document channel, preamble, spreading factor, sync word and payload format. Do not mix P2P and LoRaWAN firmware without re-running the version check.

#### Step 8 — Test the installed enclosure, supply and panel service

Mount the unit on a representative wall, fit the intended antenna and cable routing, power it from the specified 5 V adapter, and exercise the touch surface with the intended users. Measure supply voltage and current if a lab supply is available, check screen readability at the brightest and darkest expected conditions, and confirm that RS485 wiring is correct. IP52 does not excuse an unprotected outdoor installation.

#### Step 9 — Harden, label and archive the release

Set a unique application name, control who can alter panel layouts, validate every incoming length and type, reject reserved control frames in the sensor path, bound the number of cards and define what happens when data ages out. Tag the repository, archive the two binary images, schematic, UI project, tool versions and commissioning log under an asset ID. Plan a rollback path for both processors.

### Worked examples

#### Worked example 1 — decoding a temperature/humidity panel

The frame body after the device header is `A4CB BB0A 8E08 5C02`. Treat the 16-bit values as little-endian: battery raw `0xCBA4 & 0x3FFF = 0x0BA4 = 2980`, so 2980 mV; internal temperature `0x0ABB = 2747`, so 27.47 °C; external temperature `0x088E = 2190`, so 21.90 °C; humidity `0x025C = 604`, so 60.4 %RH. This is a unit-conversion exercise on Dragino's example, not an accuracy claim for a real LHT65N (the LHT65N has its own calibration and payload definitions).

#### Worked example 2 — the 16-byte name and the 8-byte EUI

`Kitchen-Frige1` is 14 ASCII characters; the example appends `FFFF` to reach 16 bytes. The page says the LTS5 can handle shorter names, but the safest reproducible frame is exactly 16 bytes. The EUI `A84041000181D4A8` occupies 8 bytes; the page says the last three are extracted for display. A parser must preserve the full field even if only the suffix is shown on screen.

#### Worked example 3 — a switch panel is not a second sensor reading

For type `02` with `A4CB 00`, the only variable is the final status byte: `00` open, `01` close. Types `03` through `06` use the same shape with normal/leak, free/occupied, off/on and off/alarm meanings. The receiver should keep the card's previous status if a malformed or truncated frame arrives, rather than coercing it to `00`. Record the last valid timestamp so a stuck “normal” state is visible.

#### Worked example 4 — downlink three-phase ordering

If a TTN downlink queue sends `F1A84041000181D4A8`, then `F24B69746368656E2D467269676531FFFF`, then `5501A4CBBB0A8E085C02`, the receiver should create or update the card whose EUI suffix and name match. A new panel type for the same identity creates another card. During troubleshooting, log the raw downlink, prefix and decoded fields; do not assume that the server, gateway and LA66 all show the same byte order.

### Acceptance testing and performance baseline

Acceptance should combine functional, RF, power and mechanical checks. Functionally, prove every supported panel type updates the intended card, a wrong length or unknown prefix is rejected safely, a replayed frame does not corrupt another card, and a reboot restores a known state. For LoRaWAN, prove join, Class C downlink handling and recovery after a network-server or gateway restart. For P2P, prove the intended channel and range at the actual installation.

RF testing must use the delivered antenna, enclosure and mounting position. Walk a coarse grid around the site, record RSSI/SNR where the LA66 exposes it, and identify dead spots; do not claim a distance in metres from the −148 dBm headline. Check antenna clearance, cable bend radius and connector torque. Use a regional-compliant gateway and confirm that the frequency and power settings match the licence.

Power testing needs a 5 V supply capable of the adapter's 2 A rating and a measurement of idle, full-backlight and Wi-Fi-transmit current if the project will use Wi-Fi. The manual gives no such figure; measure and margin it. Verify that a brown-out or brief supply interruption restarts the display cleanly and does not produce an unsafe control state. If an RS485 bus is attached, inject traffic and check common-mode/grounding practice; the page does not state the transceiver's protection.

Mechanically, check wall fixing, cable strain, ventilation, condensation, touch response, screen brightness and readability at the installed angle. Record the enclosure temperature under the brightest expected solar load; the published −20…+70 °C ambient range is not a die-junction or surface-temperature rating. Archive the acceptance record and a photo of the final labels.

### Maintenance and inspection

Because LTS5 is a mains-powered display, maintenance is mostly preventative: inspect the 5 V adapter and cable for heat, damage or loose connectors; check that the enclosure remains sealed enough for its IP52 environment; remove dust from the screen with a soft cloth and a cleaner compatible with the bezel; and confirm that the wall fixings and cable glands are sound. Do not use a jet washer or solvent that the manual does not endorse.

For firmware, keep a tested image set for both ESP32 and LA66 and verify versions before and after service. Schedule a backup of UI assets and configuration; a display failure should not strand a facility's only copy of a layout. If the unit is part of an alarm path, define a watchdog or heartbeat on the receiving system and test the response to display reboot, power loss and network outage. A local alarm card is not a safety instrument unless the whole loop is designed and validated as one.

Spare parts should include a known-good 5 V adapter, USB-C data cable for service, the correct LA66-band spare and a documented antenna. Keep the factory flash images and a method to reach the recovery/bootloader state. Re-check the project licence and SquareLine licence inventory when staff or contractors change.

### Deployment scenarios

#### Scenario 1 — Facility status wall panel

A building operator wants a wall display showing door, leak, occupancy and temperature cards. An LTS5 can render the cards, but the integrator must choose the RF path: LoRaWAN Class C with a network server or private LoRa with a custom protocol. The official diagram shows a cloud and an alarm beacon; that beacon is not part of the LTS5 packing list. Use a mains supply, test the uplink/downlink path, and keep the security and data-retention policy for any cloud service in the project scope.

#### Scenario 2 — Local commissioning display

With the P2P firmware, one LA66 can send a fixed test string to the LTS5 while an installer checks the panel. This is useful for proving the display and RF link without a network server. It is not a multi-tenant production protocol: define packet identifiers, authentication, replay protection and a timeout before exposing it to untrusted transmitters.

#### Scenario 3 — LoRaWAN Class C operations dashboard

A LoRaWAN network server sends device EUI, name and sensor frames to the LTS5. This matches §6.3's examples and requires Class C on both the network server and LA66. The application must handle missing phases, out-of-order messages, duplicates and gateway downtime. Keep a local audit log and confirm that a new panel type does not erase an existing card accidentally.

#### Scenario 4 — RS485 or wider IoT gateway role

The LTS5 has an RS485 feature heading and Wi-Fi/BLE, but the wiki does not publish a Modbus master driver or a complete RS485 alarm application. If the project needs to poll Modbus sensors or publish MQTT, budget firmware development, enclosure I/O and protocol validation. For a turnkey Modbus-to-LoRaWAN path, compare a dedicated converter before choosing the HMI as the bridge.

### Troubleshooting

| Symptom                             | Likely cause                                                                                           | Check and corrective action                                                                                                  |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| Firmware will not download          | Wrong ESP32/LA66 USB port, charge-only cable, wrong tool mode or missing driver                        | Use USB2 for ESP32 and USB1 for LA66; use a data cable; select ESP32-S3, Develop, UART and 40 MHz DIO; confirm the COM port  |
| LA66 utility cannot find the device | Port not enumerated or another serial program holds it                                                 | Close other serial tools, reconnect USB1, select the new port and verify permissions                                         |
| SquareLine export does not compile  | SquareLine version newer than 1.5.0 or LVGL version mismatch                                           | Re-export from 1.4.2/1.5.0 with LVGL 8.3.11; compare generated filenames and includes with the example                       |
| Blank screen after flashing         | `ui_init()` not called, display driver not initialised, wrong firmware or panel cable                  | Verify `#include "ui.h"` and `ui_init()` placement, flash the known-good image and check the hardware revision               |
| Button does nothing                 | Wrong event, screen name, parent/child state or preview-only mistake                                   | Confirm `CLICKED → CHANGE SCREEN → Screen2`, 500 ms fade, and test with the exported UI on the target                        |
| Label disappears when moved         | Child lies outside the button's clipped bounds                                                         | Set the label's X/Y to 0 inside the button, or move it to the parent; parent-child clipping is deliberate in LVGL            |
| P2P frame not shown                 | First byte not `01`, field length wrong, spaces/line breaks changed, wrong firmware or wrong LA66 port | Send the exact compact `AT+SEND` string, verify the LA66 echo and radio LED, then decode byte by byte                        |
| Temperature or battery looks wrong  | Endianness or mask error in the receiver                                                               | Decode little-endian words and mask battery with `0x3FFF`; log the raw hex before conversion                                 |
| LoRaWAN downlink not received       | Class A instead of Class C, server Class C disabled, not joined or wrong reserved prefix               | Enable Class C on server and LA66, check join, and test with the documented `F1`/`F2`/`55` frames                            |
| New panel type crashes the UI       | Incomplete `sort.c` integration, array bounds or stale generated code                                  | Follow the §7 file/folder changes, finish the omitted `sort.c` work, validate index allocation and preserve a recovery image |
| RS485 device does not respond       | Interface listed but no documented Modbus stack/pinout in this page                                    | Confirm schematic, transceiver, A/B polarity, termination and firmware support; do not assume Modbus is pre-installed        |
| Display fades or reboots under load | 5 V adapter current limit, loose USB cable or Wi-Fi/backlight transients                               | Use the specified 5 V 2 A adapter, measure current, separate heavy loads and test at the temperature extremes                |

### Downloads and technical documents

| Resource                                                                                   | Use                                                                                              |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| [Dragino LTS5 wiki](https://wiki.dragino.com/docs/LoRa-Modules-and-Accessories/lts5)       | Official source, examples, screenshots, order information and support                            |
| [LTS5 datasheet](https://wiki.dragino.com/docs/LoRa-Modules-and-Accessories/lts5)          | Start at §11's linked datasheet from the same page for the current PDF                           |
| [LTS5 schematic](https://wiki.dragino.com/docs/LoRa-Modules-and-Accessories/lts5)          | The §11 reference points to the LTS5-V1 schematic; obtain the current revision from Dragino      |
| [LoRa-HMI-Touch-Screen source](https://github.com/dragino/LoRa-HMI-Touch-Screen)           | Example project, UI integration and firmware source; pin a commit for reproducibility            |
| [LA66 LoRaWAN module](https://wiki.dragino.com/docs/LoRaWAN-End-Node/LA66-LoRaWAN-Module/) | Radio module, AT command family, band variants and firmware background                           |
| [Dragino support](mailto:support@dragino.com)                                              | Support Monday–Friday, 09:00–18:00 GMT+8; include model, firmware, port and exact command output |

Dragino's LTS5 page also contains linked flash-download and LA66 update tools, SquareLine Studio guidance, and TTN Class C screenshots. Preserve those links with the downloaded release rather than relying on a search result. The LTS5 page has **no meaningful §8 FAQ body and no text body for §3 or §4**; this guide marks those omissions rather than filling them with invented procedures.

### References and validation

* **Processor and memory description conflict.** §1.1 says ESP32, §1.2 says ESP32-WROOM with 8 MB RAM/16 MB ROM, and §5.1.1 selects ESP32-S3. The exact module and flash/RAM capability must be confirmed on the delivered board.
* **Toolchain and UI-version boundary.** ESP-IDF 5.2.x is specified; 5.3.x/5.4.x may be incompatible. SquareLine 1.4.2 is recommended, 1.5.0 is used, and later exports may not fit the sample. The free PERSONAL licence limits screens and widgets.
* **P2P protocol is illustrative.** The first byte is now declared invalid and must be `01`; one sentence calls the payload “encrypted” before saying no encryption. The page does not define replay, authentication, ageing, multi-device collision handling or deletion behaviour.
* **LoRaWAN prefix rule is ambiguous.** `F1`, `F2` and `F3` are reserved, but the note also says every other prefix except those three is sensor data; `0x55` is demonstrated. Validate lengths and accept only documented forms until Dragino clarifies it.
* **Examples and FAQ are incomplete.** §3 and §4 contain no executable body, §7 explicitly omits further `sort.c` changes and prints inconsistent figure numbers, and §8 is blank.
* **Power and mechanical evidence is sparse.** LoRa radio currents are published, but total LTS5 current, display brightness, weight, dimensions, connector pinout, RS485 transceiver and supply polarity are not. IP52 and −20…+70 °C must be applied with the enclosure and installation in mind.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino LA66 LoRaWAN module](dragino-la66-lorawan-module-shield-usb-adapter.md) · [Dragino LHT65N and LHT65S](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino RS485 converters](dragino-rs485-lb-rs485-ln-lorawan-converter.md) · [Dragino WSC2 weather stations](dragino-wsc2-weather-station-transmitter.md) · [Dragino LoRaWAN IoT Kit v3](dragino-lorawan-iot-kit-v3.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
