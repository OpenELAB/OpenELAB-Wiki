---
description: >-
  Dragino PF52 guide: LoRaWAN 1.0.3 Class A AI people-counting sensor, 5 V DC
  external supply, 640x480 camera with 110 degree field of view, edge processing
  with no images transmitted, IP52, mounting he
keywords:
  - Dragino PF52
  - PF52 people counter
  - LoRaWAN people counting
  - PF52 payload decoder
  - PF52 FPort 2
  - PF52 AT commands
  - PF52 downlink commands
  - PF52 datasheet
  - PF52 manual
  - PF52 setup guide
  - PF52 troubleshooting
  - PF52 installation height
  - PF52 sensor model 0x38
  - AI people counter LoRaWAN
  - PF52 0x26 01
  - PF52 datalog
---

# Dragino PF52 LoRaWAN AI People Counter: FPort 2 Counts, Installation Height and Downlink Commands

{% hint style="info" %}
**The Dragino PF52 is a mains-powered (5 V DC) LoRaWAN 1.0.3 Class A people counter that runs an edge-AI camera on the device: it counts IN and OUT crossings locally and transmits only numbers — "no images or personal data are ever stored or transmitted over the network".** It is a fixed-installation device: $90–120 class hardware, a 2.2–2.5 m mounting height and a \~180 cm recognition lane decide whether it works at all. **The FPort 2 table says 15 bytes and the manual's own example is 11; the official TTN decoder is a renamed SAC01L script that reports the node type as SAC01L. Both are flagged in the validation notes.**
{% endhint %}

### What the Dragino PF52 is — and what it is not

The **Dragino PF52** is, in Dragino's own words, a "LoRaWAN AI People Counter" that "redefines remote monitoring by merging edge AI vision with LoRaWAN connectivity. Designed for continuous operation with external power, it delivers a robust, maintenance-free solution for accurate 24/7 people counting in fixed installations" (§1.1).

**The idea in one paragraph.** A small camera looks at a doorway from above. An algorithm on the device — "Its core innovation is on-device AI processing. The sensor analyzes video locally to count people, outputting only anonymous data" — decides, for each person crossing the view, whether they went **IN** or **OUT**, keeps running totals, and sends those numbers over LoRaWAN every 20 minutes. §1.1: "This ensures both high accuracy and inherent privacy protection, as no images or personal data are ever stored or transmitted over the network."

**What it is made of.** §1.3's camera block describes a **640 × 480** sensor with a **110°** angle, a "64kb" image and a **150 cm** cable; the body is **46.2 × 29 × 13.8 mm** and rated **IP52**. Power is **DC 5 V**; "Idel Mode: 6uA" and "Take Photo: 41.22 mA and 3171 ms" are the two current figures given, with "Power Consumption: 206.1mW". The radio is a LoRaWAN module: "Frequency Range, Band 1 (HF): 862 \~ 1020 Mhz", "Max +22 dBm", "RX sensitivity: down to −139 dBm" (§1.3).

**What it does out of the box.** §2.1: it is "configured as LoRaWAN OTAA Class A mode by default", and "By default, it sends an uplink every 20 minutes" — the device status on **FPort 5** first, then the real-time counts on **FPort 2** (§2.4.1, §2.4.2). It is mains-powered and "designed for external power supply, enabling maintenance-free, 24/7 operation in permanent installations" (§1.2).

![The Dragino PF52 AI people counter](https://wiki.dragino.com/assets/images/image-20241127145539-2-eafb12673fd57fa49e4d82f3a43a80ed.png)

_The PF52: a small camera head on a 150 cm cable, a LoRaWAN radio body, and a 5 V DC supply input — a fixed-installation counter, not a portable device._

**What it is not.**

* **Not battery-powered.** §1.3's "DC power supply 5v" is the only supply listed. The "Idel Mode: 6uA" and battery-shaped fields in the payload are about the board's rail, not about a cell you can swap — there is no battery in §6's packing list ("PF52 - People Counting Sensor x 1").
* **Not a video stream.** §1.1 is explicit that only counts leave the device: "no images or personal data are ever stored or transmitted over the network". The live view exists only over **Bluetooth** with the Android app (§2.3.2) — "Currently, only Android phones support the Bluetooth app function."
* **Not a bidirectional occupancy sensor with a wide lane.** §2.3: "The recognition width is approximately 180cm … it relies on counting the number of people's heads passing by … This width is calculated based on an average height of 170cm." A double doorway needs two sensors; a 3 m mall entrance needs three (§4.3).
* **Not a device you mount and forget the height of.** §2.3: "The PF52 has a mounting height limit of 220-250cm. Mounting it too high or too low will affect pedestrian detection and counting."
* **Not a LoRaWAN 1.0.3 device you can add from the TTN Device Repository.** §2.2.2 is titled "Adding manually"; the model has no repository entry, and the decoder is a script you paste (§2.2.4).
* **Not a temperature sensor, a beacon or a tracker** — the manual has a `AT+CITEMP`, `AT+ARTEMP` and `AT+WMOD` "alarm mode" whose functions are inherited from the DLWS-005 firmware family; on a people counter they are not documented in terms of what they would measure.

### Order codes, packing data and the 5 V supply

§5.1 "Main Device" gives one part number: **`PF52-XX`**, where `XX` is "The default frequency band".

| `XX`  | Region        | `XX`  | Region        |
| ----- | ------------- | ----- | ------------- |
| AS923 | LoRaWAN AS923 | KR920 | LoRaWAN KR920 |
| AU915 | LoRaWAN AU915 | US915 | LoRaWAN US915 |
| EU433 | LoRaWAN EU433 | IN865 | LoRaWAN IN865 |
| EU868 | LoRaWAN EU868 | CN470 | LoRaWAN CN470 |

**Packing list and shipping data (§6).**

* "PF52 - People Counting Sensor x 1"
* Package size / pcs: **155 × 145 × 60 mm**
* Weight / pcs: **280 g**

Note that §6 gives **package** size and **package** weight only; the device body measurements live in §1.3 (46.2 × 29 × 13.8 mm, 150 cm cable). There is no battery or power supply in the box.

**The 5 V supply is yours to design.** The manual says "DC power supply 5v" in §1.3 and nothing more — no current rating, no connector type, no adapter in the packing list. The figures you do get:

* "Power Consumption: 206.1mW" — 206 mW at 5 V is about **41 mA** average while the camera is active, which is consistent with the next line;
* "Idel Mode: 6uA" — the idle figure;
* "Take Photo: 41.22 mA and 3171 ms" — the camera draws about 41 mA for about 3.2 s per capture.

For a long-led installation, size the supply for the capture burst plus the LoRaWAN transmit burst (a +22 dBm module can add tens of milliamps for tens of milliseconds) and **not** for the 6 µA idle line: §1.3's numbers are for a device that is awake and photographing for 3.2 s every interval. A 5 V / 500 mA supply covers a single PF52 with wide margin and still leaves headroom for a long cable.

**Cable and connector.** The camera sits on a **150 cm** cable from the body (§1.3), which lets the board go inside a ceiling void while the lens stays flush with the ceiling. §7 warns of nothing here, but the installer has to provide the 5 V run to the head.

**Support.** §7: Monday to Friday, 09:00–18:00 GMT+8, "send a mail to support@dragino.com".

### Official specifications: camera, power and radio

Every figure below is transcribed from §1.3 and §1.4. Where the manual contradicts itself, both numbers are shown.

| Parameter                         | Official figure                   | Section    |
| --------------------------------- | --------------------------------- | ---------- |
| Power supply                      | **DC 5 V** (external, continuous) | §1.3       |
| Operating temperature             | **10 \~ 55 °C**                   | §1.3       |
| Operating temperature (again)     | **0 \~ 50 °C**                    | §1.4       |
| Storage temperature               | −20 \~ 60 °C                      | §1.4       |
| Camera angle                      | **110°**                          | §1.3       |
| Field of view (installation text) | "approximately 120°"              | §2.3       |
| Image resolution                  | 640 × 480                         | §1.3       |
| Image size                        | "64kb"                            | §1.3       |
| Power consumption                 | 206.1 mW                          | §1.3       |
| Idle current                      | 6 µA                              | §1.3       |
| Capture current / duration        | 41.22 mA for 3171 ms              | §1.3       |
| Cable length                      | 150 cm                            | §1.3       |
| Dimensions                        | 46.2 × 29 × 13.8 mm               | §1.3       |
| Ingress protection                | **IP52**                          | §1.3       |
| Radio band (HF)                   | 862 \~ 1020 MHz                   | §1.3       |
| Max TX power                      | +22 dBm                           | §1.3       |
| RX sensitivity                    | −139 dBm                          | §1.3       |
| Protocol                          | LoRaWAN 1.0.3, Class A, OTAA      | §2.1, §2.2 |
| Default uplink interval           | 20 minutes                        | §2.4.2     |
| Device status uplink              | FPort 5, then every 12 hours      | §2.4.1     |
| Mounting height                   | 220–250 cm                        | §2.3, §9   |
| Recognition width                 | \~180 cm                          | §2.3       |
| Count outputs                     | IN, OUT (4-byte counters each)    | §2.4.2     |

**IP52 in practice.** "Waterproof level: IP52" is protection against **dripping water** and limited dust ingress (§1.3) — an indoor ceiling device. A PF52 over a shop doorway is fine; a PF52 above an outdoor entrance in the rain is not what the rating covers.

**The two temperature ranges.** §1.3 says 10–55 °C and §1.4 says 0–50 °C. Both are printed on the same page, eleven lines apart. For a specification, quote the narrower one (see the validation notes) and check the ceiling temperature above a doorway, which is often warmer than the shop floor.

**The two field-of-view numbers.** §1.3's specification table says **110°**; §2.3's installation advice says "the camera's field of view is limited (approximately 120°)". Either way the recognised lane is the actionable number: **\~180 cm**, at 2.2–2.5 m height, for a 170 cm person.

**What the camera is doing every 20 minutes.** "Take Photo: 41.22 mA and 3171 ms" says a capture takes about 3.2 seconds. On a single 1000 mAh USB power bank that is irrelevant; on a solar/battery 5 V system it is the whole design. Read the two current lines as "3.2 s at 41 mA per capture, 6 µA otherwise, plus a LoRaWAN uplink per interval".

### Retailer listings versus the official documentation

The OpenELAB retailer comparison workbook records **one EU listing** for the PF52 (prices as of **18 December 2026**):

| Retailer | SKU          | Price excl. VAT | Price incl. VAT |
| -------- | ------------ | --------------- | --------------- |
| Antratek | `PF52-EU868` | **€99.95**      | **€118.94**     |

IoT-Shop and EXP-Tech do not list the PF52 in the workbook. The listing is single-source; stock and price were not re-checked independently.

**What the price covers.** One PF52 people-counting sensor with its 150 cm camera cable (§1.3, §6). Budget separately for:

* **a 5 V DC supply** — not in the box;
* **mounting** — a ceiling bracket, conduit or a bracket made for the door frame, plus the labour of a ladder;
* **a LoRaWAN gateway** with coverage of that doorway;
* **a network server** and a dashboard that understands two counters per device (IN and OUT) rather than one;
* **more than one sensor** if the opening is wider than \~180 cm. §4.3's mall-entrance recommendation is three sensors above three entrances.

**Compatibility checks before ordering.**

* **Height.** If the ceiling is at 3.5 m, the PF52 is not the right product unless it can be dropped to 2.2–2.5 m on a bracket (§2.3: "a mounting height limit of 220-250cm").
* **Lane width.** A 1.8 m single door is ideal; a 2.5 m opening needs two units or a different product.
* **Band.** `PF52-EU868` is an EU868 image. The other seven `XX` codes exist (§5.1) but are not listed in the workbook.
* **Lighting and view.** The counting is done by a camera, so a doorway that is completely dark, or an aisle with a moving object the model mistakes for people, needs a bench test with the BLE app (§2.3.2) before it is trusted.
* **Network server class.** Class A only — the device sends its status and then the counts; there is no continuous downlink path.

**Price sanity.** At about €100 excl. VAT the PF52 is a _sensor_ price, not an installation price. Compare against a wired people counter with its own controller and cabling: the PF52's selling point is that the output is a LoRaWAN uplink you can already receive, and that no images leave the building.

### Mounting: the 2.2–2.5 m height, the 180 cm lane and the counting line

This is the part of the PF52 that decides whether the numbers are right. §2.3 and §9 are the two relevant sections.

**Height.** "The PF52 has a mounting height limit of 220-250cm. Mounting it too high or too low will affect pedestrian detection and counting" (§2.3). §9 repeats: "Installation height limit 2.2m-2.5m."

**Lane width.** "The recognition width is approximately 180cm. Because the camera's field of view is limited (approximately 120°), it relies on counting the number of people's heads passing by. This width is calculated based on an average height of 170cm. For example, if your width is 200cm and your height is 170cm, your head will be lost in the camera's field of view when you pass from either side, and the camera will not be able to detect the person passing by."

![Mounting height and field-of-view geometry](https://wiki.dragino.com/assets/images/1761738828603-998-ed993f5117e931c489d3a80d11e6c057.png)

_§2.3's geometry sketch: the lens looks down on heads, so the usable lane shrinks with height and with the person's stature._

**Where to put it relative to the threshold.** §9 (Appendix I) is the aisle recommendation:

* "Installed in the middle of the aisle threshold, it can detect the entire aisle to avoid omissions."
* "Installation height limit 2.2m-2.5m."
* "When pedestrians pass by, the image can be viewed through the BLE app."

**The counting line.** §2.3.1: the device counts crossings of a line in the middle of its view and shows the direction on the LED. "The LED indicator lights are located in the upper left corner (front view). From left to right, they show the number of people entering (IN); from right to left, they show the number of people leaving (OUT)."

![IN and OUT direction illustration](https://wiki.dragino.com/assets/images/1761739275124-114-c81f1d616a63d1a679716aa13bd43197.png)

_§2.3.1's direction illustration: left-to-right across the view is IN, right-to-left is OUT, and the display reads left-to-right for IN, right-to-left for OUT._

**Orientation matters more than anything else you can configure.** There is no AT command in §3 to swap IN and OUT — the manual's advice for a reversed lane is to point the camera the other way, or to swap the two fields in the decoder (§2.4.2: "INT and OUT can be customized according to the situation, just swap the positions of INT and OUT in the decoder"). Decide the direction on the bench with the app before the bracket goes up.

**Wide entrances (§4.3).** "If you encounter a large shopping mall entrance where the following method is installed, it is recommended to use a spaced approach, placing a sensor above each of the three entrances to calculate the number of people."

![Three sensors above three mall entrances](https://wiki.dragino.com/assets/images/1765277772183-643-303967dcea5bca724d5bc13d635af0bd.png)

_§4.3's mall-entrance layout: one PF52 per entrance channel, spaced so the fields of view do not overlap._

**Installation checks before you leave the ladder.**

1. Height 2.2–2.5 m above the floor, lens vertical.
2. The counting line is square to the walking direction, in the middle of the threshold.
3. Heads — not shoulders — are what the camera tracks, so nothing (a door closer, a hanging sign, a spotlight) may intrude into the top of the view.
4. The LED is visible from the floor, so a pass-through test is possible.
5. The cable is long enough: 150 cm from lens to body (§1.3), then whatever you need to the 5 V source.

### LEDs, the reset button and the AlCameraTool BLE app

**LED behaviour (§2.5).** "The PF52 has a triple color LED which for easy showing different stage."

| When                   | LED                                                                                                                                     |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Node is restarted      | "BLUE are sequentially lit"                                                                                                             |
| Each OTAA join request | "the GREEN LED will blink once"                                                                                                         |
| Join successful        | "the GREEN LED will be solid on for 5 seconds"                                                                                          |
| Each uplink after join | "the BLUE LED or GREEN LED will blink once. BLUE LED when external sensor is connected GREEN LED when external sensor is not connected" |

That last line is inherited wording from another sensor family: the PF52 has no "external sensor" input — the only external sensor is its camera. Read it as the uplink indicator blinking once per transmission and do not debug a phantom input.

**The button (§2.6).** "Press the button PF52 will reset and join network again." One press = reboot and re-join. There is no documented LED-only test mode and no factory-reset combination on the button.

**The Bluetooth app (§2.3.2).** "To effectively manage and monitor the PF52, users should first download the dedicated mobile application. This app enables remote control and real-time data synchronization with the device."

* "Before starting, ensure your smartphone's Bluetooth is enabled and within effective range—typically within 10 meters without major obstructions to avoid signal interference."
* "Open the application and follow the in-app instructions to pair your smartphone with the PF52 device via Bluetooth."
* "Once paired successfully, the application will automatically detect the PF52 and begin synchronizing the device status."
* "Currently, only Android phones support the Bluetooth app function."
* "Bluetooth tool for pedestrian flow recognition: **AlCameraTool**"
* "After opening the application, click 'SCAN BLUETOOTH DEVICES', then click 'NBee\_SPPB1EAB1' to enter the screen."

![The AlCameraTool device scan screen](https://wiki.dragino.com/assets/images/1762481105107-681-b3b5b888e7e9786591858ca6b0108143.jpg)

_§2.3.2: AlCameraTool on Android, "SCAN BLUETOOTH DEVICES", then the device named NBee\_SPPB1EAB1._

**What the app gives you that the uplink does not.** §2.3.2: "From the example, we can see that when a mobile phone is connected to PF52, it can observe the direction of a person and record data in real time." §9: "When pedestrians pass by, the image can be viewed through the BLE app." That live view is the practical way to answer two questions that the numeric payload cannot: _is the lane centred?_ and _is the direction right?_

![Live view in the AlCameraTool app](https://wiki.dragino.com/assets/images/1753432832193-208-f3c1b6f0963925650ef51d6117fd4d1e.png)

_§9's appendix: a pedestrian crossing the counting line, seen in the Bluetooth app — the only way to see the image; nothing is sent over LoRaWAN._

### Registering the PF52 in The Things Stack (v3)

§2.2 "Example to join LoRaWAN network" walks through **The Things Network**. The PF52 has to be entered **by hand**.

1. **Create an application** — "Application ID: Provide a unique name to identify your application within The Things Stack, e.g., dragino-docs" (§2.2.1).
2. **Register the end device** — "Click End devices. Click + Register end device" (§2.2.2).
3. **Choose manual entry** — the section is titled "Adding manually".
4. **LoRaWAN version** — "LoRaWAN Specification 1.0.3".
5. **Regional parameters** — "You can't change it and it will select automatically" (the sibling Dragino LB manuals show the value as RP001 1.0.3 revision A).
6. **Class** — "Select **None (class A only)**."
7. **JoinEUI** — "Enter the AppEUI of the device (see the registration information sticker) and Click the Confirm button."
8. **DevEUI and AppKey** — from the same sticker; "Click View registered end device option. Click Register end device button."

![The PF52 device registration in The Things Stack](https://wiki.dragino.com/assets/images/lht65n-vib-4-b42312ef123df3310d52fe5c8bcc6b9b.png)

_§2.2.2: manual registration, LoRaWAN 1.0.3 and "None (class A only)" — there is no repository entry to pick._

**Power on.** §2.2.3 "Power on the PF52": connect the 5 V supply. In the live data panel "Once successfully connected, the device will begin uplinking sensor data to The Things Stack, which can be viewed on the Live data panel" (§2.2.3).

**Payload formatter.** §2.2.4 "Uplink Decoder in The Things Stack": "Formatter code: Copy the uplink payload formatter code from our PF52 payload formatter and paste it here. Finally, click on the Save changes button."

![Pasting the PF52 decoder into the payload formatter](https://wiki.dragino.com/assets/images/screenshot-2024-12-03-17-34-15-d2000cebded927621943758e8a2a1ba2.png)

_§2.2.4: the PF52 decoder is pasted as a Custom JavaScript formatter, not selected from the repository._

**Read the decoder warning first.** The official TTN script is, in substance, the **SAC01L** decoder with a new name: its FPort 5 branch returns `sensor_mode: "SAC01L"` and a `Node_type` of SAC01L, and it decodes FPort 3/4/6 datalog records that this manual never describes. The ChirpStack build of the same script names the sensor PF52. Nothing about the _numbers_ is wrong, but a dashboard keyed on the sensor name will be keyed on the wrong string — see the validation notes and the decoder section below.

### FPort 5: device status, and the 12-hour heartbeat

§2.4.1: "Uplink the device configures with FPORT=5. Once PF52 Joined the network, it will uplink this message to the server. After first uplink, PF52 will uplink Device Status every 12 hours."

| Size (bytes) | 1            | 2                | 1              | 1        | 2   |
| ------------ | ------------ | ---------------- | -------------- | -------- | --- |
| Value        | Sensor Model | Firmware Version | Frequency Band | Sub-band | BAT |

**The manual's example: `38 0A 00 01 FF 0C D2`.**

| Bytes | Hex     | Decodes as                            |
| ----- | ------- | ------------------------------------- |
| 0     | `38`    | Sensor Model 0x38 = PF52              |
| 1–2   | `0A 00` | Firmware v1.0.0 (see below)           |
| 3     | `01`    | Frequency band EU868                  |
| 4     | `FF`    | Sub-band byte — 0xFF, i.e. "not used" |
| 5–6   | `0C D2` | Battery 0x0CD2 = 3282 mV              |

**Sensor model** — "For PF52, this value is 0x38".

**Firmware version** — the manual prints "0x0A00, Means: v1.0.0 version". The decoder's formula (`(bytes[1] & 0x0f)/10 + '.' + …`) turns the byte pair into 1.0.0, so the two agree on 1.0.0 even though the printed hex looks odd next to PB05-L's `0x0100`.

**Frequency band** — the same ten-code table the LB family uses: 0x01 EU868, 0x02 US915, 0x03 IN865, 0x04 AU915, 0x05 KZ865, 0x06 RU864, 0x07 AS923, 0x08 AS923-1, 0x09 AS923-2, 0x0a AS923-3. Note that the eight order codes in §5.1 include CN470, EU433 and KR920, which are **not** in this ten-row table; their codes come from the wider LB table (CN470 = 0x0B, EU433 = 0x0C, KR920 = 0x0D, MA869 = 0x0E) — flagged in the validation notes.

**Sub-band** — "value 0x00 \~ 0x08 (only for CN470, AU915, US915. Others are 0x00)". The example is EU868 and shows **0xFF**, which is neither 0x00 nor an error: the decoder treats 0xFF as NULL. Do not alarm on it.

**Battery** — "shows the battery voltage for PF52. Ex1: 0x0CD2 = 3282mV". On a 5 V mains device this is the board's supply rail measurement as the firmware reports it — the manual calls the field BAT and the decoder calls it a battery. It is not a coin cell you can replace; read it as a health indicator of the 5 V rail.

**Ask for it now.** "Use can also get the Device Status uplink through the downlink command: Downlink: **0x2601**."

![FPort 5 device status parsed by the decoder](https://wiki.dragino.com/assets/images/image-20241127165422-5-93a640e7e2ad2f27cc1778e50ee6270f.png)

_§2.4.1's TTN parse of the FPort 5 frame: model, firmware, band, sub-band and the battery/rail millivolt field._

### FPort 2: the real-time count frame — and the 11-byte versus 15-byte conflict

§2.4.2: "PF52 will send this uplink after Device Status uplink once join LoRaWAN network successfully. And it will periodically send this uplink. Default interval is 20 minutes and can be changed."

**The table as printed.**

| Size (bytes) | 2   | 1   | 4              | 4   | 4   |
| ------------ | --- | --- | -------------- | --- | --- |
| Value        | BAT | MOD | sysTimeCurrent | OUT | INT |

That is **15 bytes**: 2 + 1 + 4 + 4 + 4.

**The example as printed.**

`0C D2 01 00 00 00 04 00 00 00 02`

Count them: **11 bytes**. 2 + 1 + 4 + 4 = 11.

**So which is it?** The official decoder answers the question, and its answer is _not_ "15" either. The script:

* reads `batV` from bytes 0–1 (`0x0CD2` → 3.282 V);
* reads `mod` from byte 2 (`0x01`);
* maps bytes 3–6 to **`out`** and bytes 7–10 to **`int`**;
* leaves `sysTimeCurrent` **commented out** — it does not decode a timestamp at all.

In other words on the wire, the manual's own example and the official decoder agree on an **11-byte frame: BAT(2) · MOD(1) · word(4) · word(4)**, where the first 4-byte word is what the table calls `sysTimeCurrent` and what the decoder calls `OUT`, and the second is `INT`. The manual's sentence "INT and OUT can be customized according to the situation, just swap the positions of INT and OUT in the decoder" confirms that the two 4-byte words are the counters, and that which is which is a decoder convention.

**How to read the example.**

| Bytes | Hex           | Manual's field                           | Value                                                            |
| ----- | ------------- | ---------------------------------------- | ---------------------------------------------------------------- |
| 0–1   | `0C D2`       | BAT                                      | 0x0CD2 = 3282 → 3.282 V ("0x0CD2/100=3.282")                     |
| 2     | `01`          | MOD                                      | 1                                                                |
| 3–6   | `00 00 00 04` | sysTimeCurrent (table) / `out` (decoder) | 4                                                                |
| 7–10  | `00 00 00 02` | OUT (table) / `int` (decoder)            | 2                                                                |
| —     | —             | INT (table)                              | the table's 15-byte layout has no bytes left in an 11-byte frame |

**What that means for your dashboard.** Before you trust the labels:

1. take the decoder the manual links;
2. walk one person through the lane in each direction;
3. see which field increments.

Then name the fields IN and OUT in the dashboard to match the direction you care about. The manual's own advice is exactly that: "INT and OUT can be customized according to the situation, just swap the positions of INT and OUT in the decoder."

**MOD.** The manual prints "MOD: 0x01=1" and says nothing else. The decoder's own `SMODE:sensor` suggests the field selects a sensor mode, inherited from the shared firmware; on the PF52 it reads 1 in the example and is not described further.

### Worked decoding examples: reading counts and timestamps

**Example A — the manual's frame.** `0C D2 01 00 00 00 04 00 00 00 02` (11 bytes, FPort 2).

```
batV = 0x0CD2 / 100 = 3.282 V
mod  = 0x01         = 1
out  = 0x00000004   = 4      (decoder)   -> "OUT" per the decoder
int  = 0x00000002   = 2      (decoder)   -> "INT" per the decoder
```

Interpretation: on a 5 V rail reported as 3.282 V, the device has counted four crossings one way and two the other since the counters were last cleared.

**Example B — a larger count.** `0C D8 01 00 00 01 2C 00 00 00 4B`

```
batV = 0x0CD8 = 3288  -> 3.288 V   (the manual's "Ex2: 0xCD8/100=3.288")
mod  = 0x01           -> 1
out  = 0x0000012C     -> 300
int  = 0x0000004B     -> 75
```

Both counters are unsigned 32-bit big-endian integers: a count of 1000 is `00 00 03 E8`, and the field wraps at 4 294 967 295.

**Example C — is `sysTimeCurrent` ever populated?** The manual's table gives it 4 bytes and explains it as a Unix timestamp: "PF52 use Unix TimeStamp format based on: \[epoch converter] … Ex: 66B5C1B0 = 2024-08-09 07:13:52 … So, we can use AT+TIMESTAMP=1723187632 or downlink 66B5C1B0 to set the current time 2024 – August -- 9 Friday 07:13:52."

If the device really sent `BAT(2) + MOD(1) + sysTimeCurrent(4) + OUT(4) + INT(4)` (15 bytes) then a frame built from the manual's own examples would look like:

```
0C D2 | 01 | 66 B5 C1 B0 | 00 00 00 04 | 00 00 00 02
```

and `66 B5 C1 B0` = 1 723 187 632 = 2024-08-09 07:13:52 UTC. The official decoder — which is the authority on what the firmware actually sends — does **not** decode that word as a timestamp; it reports it as `out`. So treat the 15-byte layout as unverified: log the raw payload hex for a day, check the length of each frame, and only then decide whether a timestamp is present.

**Example D — swapping fields deliberately.** "INT and OUT can be customized according to the situation, just swap the positions of INT and OUT in the decoder." In the official script that means exchanging the two reads:

```js
// stock decoder
out = (bytes[3] << 24) | (bytes[4] << 16) | (bytes[5] << 8) | bytes[6];
int = (bytes[7] << 24) | (bytes[8] << 16) | (bytes[9] << 8) | bytes[10];
// swapped
out = (bytes[7] << 24) | (bytes[8] << 16) | (bytes[9] << 8) | bytes[10];
int = (bytes[3] << 24) | (bytes[4] << 16) | (bytes[5] << 8) | bytes[6];
```

Do this only after the walk-through test above; do not guess.

### The decoder: a SAC01L copy, and how to patch it

The manual's decoder link (§2.2.4) points into `github.com/dragino/dragino-end-node-decoder/tree/main/PF52`. Reading the script as published:

**What is right.**

* FPort 2: `batV` (bytes 0–1, divided by 100), `mod` (byte 2), `out` (bytes 3–6), `int` (bytes 7–10).
* FPort 5: `0x38` → the PF52 device, firmware via the nibble formula, band, sub-band, battery.

**What is inherited from another product.**

* `Node_type: "SAC01L"` and the FPort 5 `sensor_mode: "SAC01L"` in the **TTN** build. The ChirpStack build of the same file returns `PF52`.
* Branches for **FPort 3, 4 and 6** — datalog-style records that the PF52 manual never mentions.
* A reference to `SMODE:sensor` that is never defined in the script, so a strict JS runtime evaluates it to `undefined`.

**A minimal patch.** Two edits make the TTN build honest:

```js
// FPort 5 branch
if (bytes[1] === 0x38) { sensor_mode = "PF52"; }
...
return { Node_type: "PF52", ... };
```

and, if you do not want `undefined` fields in your JSON, delete the `SMODE` line. Leave the arithmetic alone: `(bytes[1] & 0x0f) / 10 + '.' + (...)`) is what turns `0A 00` into 1.0.0.

**What to check in the decoded JSON after a first uplink.**

| Field                     | Expected                                | Source                           |
| ------------------------- | --------------------------------------- | -------------------------------- |
| `Node_type` / sensor name | `PF52` (not SAC01L)                     | patched, or the ChirpStack build |
| `batV`                    | ≈ 3.28–3.30 V on the manual's examples  | §2.4.1, §2.4.2                   |
| `mod`                     | 1                                       | §2.4.2                           |
| `out`, `int`              | two integers that change as people pass | §2.4.2                           |
| FPort 5 firmware          | 1.0.0                                   | §2.4.1                           |
| FPort 5 band              | e.g. 0x01 for EU868                     | §2.4.1                           |

### Downlink and AT command reference

§3: "User can configure PF52 via AT Command or LoRaWAN Downlink." The general commands are "the same for all Dragino devices which support DLWS-005 LoRaWAN Stack"; §3.1 "Downlink Command Set" is the PF52-specific table. It is reproduced here with the manual's own example column condensed.

| Command (AT)                              | Function                                                           | Response shown                              | Downlink                                  |
| ----------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------- | ----------------------------------------- |
| `AT+TDC=?` / `AT+TDC=300000`              | Uplink interval                                                    | `1200000 OK` (default 1200000 ms)           | `01 00 01 2C` = 300 s                     |
| `ATZ`                                     | Reset node                                                         | —                                           | `04 FF`                                   |
| `AT+FDR`                                  | Factory reset                                                      | —                                           | `04 FE`                                   |
| `AT+CFM=?` / `AT+CFM=1`                   | Confirmed uplinks                                                  | `0 OK`, default 0                           | `05 00` close, `05 01` open               |
| `AT+CHE=?` / `AT+CHE=2`                   | Sub-band (CN470/US915/AU915)                                       | `0 OK`, default 0; takes effect after `ATZ` | `07 02`                                   |
| `AT+WMOD=?` / `AT+WMOD=1`                 | Alarm mode on/off                                                  | `0 OK`, default 0; takes effect after `ATZ` | `A5 01` open, `A5 00` close               |
| `AT+CITEMP=?` / `AT+CITEMP=2`             | Temperature-check interval (min)                                   | `1 OK`, default 1                           | `A7 00 02`                                |
| `AT+NJM=?` / `AT+NJM=0`                   | OTAA (1) / ABP (0)                                                 | `1 OK`, default 1; takes effect after `ATZ` | `20 00` ABP, `20 01` OTAA                 |
| `AT+RPL=?` / `AT+RPL=1`                   | Downlink echo flag                                                 | `0 OK`, default 0                           | `21 01`                                   |
| `AT+ADR=?` / `AT+ADR=0`                   | ADR                                                                | `1 OK` (row also says "Default 0")          | `22 00` off, `22 01` on                   |
| `AT+DR=1` / `AT+TXP=0`                    | Data rate / TX power (only when ADR=0)                             | —                                           | `22 <ADR> <DR> <TXP>`, e.g. `22 00 01 00` |
| —                                         | Upload node config / DS18B20 ID                                    | —                                           | `23 01` config, `23 02` DS18B20 ID        |
| `AT+DWELL=?` / `AT+DWELL=1`               | Dwell time (AS923/AU915)                                           | `1 OK`                                      | `25 01` close, `25 00` open               |
| `AT+RJTDC=?` / `AT+RJTDC=10`              | Rejoin interval (min)                                              | `20 OK`, default 20                         | `26 00 0A`                                |
| —                                         | Retrieve stored data                                               | —                                           | `31 <start 4B> <end 4B> <interval 1B>`    |
| `AT+DDETECT=?` / `AT+DDETECT=1,1440,2880` | Rejoin when no downlink for N minutes                              | `0,1440 OK`                                 | `32 01 05 A0` open, `32 00 05 A0` close   |
| —                                         | "Downlink Modification Alarm Mode (AT+WMOD, AT+CITEMP, AT+ARTEMP)" | —                                           | `AA 01 0002 000F 0032`                    |
| `AT+PWORD=?`                              | Password (max 9 digits)                                            | `123456 OK`                                 | no downlink command                       |

**Reading the table with care.** Four rows have problems the reader should know about:

1. **`AT+DR=1` / `AT+TXP=0`** — both rows print the same downlink `22 00 01 00` with the breakdown "00: ADR=0; 01: DR=1; 00: TXP=0". That is consistent for DR=1 and TXP=0 only; for another DR, rebuild the third byte.
2. **`AT+ADDR=?`** — the response column says `1 OK` while the same row's "Default" column says `0`. It is the same line that gives `AT+ADR=0 → 22 00`; check `AT+CFG` on the unit.
3. **`AT+DDETECT`** — the get form shows `0,1440 OK` (two values) while the set form takes three (`1,1440,2880`). The downlink examples only carry one 2-byte minutes value (`05 A0` = 1440). Treat the third parameter as undocumented.
4. **`0x31` datalog poll** — the table row is printed with a year-2022 example (`61DE7C70` … `61DE8A80`); see the datalog section for what the format implies and for the absence of a PF52 datalog section in §2.

**`AT+CFS` and `AT+CFG`.** The config dump in §4.1 shows `AT+CFS=0`; to persist a change that is not `ATZ`-safe, issue `AT+CFS=1` before relying on it.

### Datalog polling and the alarm-mode downlinks (0x31, 0xAA)

**Datalog polling — `0x31`.** The PF52 manual has **no datalog section** and does not describe a storage feature for this model. But the §3.1 downlink table carries a row — "Retrieve stored data for a specified period of time" — with the same layout as the PB05-L and LC04 families:

| Bytes   | Field                                                               |
| ------- | ------------------------------------------------------------------- |
| `31`    | command                                                             |
| 4 bytes | start time, Unix seconds (example `61DE7C70` = 2022-01-12 15:00:00) |
| 4 bytes | end time (example `61DE8A80` = 2022-01-12 16:00:00)                 |
| 1 byte  | interval between samples in seconds (example `0A` = 10 s)           |

You can send it and see what comes back; you cannot read a description of the reply in this manual. Log the raw frames the first time. The official decoder is no help either: its FPort 3/4/6 branches are SAC01L code. Treat PF52 datalog as **documented only in the downlink table** and verify on the bench (§3.1 is the only citation).

**Alarm mode — `0xAA`.** The last row of §3.1 is "Downlink Modification Alarm Mode (AT+WMOD, AT+CITEMP, AT+ARTEMP)" with the example `AA 01 0002 000F 0032` (the page prints one extra zero — `AA010002000F00032` — a 9-byte string that cannot be right for four fields; the correct grouping is 9 bytes: `AA` + three 2-byte values… see below).

The manual's own breakdown:

* `AA` — fixed command
* `01` — "0X01=1(AT+MOD)" — the alarm mode selector
* `0002` — "0X0002=2(AT+CITEMP)" — 2 minutes temperature-check interval
* `000F` — "0X000F=15(AT+ARTEMP)" — a threshold
* `0032` — "0X0032=50(AT+ARTEMP)" — the other threshold

So the payload is `AA` + 1 byte + 2 + 2 + 2 = **9 bytes**: `AA 01 00 02 00 0F 00 32`. What those thresholds mean on a people counter is not explained; `AT+ARTEMP=-40,125` in the §4.1 dump is a temperature window, from the same shared firmware. This is a function that exists in the firmware and is not described for this product — do not configure it in a production deployment without a bench test.

**Their relatives in the config dump.** §4.1's `AT+CFG` output ends with the same family: `AT+RJTDC=20`, `AT+DDETECT=0,1440`, `AT+WMOD=0`, `AT+CITEMP=1`, `AT+ARTEMP=-40,125`.

### Time: AT+TIMESTAMP and the 0x66 downlink

§2.4.2 explains the timestamp the way a Dragino LB-series manual does:

* "PF52 use Unix TimeStamp format based on: \[Epoch Converter]"
* "Ex: 66B5C1B0 = 2024-08-09 07:13:52"
* "So, we can use `AT+TIMESTAMP=1723187632` or downlink `66B5C1B0` to set the current time 2024 – August -- 9 Friday 07:13:52"

**The arithmetic.** `0x66B5C1B0` = 1 723 187 632 seconds since 1970-01-01 UTC = 2024-08-09 07:13:52 UTC — the manual's own equivalence. The downlink is simply the 4-byte Unix time, big-endian, no prefix.

**Where the time is used.** The table lists `sysTimeCurrent` in the FPort 2 frame (§2.4.2); the official decoder does not decode it (see the earlier section). The `AT+CFG` dump prints both forms: `AT+TIMESTAMP=1640851037 2021 12 30 7 57 17` — seconds and a human-readable rendering.

**Why bother setting it.** A counter is only useful if you can say _how many people came in at 14:00_. Two routes give you a clock: timestamp the uplink at the network server (always works, and is what most dashboards do), or set the device clock and hope the firmware emits `sysTimeCurrent`. Do the first; treat the second as a nice-to-have to verify.

### The AT console and the AT+CFG configuration dump

§4.1 "AT Command and Downlink" gives three one-line reminders:

* "Sending ATZ will reboot the node"
* "Sending AT+FDR will restore the node to factory settings"
* "Get the node's AT command setting by sending AT+CFG"

**The configuration as printed.** §4.1's `AT+CFG` example is a full DLWS-005 dump. The lines worth knowing (transcribed):

```
AT+VER=EU868 v1.0
AT+NJM=1
AT+DEUI=25 32 12 45 65 26 12 35
AT+APPEUI=25 32 12 45 65 26 32 16
AT+APPKEY=25 32 12 45 65 26 32 16 89 48 85 65 45 87 89 55
AT+ADR=1
AT+DR=5
AT+TXP=0
AT+CHS=0
AT+CLASS=A
AT+CFM=0
AT+RX2FQ=869525000
AT+RX2DR=0
AT+RPL=0
AT+NJS=1
AT+DCS=0
AT+PNM=1
AT+PWORD=123456
AT+EXT=1
AT+TDC=120000
AT+TIMESTAMP=1640851037 2021 12 30 7 57 17
AT+RJTDC=20
AT+DDETECT=0,1440
AT+WMOD=0
AT+CITEMP=1
AT+ARTEMP=-40,125
```

**Two things to notice.** First, the dump shows `AT+TDC=120000` — **120 s** — while §3.1 says "Default 1200000(ms)" (1200 s = 20 minutes) and §2.4.2 says "Default interval is 20 minutes". The dump is a sample from a unit that has been reconfigured, or a typo; trust `AT+TDC=?` on the unit itself. Second, `AT+CLASS=A` is consistent with §2.2.2's "None (class A only)".

**How to reach the console.** The PF52 manual does not print a console wiring diagram; §4.2 points at the generic "UART Access for LoRa ST v4 base model" page for the pin header under the cover. Expect 9600 8N1, the password prompt (`123456` by default, `AT+PWORD` to change — "max 9 digits"), then `ATZ`.

**A first session.**

```
AT+VER
AT+CFG
AT+TDC=?
AT+TDC=1200000
AT+CFS=1
ATZ
```

### Firmware upgrade: OTA and the we2\_demo\_tool UART route

§4.2 "How to upgrade the firmware?":

* "PF52 requires a program converter to upload images to PF52, which is used to upload image to PF52 for: Support new features; For bug fix; Change LoRaWAN bands."
* "Firmware and changelog can be downloaded from: Firmware download link" (a Dropbox folder linked from §4.2).
* "Methods to Update Firmware: (Recommended way) OTA firmware update via wireless"

**Over the air.** "Recommended way" — the standard Dragino _Firmware OTA Update for LoRaWAN End Node_ procedure, which needs a LoRaWAN server with a firmware-update (multicast) capability. The firmware files and the "img" image live in the same Dropbox folder as the changelog.

**Over UART with we2\_demo\_tool.** §4.2 is unusually specific about the wired route because this model uses a different programmer:

* "To upgrade the firmware, connect the TXD, RXD." (wiring photos, §4.2)
* "Connect the contacts and data cable as shown in the diagram below, then connect to the PC and open the **we2\_demo\_tool** host computer to burn the img file."
* "Select **ISP**. Select **BURN FLASH**. Select the img file to be burned. Click to burn."

![Connecting the PF52 programming contacts](https://wiki.dragino.com/assets/images/1765278051956-211-4ad0c78b3d238a4ba64945e89c0d1c43.png)

_§4.2: the contacts and data cable for the UART image download; the tool is Dragino's we2\_demo\_tool, downloaded from the same Dropbox folder._

**What "img" means for a consumer-grade deployment.** This is a wired recovery path, not a field procedure: it needs the enclosure open, a PC, and the vendor tool. For normal operation use OTA; keep the wired route for a unit that will not join after a band change.

**After a band change.** Re-check the FPort 5 band byte: a unit flashed for the wrong `XX` will join nothing and its status frame will never be seen — the band byte is the confirmation you get only _after_ a successful join. Have the band right before you send the box to site.

### Commissioning checklist and acceptance testing

Derived from §2.2–§2.4 and §9.

**Before mounting.**

1. Photograph the registration sticker (DevEUI, AppEUI, AppKey) — §2.2.2.
2. Create the application and register the PF52 **manually**: LoRaWAN 1.0.3, class "None (class A only)", RP001 1.0.3 rev A.
3. Paste the PF52 decoder (§2.2.4) — then patch the SAC01L naming (see the decoder section).
4. Confirm the 5 V supply and the connector; measure 5.0 V at the head under load.
5. Power on. The blue LEDs light in sequence; a green blink per join request; 5 s solid green on join (§2.5).

**On the bench, before the ladder.** 6. Install AlCameraTool on an Android phone (§2.3.2). 7. Scan and connect to `NBee_SPPB1EAB1`. 8. Walk through the view in each direction and watch the LED: left-to-right = IN, right-to-left = OUT (§2.3.1). 9. Confirm in TTN that FPort 5 then FPort 2 arrive (§2.4).

**At the doorway.**

10. Mount the lens at **2.2–2.5 m**, centred on the threshold (§2.3, §9).
11. Check the lane: one person at each edge of the \~180 cm width must be counted (§2.3).
12. Walk two people through in each direction and compare the counter delta with the uplink.

**Acceptance table.**

| Test             | How                                | Pass criterion                                                |
| ---------------- | ---------------------------------- | ------------------------------------------------------------- |
| Join             | 5 V applied; watch LED and console | Join-request / accept; green LED 5 s                          |
| FPort 5          | First uplink after join            | 7 bytes: `38`, firmware, band `01` (EU868), sub-band, battery |
| FPort 2          | Next periodic uplink               | 11 bytes, decodes as batV/mod/out/int                         |
| 0x26 01          | Downlink                           | FPort 5 reply arrives                                         |
| Direction        | Walk left→right; read LED/fields   | IN counter increments, OUT does not                           |
| Lane width       | Walk at ±80 cm from centre         | Still counted                                                 |
| Height           | At 2.2–2.5 m per §9                | Counts reliable; at 3 m expect misses                         |
| Battery field    | Read batV on FPort 2/FPort 5       | ≈ 3.28 V per the manual's examples                            |
| Interval         | `AT+TDC=?`; `AT+TDC=300000`        | Value changes; uplink arrives after the set interval          |
| Status heartbeat | Leave idle for 12 h                | FPort 5 repeats every 12 h (§2.4.1)                           |
| BLE live view    | AlCameraTool (§2.3.2)              | Live image and direction visible                              |

### Troubleshooting

The PF52 manual has no troubleshooting section; §4 is the FAQ (AT commands, firmware, mall installation). The table below is built from the behaviour the manual specifies and from the DLWS-005 family's shared modes, with each row's source named.

| Symptom                                       | Likely cause                                                                   | Fix                                                                                          |
| --------------------------------------------- | ------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| No join                                       | Device is LoRaWAN 1.0.3 Class A only and registered as something else (§2.2.2) | Set the version to 1.0.3, class "None (class A only)", and the band to the `XX` on the label |
| No join on US915/AU915                        | 72-channel hopping plan → sub-band needed                                      | `AT+CHE=2` then `ATZ` (or downlink `07 02`)                                                  |
| Joins, but no FPort 2 frames                  | Default interval is 20 minutes (§2.4.2)                                        | Wait; or shorten `AT+TDC` for the test                                                       |
| Counts occasionally miss a person             | Height outside 2.2–2.5 m, or lane wider than \~180 cm (§2.3)                   | Lower the mount or add a second sensor (see §4.3)                                            |
| Counts direction inverted                     | Sensor pointing against the traffic, or decoder fields named wrongly           | Repoint, or swap `out`/`int` in the decoder (§2.4.2)                                         |
| Both counters increase on one crossing        | Person hovering on the counting line                                           | Mount over the threshold centre (§9); ensure the line is crossed once                        |
| FPort 2 frame is 15 bytes / timestamp missing | The 15-byte table vs 11-byte example conflict (§2.4.2)                         | Log the raw length; the official decoder assumes 11 bytes with two 4-byte fields             |
| Decoder reports `SAC01L`                      | Official TTN decoder is a renamed SAC01L script                                | Patch the name; the numbers still decode                                                     |
| Decoder shows `undefined`                     | `SMODE:sensor` reference in the script                                         | Remove that line or use the ChirpStack build                                                 |
| Sub-band byte reads `FF`                      | Not an error — the decoder maps 0xFF to NULL (§2.4.1 example is EU868)         | Ignore for non-CN470/AU915/US915 bands                                                       |
| Battery field hovers around 0.0               | `batV` is a rail measurement on a 5 V unit; the decoder divides by 100         | Check the 5 V supply is present and stable; ignore as a "battery"                            |
| No 12-hour status                             | You are within the first interval                                              | Send `26 01` for an immediate FPort 5                                                        |
| LED blinks but no uplink appears              | Gateway coverage, or the wrong band                                            | Check RSSI/gateway logs at the network server                                                |
| No downlink works                             | Class A — the RX window is only open right after an uplink                     | Send the downlink immediately after an uplink, or use `26 01` timing                         |
| Bluetooth app cannot see the PF52             | Not Android, or more than \~10 m away (§2.3.2)                                 | Use an Android phone within \~10 m, unobstructed                                             |
| Wi-Fi/Bluetooth only shows one device name    | It is `NBee_SPPB1EAB1` in the scan list (§2.3.2)                               | Pick that entry                                                                              |
| Camera head works but counts zero at night    | No light on the scene — edge vision needs an image                             | Provide light, or accept that a dark doorway is not countable                                |
| Firmware update cannot be started over UART   | Requires we2\_demo\_tool + the ISP contacts (§4.2)                             | Use OTA; keep the wired route for recovery                                                   |

### Frequently asked questions

**Does the PF52 store or send pictures?** No. §1.1: "no images or personal data are ever stored or transmitted over the network." Only counts leave the device on LoRaWAN. The camera image can be seen **live over Bluetooth** with AlCameraTool (§2.3.2).

**How is it powered?** "DC power supply 5v" (§1.3), continuously. It is a mains-powered, 24/7 device (§1.1, §1.2). No battery in the box (§6).

**How many bytes is the FPort 2 payload?** The manual's table sums to 15; its example is 11; the official decoder reads 11 (BAT 2 + MOD 1 + two 4-byte words). Treat 11 as what the firmware sends until you see otherwise.

**Which field is IN and which is OUT?** The decoder calls bytes 3–6 `out` and bytes 7–10 `int`; the manual says "INT and OUT can be customized according to the situation, just swap the positions of INT and OUT in the decoder" (§2.4.2). Walk one person through each way to confirm.

**How do I set the time?** `AT+TIMESTAMP=1723187632` or the 4-byte downlink `66 B5 C1 B0` for 2024-08-09 07:13:52 UTC (§2.4.2).

**How often does it uplink?** Sensor value every 20 minutes by default; device status on join and then every 12 hours (§2.4.1, §2.4.2). Both changeable (`AT+TDC`, downlink `01`).

**How do I get the device status immediately?** Downlink `26 01` → FPort 5 (§2.4.1).

**What mounting height?** 220–250 cm (§2.3, §9). "Mounting it too high or too low will affect pedestrian detection and counting."

**How wide is the lane?** "approximately 180cm" for a 170 cm person at the recommended height (§2.3).

**Can one PF52 cover a wide mall entrance?** §4.3 recommends one sensor per entrance channel — three sensors for the three doors in its diagram.

**What does `MOD` mean in FPort 2?** The manual prints only "MOD: 0x01=1" and does not define it. Ignore it for counting.

**Is there a battery in the PF52?** No. The `BAT` fields are millivolt readings of the board rail and appear as 0x0CD2 = 3282 mV in the manual's examples.

**Does it work with TTN v3?** Yes — §2.2 is written against TTN v3. The device is registered manually (LoRaWAN 1.0.3, Class A only) and the decoder is pasted.

**Can I use it outdoors?** IP52 (§1.3) is for indoor dripping-water environments; the operating-temperature rows (§1.3, §1.4) disagree (10–55 °C vs 0–50 °C). Not a product for exposed outdoor entrances.

**Is there a datalog?** There is a `0x31` "retrieve stored data" downlink in §3.1 with no supporting section in §2. Treat it as untested for this model.

**Where do I get the firmware?** The Dropbox link in §4.2 (also the changelog); update OTA (recommended) or with we2\_demo\_tool over the UART contacts.

**Who do I contact?** support@dragino.com, Monday–Friday 09:00–18:00 GMT+8 (§7).

### Downloads and technical documents

| Resource                          | Link                                                                                                                                                                                                                                                                                     | Purpose                                                            |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| PF52 documentation page           | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/ai-image-recognition/pf52/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/ai-image-recognition/pf52/)                                                                                                                                   | The primary source for this guide — §1 to §9                       |
| PF52 decoder folder               | [https://github.com/dragino/dragino-end-node-decoder/tree/main/PF52](https://github.com/dragino/dragino-end-node-decoder/tree/main/PF52)                                                                                                                                                 | Official TTN and ChirpStack payload decoders (§2.2.4)              |
| PF52 firmware / changelog         | [https://www.dropbox.com/scl/fo/egz26rhm6ydvf6zi8a060/AGE744pgS97KL27pkt9aI3c?rlkey=jdj4udvt3tfe8qpia54a54aun\&st=7sp40c07\&dl=0](https://www.dropbox.com/scl/fo/egz26rhm6ydvf6zi8a060/AGE744pgS97KL27pkt9aI3c?rlkey=jdj4udvt3tfe8qpia54a54aun\&st=7sp40c07\&dl=0)                       | §4.2 "Firmware and changelog can be downloaded from"               |
| we2\_demo\_tool (Windows)         | [https://www.dropbox.com/scl/fo/egz26rhm6ydvf6zi8a060/AICuHVTauWcWnBu52cyhuws/we2\_demo\_tool.rar?rlkey=jdj4udvt3tfe8qpia54a54aun\&e=2\&dl=0](https://www.dropbox.com/scl/fo/egz26rhm6ydvf6zi8a060/AICuHVTauWcWnBu52cyhuws/we2_demo_tool.rar?rlkey=jdj4udvt3tfe8qpia54a54aun\&e=2\&dl=0) | §4.2 image-burn tool for the UART route                            |
| AT commands and downlink command  | [https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/](https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/)                                                                                                                                                             | The DLWS-005 common command set referenced in §3                   |
| Firmware OTA update for end nodes | [https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/](https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/)                                                                                                                                                                         | §4.2 "OTA firmware update via wireless"                            |
| IoT LoRaWAN server instructions   | [https://wiki.dragino.com/docs/LoRaWAN-Server/](https://wiki.dragino.com/docs/LoRaWAN-Server/)                                                                                                                                                                                           | §3 "LoRaWAN Downlink instruction for different platforms"          |
| Dragino troubleshooting index     | [https://wiki.dragino.com/docs/LoRaWAN-Trouble-Shootings/](https://wiki.dragino.com/docs/LoRaWAN-Trouble-Shootings/)                                                                                                                                                                     | Shared Dragino failure modes (this manual has no §troubleshooting) |

### References and validation

**Sources read on 26 December 2026:** the Dragino documentation page `https://wiki.dragino.com/docs/LoRaWAN-End-Node/ai-image-recognition/pf52/`, all sections (§1 to §9), and the official `PF52` decoder in `github.com/dragino/dragino-end-node-decoder` (TTN and ChirpStack builds). Retail price: the OpenELAB retailer comparison workbook, row 318, as of 18 December 2026.

**What was checked:** the FPort 2 and FPort 5 field tables as printed; the byte count of the manual's own FPort 2 example (11) against its table (15); the decoder's byte slices against that example; the FPort 5 example `38 0A 00 01 FF 0C D2` field by field; the `AT+CFG` dump lines quoted above; the downlink hex for each row of §3.1; the packing dimensions and weight; the price copied from the workbook row.

**Conflicts and gaps in the official manual, flagged for the reader:**

1. **FPort 2 length** — table is 2+1+4+4+4 = **15 bytes**; the example is **11 bytes**; the official decoder reads 11 and does not decode `sysTimeCurrent`.
2. **The decoder is a SAC01L script** — TTN build returns `Node_type: "SAC01L"` and `sensor_mode: "SAC01L"` for model byte `0x38`; the ChirpStack build says PF52. It also decodes FPort 3/4/6 datalog frames the manual never mentions, and references an undefined `SMODE:sensor`.
3. **Operating temperature** — §1.3 says **10–55 °C**, §1.4 says **0–50 °C**.
4. **Field of view** — §1.3 says **110°**, §2.3 says "approximately 120°".
5. **AT+TDC default** — §3.1 says "Default 1200000(ms)", §2.4.2 says "20 minutes" (1 200 000 ms — consistent), but §4.1's `AT+CFG` dump prints `AT+TDC=120000` (120 s).
6. **Firmware version example** — §2.4.1 says "0x0A00, Means: v1.0.0"; the decoder's nibble formula agrees on 1.0.0 but the printed hex is unusual (`0x0A00` vs the `0x0100` used by sibling models).
7. **Band code table** — §2.4.1 lists ten codes (EU868 … AS923-3) but §5.1's order codes include CN470, EU433 and KR920; the wider LB table's 0x0B–0x0E codes are not printed here.
8. **Sub-band in the example is 0xFF** although §2.4.1 says "Others are 0x00"; the decoder maps 0xFF to NULL.
9. **`AT+ADR=?` row** — response column `1 OK`, same row's "Default" column `0`.
10. **`AT+DR=1` and `AT+TXP=0` rows** print the identical downlink `22 00 01 00` for both commands.
11. **`AT+DDETECT`** — get form `0,1440 OK` (two values), set form `AT+DDETECT=1,1440,2880` (three), downlink carries one 2-byte minutes value.
12. **`0xAA` alarm-mode example is printed as `AA010002000F00032`** — one extra zero; the field breakdown needs nine bytes (`AA 01 00 02 00 0F 00 32`).
13. **LED text borrowed from another sensor** — "BLUE LED when external sensor is connected GREEN LED when external sensor is not connected" (§2.5); the PF52 has no external sensor input.
14. **`0x31` datalog poll** appears in the downlink table (§3.1) with a 2022 timestamp example, but §2 has no datalog section and the decoder's datalog branches are SAC01L code.
15. **Missing specification data** — no counting accuracy, no 5 V supply current/connector detail, no camera cable connector type, no UART pin-out on the page.
16. **Aisle appendix is a bare paragraph** — §9's "Installed in the middle of the aisle threshold…" repeats §2.3 without new numbers.
17. **§4.1's `AT+CFG` sample is from a different unit** (DevEUI `25 32 12 45 65 26 12 35`, a DEVEUI-shaped example shared across Dragino manuals).

**Disclaimer.** No hardware testing was performed; values were transcribed from the official documentation and should be confirmed against the current Dragino manual before procurement or deployment.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino AIS01-LB AI camera sensor](dragino-ais01-lb-ai-image-recognition-node.md) · [Dragino LDS02 door sensor](dragino-lds02-door-sensor.md) · [Dragino LSN50v2 sensor node](dragino-lsn50v2-sensor-node.md) · [Dragino LC04 control cable](dragino-lc04-control-cable.md) · [Dragino LT-22222-L I/O controller](dragino-lt-22222-l-io-controller.md) · [AIoT documentation overview](../aiot-wiki-home-page.md) · [OpenELAB Wiki home](../../)
