---
description: >-
  Dragino UV254-LB guide: LoRaWAN 1.0.3 Class A indoor UVC radiation sensor for
  UV lamp monitoring, 254 nm ±5 nm probe, 0–5 mW/cm² range, 8500 mAh Li-SOCl2
  battery, BLE v5.1 configuration and OTA, ACT b
keywords:
  - Dragino UV254-LB
  - UV254-LB UVC sensor
  - LoRaWAN UV sensor
  - UV254-LB payload decoder
  - UV254-LB FPort 2
  - UV254-LB AT commands
  - UV254-LB downlink
  - UV254-LB datasheet
  - UV254-LB manual
  - UV254-LB setup guide
  - UV254-LB troubleshooting
  - UVC lamp monitoring LoRaWAN
  - UV254-LB interrupt mode
  - AT+INTMOD
  - UV254-LB 0x26 01
  - UV254-LB battery life
---

# Dragino UV254-LB LoRaWAN UVC Radiation Sensor: FPort 2 Decoding, Interrupt Mode and AT Commands

{% hint style="info" %}
**The Dragino UV254-LB is a battery-powered LoRaWAN 1.0.3 Class A sensor for UVC lamp monitoring: a 254 nm probe that converts lamp intensity to a 0–5 V signal, reported as 0–5 mW/cm² on FPort 2.** A 9-byte uplink carries battery, probe model, a spare 0–20 mA channel, the UVC value and an interrupt flag; `26 01` returns model, firmware, band and battery on FPort 5. **The manual's own worked example prints 1.537 mW/cm² for a raw value of 0x0625 = 1573 — the correct reading is 1.573 mV-per-count = 1.573 mW/cm²; the official decoder and the arithmetic agree, the prose does not.**
{% endhint %}

### What the Dragino UV254-LB is — and what it is not

The **Dragino UV254-LB** is "a LoRaWAN UVC Radiation Sensor for Internet of Things solution … an indoor UVC sensor specially designed for detecting the intensity of ultraviolet lamps" (§1.1). It "will convert the UVC Intensity to LoRaWAN wireless data and send to IoT platform via LoRaWAN gateway".

**The application it was built for.** §1.1 is unusually direct about the problem: "UVC is harmful to human health, and UVC lamp will lose efficacy after long time use. With UV254-LB, administrator can know if the UVC lamp is operate efficacy and make sure it won't work in unexpected time." In other words the device is a **lamp-duty monitor** for germicidal installations — water and air disinfection chambers, HVAC ducts, food and surface treatment tunnels, laboratory cabinets — not a laboratory radiometer.

**What is inside.** §1.2 lists the headline features: "LoRaWAN 1.0.3 Class A", "Peak response spectrum 254nm", "Support Bluetooth v5.1 and LoRaWAN remote configure", "Support wireless OTA update firmware", "Uplink on periodically", "Downlink to change configure" and "8500mAh Battery for long term use". §1.3 gives the supply window as **2.5–3.6 V**, the operating temperature as **−40 \~ 85 °C** and the probe as "Measuring range 0～5 mw/cm²", "Response spectrum range 254nm±5nm", "Peak response spectrum 254nm".

**What it does out of the box.** §2.1: "The UV254-LB is configured as LoRaWAN OTAA Class A mode by default … The default uplink interval is 20 minutes." It ships in **deep sleep** (§1.5: "Sensor doesn't have any LoRaWAN activate. This mode is used for storage and shipping to save battery life") and has to be woken with a long press of the ACT button before it will join anything.

![The Dragino UV254-LB UVC radiation sensor](https://wiki.dragino.com/assets/images/image-20230606171857-4-652501e96afad52a120bee543665b896.png)

_The UV254-LB: a 254 nm probe head on a short cable, a potted battery body and a wall bracket — an indoor lamp-duty monitor rather than a lab instrument._

**What it is not.**

* **Not a general-purpose UV meter.** The response is specified at **254 nm ±5 nm** only. A sensor tuned to the 254 nm mercury line says nothing calibrated about UV-A (365 nm) curing lamps, UV-B or broad-spectrum sunlight. Treat any reading taken under a different lamp spectrum as indicative at best.
* **Not an outdoor or condensing installation.** §1.3 allows −40 \~ 85 °C, but §1.1 calls the product "an indoor UVC sensor". Nothing in the manual describes an IP rating, a window heater or a UV-stabilised cable, and the mechanical drawing (§1.8) shows an open bracket with no gasket.
* **Not a 0–10 V or 4–20 mA UVC probe.** §2.3.4: "The UVC detect probed is connected to the VDC\_IN pint. The probe has a 0\~5v output and map to 0～5mw/cm²." The 4–20 mA input on FPort 2 is a _separate_ two-byte field — the manual never explains what should be wired to it, and the official decoder does not name it beyond a current reading.
* **Not a device you can trigger instantly and forget.** Class A means the sensor only listens after its own uplink, and the interrupt input (`AT+INTMOD`) is an edge trigger on a GPIO, not a sampled threshold: a lamp that flickers does not raise an alarm on its own — you have to watch the periodic UVC value.
* **Not a network-server plug-and-play device with a Device Repository entry.** The manual's own flow is **manual** registration (DevEUI, AppEUI, AppKey typed in by hand, §2.2), and the decoder is a file from GitHub (§2.3.6).

### Order codes, packing data and what ships in the box

§8 gives one part number pattern: **`UV254-LB-XX`**, where `XX` is "The default frequency band".

| `XX`  | Region                                         | LoRaWAN plan  |
| ----- | ---------------------------------------------- | ------------- |
| AS923 | Asia (India, Japan, Thailand, … variants)      | LoRaWAN AS923 |
| AU915 | Australia, New Zealand, parts of South America | LoRaWAN AU915 |
| EU433 | Europe (433 MHz)                               | LoRaWAN EU433 |
| EU868 | Europe                                         | LoRaWAN EU868 |
| KR920 | South Korea                                    | LoRaWAN KR920 |
| US915 | North America                                  | LoRaWAN US915 |
| IN865 | India                                          | LoRaWAN IN865 |
| CN470 | China                                          | LoRaWAN CN470 |

§1.2's feature list also prints "Bands: CN470/EU433/KR920/US915/EU868/AS923/AU915/IN865" — the same eight, in a different order. `XX` is a **firmware image**, not a switch: changing band is a re-flash (§5), and §2.6 "Frequency Plans" links the standard Dragino frequency-plan pages for the regional sub-bands.

**What ships in the box (§9).**

* UV254-LB UVC Radiation Sensor × 1

That is the whole packing list. §9 also reserves lines for "Device Size: cm", "Device Weight: g", "Package Size / pcs : cm", "Weight / pcs : g" — **all four values are blank in the published manual**. Nothing in this guide fills them in; measure the unit if the figure matters for freight.

**What is not in the box.** No battery — the ER26500 + SPC1520 pack is inside the sealed body (§4). No magnet, no screws, no wall plugs, no USB cable, no programming lead. §5 and §6.2 point at a UART TTL interface for the "update firmware via UART port" path but the manual shows no accessory in the packing list for it.

**The name.** The documentation consistently calls the product **UV254-LB**. The payload decoder's Node type field returns `UV254-LB` but the TTN variant of the decoder labels the _sensor model byte_ `0x16` as `PS-LB` — a copy-paste from the PS-LB pressure/level decoder. See the validation notes.

### Official specifications: probe, radio and battery

Everything in this table is transcribed from §1.3 unless another section is named.

| Parameter               | Official figure                     | Notes                                                                        |
| ----------------------- | ----------------------------------- | ---------------------------------------------------------------------------- |
| Supply voltage          | 2.5 V \~ 3.6 V                      | §1.3 "Common DC Characteristics" — the Li/SOCl₂ pack, not an external supply |
| Operating temperature   | −40 \~ 85 °C                        | §1.3; §1.1 calls the product an _indoor_ sensor                              |
| Measurement range       | 0 \~ 5 mW/cm²                       | §1.3 "Measuring range 0～5mw/cm²"                                             |
| Spectral response       | 254 nm ± 5 nm                       | §1.3 "Response spectrum range 254nm±5nm"                                     |
| Peak response           | 254 nm                              | §1.3                                                                         |
| Probe output            | 0 \~ 5 V, 1 V per mW/cm²            | §2.3.4: "a 0\~5v output and map to 0～5mw/cm²"                                |
| Radio, HF               | 862 \~ 1020 MHz                     | §1.3 "Band 1 (HF)"                                                           |
| Radio, LF               | 410 \~ 528 MHz                      | §1.3 "Band 2 (LF)"                                                           |
| Transmit power          | Max +22 dBm                         | §1.3 "Max +22 dBm constant RF output vs."                                    |
| RX sensitivity          | down to −139 dBm                    | §1.3                                                                         |
| Battery                 | 8500 mAh Li/SOCl₂, non-rechargeable | §1.3 "Li/SOCI2 un-chargeable battery"                                        |
| Self-discharge          | < 1 % / year @ 25 °C                | §1.3                                                                         |
| Max continuous current  | 130 mA                              | §1.3                                                                         |
| Max boost current       | 2 A, 1 second                       | §1.3 — the super-capacitor peak                                              |
| Sleep current           | 5 µA @ 3.3 V                        | §1.3 "Sleep Mode"                                                            |
| TX current              | 125 mA @ 20 dBm, 82 mA @ 14 dBm     | §1.3                                                                         |
| Protocol                | LoRaWAN 1.0.3, Class A              | §1.2 "LoRaWAN 1.0.3 Class A"                                                 |
| Configuration           | BLE v5.1, UART, LoRaWAN downlink    | §1.2, §3.1                                                                   |
| Firmware update         | OTA (wireless) or UART TTL          | §1.2, §5                                                                     |
| Default uplink interval | 20 minutes                          | §2.1, §2.4                                                                   |
| Battery pack            | ER26500 + SPC1520                   | §4                                                                           |

**Reading the power budget.** At 20 minutes the node sends 72 uplinks a day. With a typical short LoRaWAN frame at 14 dBm the radio spends tens of milliseconds per uplink at 82 mA; that is far below the "Max continuously current: 130mA" line, which is a cell limit, not a usage figure. The 5 µA sleep figure is what dominates: at 3.3 V, 5 µA is about **16.5 µW**, or roughly **0.14 Wh a year** — small compared with an 8500 mAh / 3.6 V cell (about 30 Wh), which is why §1.1 can claim "designed for long term use up to 5 years". Read the Dragino battery-life calculator before committing to a 1-minute interval; §2.4 warns nothing about it, but the cell chemistry does.

**A caution on the "5 mW/cm²" range.** The probe saturates at 5 V out, and the converter maps that to 5 mW/cm². Mercury low-pressure lamps in a disinfection chamber can deliver far more than that at close range; if the decoded value sits at or near 5.000 the sensor is at the end of its scale, not "very efficient". §2.3.4 says only that the mapping is 1:1.

### Retailer listings versus the official documentation

The OpenELAB retailer comparison workbook records **one EU listing** for the UV254-LB (prices as of **18 December 2026**):

| Retailer | SKU              | Price excl. VAT | Price incl. VAT |
| -------- | ---------------- | --------------- | --------------- |
| EXP-Tech | `UV254-LB-EU868` | **€157.80**     | —               |

Antratek and IoT-Shop do not list this model in the workbook; the listing is single-source. I have not re-checked stock or current price independently.

**What the price covers.** One sensor, one battery pack already fitted, one probe on its 150 cm-class pigtail (the length is not stated in §1.3 for this model). Budget separately for:

* **a LoRaWAN gateway** with coverage of the plant room — the UV254-LB joins through whatever gateway the site has (the manual's own example is an LPS8v2, §2.2);
* **a network server account** (TTN Sandbox is free for evaluation; §2.2) and a place to decode and display the data (Datacake is worked through in §2.5);
* **mounting** the probe so that it sees the lamp without being exposed to mains wiring or to the lamp's heat;
* **a replacement battery pack** eventually, and the labour of opening a potted enclosure if the pack is not socketed on this model (§4 links the battery harness documentation but does not show the UV254-LB opened).

**Compatibility checks before ordering.**

* **Band.** `UV254-LB-EU868` is an EU868 image. If the site is in the US, AU, IN, KR, CN or on AS923, order that `XX` — do not try to re-band in software without the matching image (§5).
* **Supply for the interrupt input.** §2.3.5: "IN1 and IN2 are used as digital input pins … Note: The Internet Pin is a separate pin in the screw terminal." If the plan is to use the external interrupt (a lamp-fault relay, for example) that circuit has to be designed by the installer; the manual gives the pin, not a schematic.
* **Optical access.** The probe must "see" the lamp through a quartz window if the lamp is behind glass — ordinary soda-lime glass blocks 254 nm almost completely, which reads as a dead lamp.

**Price sanity.** €157.80 for a calibrated-signal 254 nm sensor with a LoRaWAN radio and a 5-year battery is in the same range as bare industrial UV-C transmitters, which need separate power and cabling. What you are _not_ buying is a radiometer with a calibration certificate: nothing in §1.3 or §5 mentions a calibration standard, a tolerance band or a recommended re-calibration interval.

### Sleep mode, the ACT button, LEDs and BLE

**Two states (§1.5).**

* **Deep Sleep Mode** — "Sensor doesn't have any LoRaWAN activate. This mode is used for storage and shipping to save battery life." The device ships this way.
* **Working Mode** — "Sensor will work as LoRaWAN Sensor to Join LoRaWAN network and send out sensor data to server. Between each sampling/tx/rx periodically, sensor will be in IDLE mode), in IDLE mode, sensor has the same power consumption as Deep Sleep mode."

**The ACT button (§1.6).** The button behaves differently by press duration and by count:

| Action                  | What happens                                                                                             | What the LED does                                                                                           |
| ----------------------- | -------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Press **1–3 s**         | "Send an uplink … Meanwhile, BLE module will be active and user can connect via BLE to configure device" | "blue led will blink once"                                                                                  |
| Press **more than 3 s** | "Active Device … device will enter OTA mode for 3 seconds. And then start to JOIN LoRaWAN network"       | "Green led will fast blink 5 times"; "Green led will solidly turn on for 5 seconds after joined in network" |
| Press **five times**    | "Deactivate Device … Means UV254-LB is in Deep Sleep Mode"                                               | "Red led will solid on for 5 seconds"                                                                       |

A short press on an already-joined sensor is the manual's **request-an-uplink** gesture, and it doubles as the BLE wake gesture. A long press is the **join** gesture — after which "BLE module will be active and user can connect via BLE to configure device, no matter if device join or not join LoRaWAN network".

![The ACT button, LED and probe connector layout](https://wiki.dragino.com/assets/images/1675071855856-879-df7048146f1bde6c8aa0e45cd4961a18.png)

_The button and LED legends from §1.6: one button does uplink, activate, and deactivate, and the LED colour says which._

**BLE (§1.7).** "UV254-LB support BLE remote configure. BLE can be used to configure the parameter of sensor or see the console output from sensor." It is switched on only when:

* you press the button to send an uplink;
* you press the button to activate the device;
* the device powers on or resets.

"if there is no activity connection on BLE in 60 seconds, sensor will shut down BLE module to enter low power mode." So the BLE configuration window is a minute from the button press — have the phone app open before pressing.

![Mechanical drawing and probe dimensions](https://wiki.dragino.com/assets/images/image-20250403165946-1-e6e56b78bcb05075557071467f960d2e.jpeg)

_§1.8's mechanical drawing: the probe head, the cabled body and the mounting bracket. This is also the only place the probe cable is drawn — no length is given in words._

**Use environments (§1.4).** §1.4 shows the sensor "Detect UV Lamps Status in difference environment" as a small montage of installation situations — water treatment, air duct and surface cabinets. They are illustrations rather than specifications.

![Where the UV254-LB is used: UV lamp status by environment](https://wiki.dragino.com/assets/images/image-20230606165517-3-72f27d57fb32003afb19e7ef9aede1f7.png)

_§1.4's use-environment panel: the sensor watches the lamp, not the water or the air._

### Registering the UV254-LB in The Things Stack (v3)

§2.2 is a worked walk-through against **TTN v3**, with an LPS8v2 gateway in the diagram. The steps, in the manual's order:

1. **Create an application** — §2.2 "Create the application."
2. **Add devices to the created application** — the _Add device_ menu.
3. **Enter end device specifics manually** — the manual registers the UV254-LB by hand, not through the Device Repository.
4. **Type the credentials** — "Add DevEUI and AppKey. Customize a platform ID for the device." The AppEUI/JoinEUI comes from the same sticker.
5. **Save** and open the device's Live data panel.
6. **Paste the decoder** — §2.3.6: "While using TTN network, you can add the payload format to decode the payload."
7. **Activate the sensor** — long-press ACT (>3 s) as in §1.6.

![The UV254-LB registration sticker with its DevEUI](https://wiki.dragino.com/assets/images/image-20230426085320-1-2d08515ad171ffeaa78fda6161717b08.png)

_§2.2's sticker: DevEUI, AppEUI and AppKey are printed once and are not recoverable from the device over the air._

**Choosing the fields in TTN.** The manual's screenshots show "Enter end device specifics manually", then DevEUI and AppKey fields (§2.2). For the version fields the sane pair for this product is **LoRaWAN 1.0.3** with **RP001 Regional Parameters 1.0.3 revision A** — §1.2 says "LoRaWAN 1.0.3 Class A"; the manual's screenshot for this model does not spell out the regional-parameters revision, and sibling Dragino manuals (PB05-L, PF52) state "RP001 … 1.0.3 revision A" explicitly.

**After the join.** "Once UV254-LB Joined the network, it will uplink this message \[device status] to the server" on **FPort 5** (§2.3.1), and then "by default uplink the sensor data every 20 minutes" on **FPort 2** (§2.4).

**The decoder.** §2.3.6 links `dragino-end-node-decoder/UV254-LB` on GitHub. Two files matter, and they are not identical:

* a **TTN** variant of the decode script, which returns `Node_type: "UV254-LB"` but names the sensor-model byte `0x16` as `PS-LB`;
* a ChirpStack variant whose `Node_type` is `UV254-LB` and whose model label for `0x16` is **`UV254-LB`** (or, in the TTN build, `PS--LB`/`PS-LB`).

Whichever you use, check the decoded JSON for the _fields_ you need (`Bat_V`, the UVC value, `Exti_status`), not just the model label.

### FPort 5: the device-status uplink and downlink 26 01

"Device Status (FPORT=5)" is sent once after the join; you can ask for it again at any time with the downlink **`26 01`**.

| Size (bytes) | 1            | 2                | 1              | 1        | 2   |
| ------------ | ------------ | ---------------- | -------------- | -------- | --- |
| Value        | Sensor Model | Firmware Version | Frequency Band | Sub-band | BAT |

**Sensor Model** — "For UV254-LB, this value is 0x16".

**Firmware Version** — "0x0100, Means: v1.0.0 version". Two bytes; the decoder splits the low nibble of the first byte and the high nibble into the version string.

**Frequency Band** — §2.3.1 lists fourteen codes for this model (more than the eight order codes, because they include variants such as KZ865, RU864 and MA869):

| Code | Band  | Code | Band    |
| ---- | ----- | ---- | ------- |
| 0x01 | EU868 | 0x08 | AS923-1 |
| 0x02 | US915 | 0x09 | AS923-2 |
| 0x03 | IN865 | 0x0A | AS923-3 |
| 0x04 | AU915 | 0x0B | CN470   |
| 0x05 | KZ865 | 0x0C | EU433   |
| 0x06 | RU864 | 0x0D | KR920   |
| 0x07 | AS923 | 0x0E | MA869   |

**Sub-band** — "AU915 and US915: value 0x00 \~ 0x08; CN470: value 0x0B \~ 0x0C; Other Bands: Always 0x00".

**Battery** — a 16-bit millivolt value: "Ex1: 0x0B45 = 2885mV", "Ex2: 0x0B49 = 2889mV". The decoder's field name is `Bat_V`, in volts.

**Worked FPort 5 example.** Take the manual's own byte pattern in the order of the table:

| Byte(s) | Hex     | Decodes as                                 |
| ------- | ------- | ------------------------------------------ |
| 0       | `16`    | Sensor Model 0x16 → UV254-LB               |
| 1–2     | `01 00` | Firmware v1.0.0                            |
| 3       | `01`    | Frequency band EU868                       |
| 4       | `00`    | Sub-band 0 (not used in EU868)             |
| 5–6     | `0B 45` | 2885 mV battery (the manual's own example) |

![FPort 5 device status parsed in The Things Stack v3](https://wiki.dragino.com/assets/images/1675144504430-490-bea4eed564d38772744a07c461f3ecf9.png)

_§2.3.1's TTN parse of the FPort 5 status: sensor model, firmware, band, sub-band and battery volts all come from this 7-byte frame._

**Why the battery reads \~2.9 V and not 3.6 V.** The ER26500 Li/SOCl₂ cell sits at about 3.6 V open-circuit, but the pack runs through a diode drop to the microcontroller rail and a 2.9–3.0 V report is normal (the manual's two examples are 2885 and 2889 mV). A reading that steps down towards 2.5 V is the end of life warning — 2.5 V is also the bottom of the §1.3 supply window.

### FPort 2: the 9-byte sensor frame, field by field

§2.3.2: "Uplink payload includes in total 9 bytes."

| Size (bytes) | 2   | 2           | 2               | 2                          | 1                        |
| ------------ | --- | ----------- | --------------- | -------------------------- | ------------------------ |
| Value        | BAT | Probe Model | 0 \~ 20mA value | UVC Value (0 \~ 5 V value) | IN1 & IN2 Interrupt flag |

![The FPort 2 payload table from §2.3.2](https://wiki.dragino.com/assets/images/image-20230607180529-1-ec9fd6d22e4e1020535252e18cde83a4.png)

_§2.3.2's payload table as printed: nine bytes, five fields, with the UVC reading as a raw 16-bit value at the end of the two analog words._

**BAT (bytes 0–1).** §2.3.3: "Check the battery voltage for UV254-LB. Ex1: 0x0B45 = 2885mV, Ex2: 0x0B49 = 2889mV." The decoder divides by 1000 into `Bat_V`.

**Probe Model (bytes 2–3).** Not described anywhere in §2.3. The official decoder returns it as `Probe_mod` without interpreting it. On this model it is a constant for the fitted 254 nm probe; record it once so a swapped probe is visible.

**0 \~ 20 mA value (bytes 4–5).** The decoder names this field `IDC_intput_mA` (the typo is the decoder's). §2.3.4 says the UVC probe is on `VDC_IN`; nothing on the page says what sits on the current input. Treat it as a spare analogue channel reading a mA device, or as a don't-care if nothing is wired — but do not read it as UVC.

**UVC value (bytes 6–7).** §2.3.4: "The UVC detect probed is connected to the VDC\_IN pint. The probe has a 0\~5v output and map to 0～5mw/cm²." So `value / 1000` = volts = mW/cm², because 5 V maps to 5 mW/cm².

**IN1 & IN2 & INT flag (byte 8).** §2.3.5 shows how to pull four bits out of it — see the next section.

**The decoder's own checks.** The official script maps the 16-bit UVC word to a value in mW/cm² and, when that value exceeds 5, replaces it with the string "invalid data". If your dashboard goes blank or shows "invalid data" for the UVC field, the first thing to check is whether the raw word is above 5000 (5.000 V) — a saturated probe, not a network fault.

### Worked decoding examples for FPort 2 and the mW/cm² scale

The manual gives one worked byte (`0x0625`) for the UVC field and one (`0x09`) for the flag byte. Here they are put back into a full 9-byte frame so the field arithmetic can be followed end to end.

**Example frame.** `0B 45 00 01 00 00 06 25 09` — a plausible FPort 2 uplink built from the manual's own example values.

| Bytes | Hex     | Decimal | Meaning                                                            |
| ----- | ------- | ------- | ------------------------------------------------------------------ |
| 0–1   | `0B 45` | 2885    | Battery 2885 mV = 2.885 V                                          |
| 2–3   | `00 01` | 1       | Probe model word (uninterpreted)                                   |
| 4–5   | `00 00` | 0       | 0–20 mA channel: 0.00 mA (nothing on the current input)            |
| 6–7   | `06 25` | 1573    | UVC raw 1573 → 1.573 V → 1.573 mW/cm²                              |
| 8     | `09`    | 9       | Flags: IN1 high, IN2 low, INT pin high, interrupt-generated packet |

**The UVC value.** §2.3.4's original line: "0x625(H) = 1573(D)/1000= 1.573 V... Which means 1.537mw/cm²". The first half of that sentence is right: `0x0625` is **1573**, and 1573/1000 is **1.573 V**. Since the probe maps 0–5 V onto 0–5 mW/cm², the reading is **1.573 mW/cm²**. The "1.537" printed after it is a digit transposition. The official decoder applies the 1:1 mapping, so the JSON number will be 1.573; if someone in a spreadsheet quotes 1.537 they have copied the prose instead of the arithmetic.

**The flag byte.** §2.3.5's decode of `0x09`:

| Test                  | Arithmetic               | Result                          |
| --------------------- | ------------------------ | ------------------------------- |
| IN1 pin level         | `(0x09 & 0x08) >> 3` = 1 | IN1 is **high**                 |
| IN2 pin level         | `(0x09 & 0x04) >> 2` = 0 | IN2 is **low**                  |
| Interrupt pin level   | `(0x09 & 0x02) >> 1` = 1 | INT pin is **high**             |
| Interrupt packet flag | `0x09 & 0x01` = 1        | this is an **interrupt uplink** |

"0x00: Normal uplink packet. 0x01: Interrupt Uplink Packet." The decoder labels the four bits `IN1_pin_level`, `IN2_pin_level`, `Exti_pin_level` and `Exti_status`.

**Reading a normal uplink.** A periodic frame with nothing wired to the digital inputs would carry a flag byte of `0x00` (IN1 low, IN2 low, INT low, normal packet). If IN1 and IN2 are left floating, read them before drawing conclusions: §2.3.5 says only "IN1 and IN2 are used as digital input pins" and does not state whether an internal pull resistor is fitted.

**A second example: near saturation.** Bytes 6–7 = `13 88` is 5000 decimal → 5.000 V → 5.000 mW/cm² — the top of the scale. Anything above that (`13 89` = 5001) is reported by the decoder as "invalid data". If the site sees that continuously, the probe is over-range: move it further from the lamp or fit an attenuator, and expect the sensor to stop being able to show the difference between "strong" and "very strong".

### Interrupt mode: AT+INTMOD, the 0x06 downlink and the flag byte

§3.3.2 "Set Interrupt Mode" is the one sensor-specific command that changes _when_ the sensor sends.

| AT command    | Meaning                                                                       |
| ------------- | ----------------------------------------------------------------------------- |
| `AT+INTMOD=?` | "Show current interrupt mode" → e.g. `0 OK the mode is 0 = Disable Interrupt` |
| `AT+INTMOD=2` | Set the interrupt mode (see the table below)                                  |

The manual's own function text for the set command is garbled: it reads "Set Transmit Interval (Disable Interrupt), (Trigger by rising and falling edge) (Trigger by falling edge) (Trigger by rising edge)" — the four parentheticals are the four modes, pasted into one cell. Read it as:

| Value | Mode                               |
| ----- | ---------------------------------- |
| 0     | Disable interrupt                  |
| 1     | Trigger by rising edge             |
| 2     | Trigger by falling edge            |
| 3     | Trigger by rising and falling edge |

That reading matches the downlink examples, which call value **3** "rising edge trigger" — see the conflict list at the end; the manual's parenthetical ordering and the example disagree, so **verify the edge you get on the bench** before relying on 1 vs 2 vs 3 for a production alarm.

**Downlink `0x06`.** "Format: Command Code (0x06) followed by 3 bytes … the interrupt mode of the end node is set to 0x000003=3 (rising edge trigger), and the type code is 06."

* `06 00 00 00` — "Turn off interrupt mode"
* `06 00 00 03` — "Set the interrupt mode to rising edge trigger"

**The inconsistency.** The text says "followed by 3 bytes" but both examples are **four** bytes after the command byte (`06` + `00 00 00` or `00 00 03`). Follow the examples — three payload bytes after the `06` — and test on the bench.

**What an interrupt uplink looks like.** When a rising edge on the interrupt pin (`GPIO_EXIT` in the manual's wording) triggers a transmission, FPort 2 is still used, the payload is still 9 bytes, and bit 0 of the flag byte is set to 1. §2.3.5: "This data field shows if this packet was generated by Interrupt Pin or not. Click here for the hardware and software set up. Note: The Internet Pin is a separate pin in the screw terminal."

**Designing around it.** The interrupt input is an edge detector, not a threshold comparator: there is no way to say "send only when UVC falls below 1 mW/cm²". For lamp-failure alarming the practical pattern is:

1. keep the periodic uplink at a sensible interval (20 minutes by default; `AT+TDC` sets it);
2. alarm on the _server_ when the UVC field stays below a duty threshold for N consecutive uplinks;
3. use the interrupt pin only for a hard wired signal you already have — a lamp ballast fault contact, an airflow switch — wired into the terminal labelled INT.

### Downlink and AT command reference: TDC, INTMOD and the DLWS-005 common set

§3.1 splits configuration into two piles: commands "the same for all Dragino devices which support DLWS-005 LoRaWAN Stack" (documented on the wiki's _AT Commands and Downlink Command_ page), and commands "only valid for UV254-LB". Only the second pile is reproduced in this manual.

**UV254-LB-specific commands.**

| Feature           | AT command  | AT example                                            | Downlink                                                            |
| ----------------- | ----------- | ----------------------------------------------------- | ------------------------------------------------------------------- |
| Transmit interval | `AT+TDC`    | `AT+TDC=?` → `30000 OK` (30 s); `AT+TDC=60000` → 60 s | `0x01` + 3-byte seconds: `01 00 00 1E` = 30 s, `01 00 00 3C` = 60 s |
| Interrupt mode    | `AT+INTMOD` | `AT+INTMOD=?` → `0 OK`; `AT+INTMOD=2`                 | `0x06` + 3 bytes: `06 00 00 00` off, `06 00 00 03` rising edge      |
| Password          | `AT+PWORD`  | `AT+PWORD=?` → `123456 OK`, `AT+PWORD=999999`         | not available                                                       |
| Reset             | `ATZ`       | —                                                     | `04 FF`                                                             |
| Factory reset     | `AT+FDR`    | —                                                     | `04 FE`                                                             |
| Device status     | —           | —                                                     | `26 01` → FPort 5 reply                                             |
| Request uplink    | —           | —                                                     | `08 FF`                                                             |

**Common DLWS-005 commands you will actually use** (their full definitions live on the Dragino wiki's _AT Commands and Downlink Command_ page, linked from §3.2; the downlink forms below are the ones the sibling Dragino manuals tabulate and are what this class of node implements):

| Setting                  | AT command                           | Downlink              |
| ------------------------ | ------------------------------------ | --------------------- |
| OTAA / ABP select        | `AT+NJM=1` (OTAA) / `AT+NJM=0` (ABP) | `20 01` / `20 00`     |
| ADR on/off               | `AT+ADR=1` / `AT+ADR=0`              | `22 01` / `22 00`     |
| Data rate and TX power   | `AT+DR=n`, `AT+TXP=n`                | `22 <ADR> <DR> <TXP>` |
| Confirmed uplinks        | `AT+CFM=1` / `0`                     | `05 01` / `05 00`     |
| Reply / echo downlink    | `AT+RPL=1` / `0`                     | `21 01` / `21 00`     |
| Dwell time (AS923/AU915) | `AT+DWELL=1` / `0`                   | `25 01` / `25 00`     |
| Rejoin time-out          | `AT+RJTDC=n` (minutes)               | `26 00 <n>`           |
| Save config to flash     | `AT+CFS=1`                           | —                     |
| Print configuration      | `AT+CFG`                             | —                     |
| Version                  | `AT+VER`                             | —                     |

**A note on `AT+TDC` and battery.** The default of 30000 ms shown by `AT+TDC=?` is _not_ the operating default: §2.1 and §2.4 both say the sensor uplinks every 20 minutes out of the box. The 30-second value is what the command table happens to show as the current-register example. Do not assume a new unit is on a 30-second interval from that line alone — read `AT+TDC=?` on the actual unit.

**Downlink construction rule.** Every one of these commands is a one-byte opcode followed by fixed-width big-endian arguments. The manual's own phrasing: "Command Code (0x01) followed by 3 bytes time value" and "time : uplink interval in seconds, represented by 3 bytes in hexadecimal". There is no checksum and no length byte — a truncated downlink is simply ignored.

### The AT console over BLE and UART, and the password

§3.1 lists the three ways to configure the sensor, in the manual's own order:

1. **AT Command via Bluetooth Connection (Recommand Way)** — the manual's spelling; the BLE instructions are a separate wiki page;
2. **AT Command via UART Connection** — §6.1 "How to use AT Command via UART to access device? See: UART Connection";
3. **LoRaWAN Downlink** — per-platform instructions on the wiki's _IoT LoRaWAN Server_ page.

**Over BLE.** Press ACT once (1–3 s) to wake BLE — "BLE module will be active and user can connect via BLE to configure device" (§1.6) — then connect within **60 seconds** (§1.7). The BLE service exposes the same AT console described in the shared Dragino BLE configure instructions: a password prompt first, then plain AT commands.

**Over UART.** The FAQ (§6.1) points to the generic _UART Connection_ page rather than reproducing a pin-out, which is typical for the LB-series where the programming pads sit under the cover. Expect the usual Dragino sequence: 9600 baud, enter the password, then `ATZ`.

**The password.** `AT+PWORD=?` returns `123456 OK` by default and `AT+PWORD=999999` shows how to change it (§3.2's neighbour table in the manual is shared across the LB family: "Feature: Set device password, max 9 digits"). "Downlink Command: No downlink command for this feature." Write the new password down: if you forget it, the documented recovery is not on this page.

**A sensible first session.**

```
AT+VER            # firmware string
AT+CFG            # full configuration dump
AT+TDC=?          # current uplink interval
AT+INTMOD=?       # current interrupt mode
AT+DEUI           # DevEUI as the device sees it
AT+APPEUI         # JoinEUI
AT+ADR=1          # let the network server manage data rate
AT+CFS=1          # save to flash if you changed anything
ATZ               # reboot so the new settings take effect
```

### Datalog on FPort 7 and the decoder source

The UV254-LB manual (§2.3) documents only FPort 5 (status) and FPort 2 (sensor value). The **official decoder** decodes a third port:

* **FPort 7** → the function returns a battery voltage plus a list of stored values (`Bat_V` and an array of readings). That is the datalog channel — historical readings retrieved after a poll-downlink in the shared DLWS-005 `0x31` format.
* **FPort 5** → the 7-byte device-status frame described above.
* **anything else** (i.e. FPort 2) → the 9-byte sensor frame.

**What that means in practice.** If you enable datalog polling on a scheduler (the `0x31` + start time + end time + interval downlink that the PB05-L and PF52 manuals tabulate in full) the sensor will answer on FPort 7, and the stock UV254-LB decoder already knows how to unpack it even though §2.3 does not describe it. Until you have tested it, treat FPort 7 as an undocumented-for-this-model feature: log the raw bytes, and add a decoder branch if your network server's copy of the script does not include one.

**Reading the decoder itself.** Two facts about the published script matter when you paste it into TTN:

1. it labels the sensor model byte `0x16` as **`PS-LB`** in the TTN build (and `UV254-LB` in the ChirpStack build) — a naming slip inherited from the PS-LB decoder;
2. it clips the UVC value at 5 mW/cm² and substitutes "invalid data" above it.

Neither affects the numbers, but both confuse a dashboard that keys on the device type string. If your platform groups by `SENSOR_MODEL`, patch that one string.

**Adding a field for the 0–20 mA channel.** The stock decoder emits both analog words, so no patch is needed unless you want units. Multiply the `IDC_intput_mA` value by 1 to get mA (the raw word is already in units of 0.001 mA × something the manual does not state — check the decoder's arithmetic before publishing a scale).

### Datacake: from TTN to a dashboard

§2.5 "Show Data in DataCake IoT Server" is another step-by-step against **Datacake**:

1. **Add the Datacake integration in TTN** — §2.5: "To configure the Application to forward data to DATACAKE you will need to add integration."
2. **Create the UV254-LB product in Datacake** — §2.5 "Step 4: Create UV254-LB product."
3. **Add the payload decoder** — §2.5 "Step 5: add payload decode" (Datacake asks for a decoder script again on its side).
4. **Watch the data arrive** — "After added, the sensor data arrive TTN, it will also arrive and show in Datacake."

![Datacake payload decoder step for the UV254-LB](https://wiki.dragino.com/assets/images/image-20230626144658-3-959ac6c6ede433fc92f239017680425d.png)

_§2.5 step 5: the same 9-byte FPort 2 decode, pasted a second time inside Datacake._

**Do not double-decode.** In TTN the payload formatter already turns the 9 bytes into JSON fields. If you pass `decoded_payload` through the webhook, Datacake should map those fields; only use Datacake's decoder box when you forward the raw `frm_payload` (base64) instead.

**What a useful lamp-monitoring dashboard shows.** At minimum: the UVC value in mW/cm², the battery voltage, the last-seen time and an alarm when UVC stays below the duty threshold for N samples. Two fields the UV254-LB provides but the manual's own examples do not use: the flag byte's `Exti_status` (was this uplink an interrupt?) and `IN1`/`IN2` pin levels (is the external contact open or closed?).

### Firmware: OTA, UART TTL and the changelog

§5 "OTA firmware update" explains why to update: "User can change firmware UV254-LB to: Change Frequency band/ region. Update with new features. Fix bugs."

**Where the firmware is.** §2.7 "Firmware Change Log" gives a Dropbox folder: `https://www.dropbox.com/sh/hk4dpwtttyz8lpi/AAA6axLQ7u0hKcr8Cmz3yxaga?dl=0`. The same link is repeated in §5 as "Firmware and changelog can be downloaded from".

**Two methods (§5).**

1. **OTA (wireless) — "Recommended way"** — "Firmware OTA Update for LoRaWAN End Node", a shared Dragino procedure. OTA is the only route that does not need the enclosure opened; it needs a LoRaWAN Classic-OTA-capable server (TTN v3 with the _Firmware Update_ feature, ChirpStack, etc.) and a battery good enough to carry the image.
2. **UART TTL** — §6.2 "How to update firmware via UART port? See: UART TTL Firmware Update."

**The OTA trigger on the button.** §1.6: after a >3 s press "device will enter OTA mode for 3 seconds. And then start to JOIN LoRaWAN network". So a long press is also the manual's window in which an OTA multicast can land.

**A sane upgrade policy for a lamp monitor.** Pin the firmware version in the asset register (it is visible in the FPort 5 status frame), read the changelog, and do band changes and feature upgrades in one maintenance visit — an OTA that fails mid-image on a 5-year-cell sensor leaves you with a unit that needs a ladder and a cable.

### Battery: 8500 mAh Li/SOCl₂ and what it means in practice

§4: "UV254-LB uses ER26500 + SPC1520 battery pack. See below link for detail information about the battery info and how to replace."

**The pack.** An **ER26500** lithium-thionyl-chloride (Li/SOCl₂) cell — the C-size 8500 mAh primary cell — in parallel with an **SPC1520** super-capacitor. §1.3: "Li/SOCI2 un-chargeable battery", "Capacity: 8500mAh", "Self-Discharge: <1% / Year @ 25°C", "Max continuously current: 130mA", "Max boost current: 2A, 1 second".

**Why a super-capacitor.** Li/SOCl₂ cells have high energy density but poor pulse capability; the capacitor buffers the 125 mA transmit burst (20 dBm) so the cell never sees it. §1.3's "Max boost current: 2A, 1 second" is the capacitor's number, not the cell's.

**What that means for the uplink interval.** Dragino's battery-life calculator is the only honest way to translate an interval into years — the manual links it from §4 through the battery-analysis document. As a rule of thumb the trade is linear in the number of uplinks: 20 minutes is the default and §1.1's "up to 5 years" claim is made for default-like duty. Dropping to a 1-minute interval multiplies the radio-on time by twenty; the sleep current (5 µA) stops being the dominant term and the years turn into months.

**Cold and heat.** −40 \~ 85 °C is the _device_ rating (§1.3). Li/SOCl₂ cells have a passivation layer that forms faster at low temperature and can cause a voltage dip on the first pulse after a cold soak — one more reason the capacitor is there. If the install is in a cold plant room, put the sensor where the lamp's own heat moderates the temperature, not on the cold wall.

**Battery warning in your dashboard.** Watch `Bat_V` from both FPort 2 and FPort 5. The manual's "fresh" examples are 2885 and 2889 mV. A steady decline towards 2.5 V — the bottom of the §1.3 supply window — is the replace-the-pack signal.

### Commissioning checklist and acceptance testing

A bench-and-ladder sequence derived from §1.6, §2.2–§2.5 and §3.3. Nothing in it is inventing a spec: each step maps back to a section of the manual.

**Before going on site.**

1. Photograph the registration sticker (§2.2) and record DevEUI, AppEUI and AppKey — the sticker is "inside the package" and the keys are not readable over the air.
2. Create the application and register the device **manually** in TTN v3 (LoRaWAN 1.0.3, RP001 1.0.3 rev A).
3. Paste the official `UV254-LB` decoder into the payload formatter (§2.3.6).
4. Decide the uplink interval (`AT+TDC`, or `0x01`) and the interrupt mode (`AT+INTMOD`, or `0x06`) — write them down.
5. Wake the sensor: press ACT **more than 3 s**. Green fast blink ×5, a 3 s OTA window, then join (§1.6).
6. Confirm the join in the Live data panel; the green LED stays solid 5 s.

**First uplinks.**

7. Expect the **FPort 5** status frame first, then **FPort 2** every 20 minutes (§2.3.1, §2.4).
8. Decode FPort 5: model `0x16`, firmware, band `0x01` for EU868, battery \~2885–3000 mV.
9. Decode FPort 2: battery, probe model, 0–20 mA word, UVC word, flag byte.
10. Send `26 01` from the console and confirm an FPort 5 reply arrives.
11. Send `06 00 00 00` to switch interrupt mode off and confirm with `AT+INTMOD=?` over BLE.

**Acceptance table.**

| Test            | How                                             | Pass criterion                                                                             |
| --------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Join            | Long-press ACT; watch the console               | Join-request / join-accept; green LED solid 5 s                                            |
| FPort 5 status  | First uplink after join, or `26 01`             | 7 bytes, model `0x16`, band code matches the `XX` ordered                                  |
| FPort 2 frame   | Next periodic uplink                            | 9 bytes, FPort 2, decodes in the official decoder                                          |
| Battery field   | Read `Bat_V`                                    | ≈ 2.88–3.00 V on a fresh pack (manual examples 2885 / 2889 mV)                             |
| UVC scale       | Expose the probe to the lamp and read the value | Value between 0 and 5.000; "invalid data" means over-range                                 |
| UVC response    | Cover the probe, then uncover                   | Reading falls to \~0 and returns; a stuck value points at the probe or the `VDC_IN` wiring |
| Flag byte       | Read the decoded flags                          | `Exti_status` = 0 on periodic frames; 1 on an interrupt-triggered frame                    |
| Interrupt input | Drive the INT pin                               | An extra FPort 2 uplink with bit 0 set                                                     |
| BLE             | Press ACT 1–3 s, connect within 60 s            | AT console answers after the password                                                      |
| Uplink interval | `AT+TDC=?` / `AT+TDC=60000`                     | Report changes; a 60 s interval shortens battery life — revert after the test              |
| Deep sleep      | Press ACT ×5                                    | Red LED solid 5 s, no further uplinks                                                      |

### Troubleshooting

The UV254-LB manual has no dedicated troubleshooting section — §6 is a two-question FAQ that points at the shared UART pages. The table below is built from the behaviour the manual _does_ specify plus the shared Dragino failure modes; each row names where the evidence comes from.

| Symptom                                         | Likely cause                                                                    | Fix                                                                                                    |
| ----------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| No join after power-on                          | The sensor ships in **deep sleep** (§1.5)                                       | Long-press ACT > 3 s; the green LED must fast-blink 5 times                                            |
| Join fails repeatedly                           | Wrong band image: `XX` does not match the gateway's frequency plan (§8)         | Check the band code in FPort 5; re-flash the matching image (§5)                                       |
| Join succeeds but no sensor uplinks             | Still waiting out the 20-minute default (§2.4)                                  | Press ACT 1–3 s for an immediate uplink, or shorten `AT+TDC` for the test                              |
| UVC value stuck at 0                            | Probe not on `VDC_IN`, or the lamp's 254 nm output is blocked by ordinary glass | Re-seat the probe connector; use quartz glass; test with the probe held near a known UVC source        |
| UVC value reads "invalid data"                  | Raw word > 5000 — the probe is over 5 V output (over-range)                     | Move the probe further from the lamp; 5 mW/cm² is the top of the scale (§1.3)                          |
| UVC reading looks 1000× wrong                   | Manually dividing by 1000000, or copying §2.3.4's "1.537" typo                  | Value = raw/1000 = volts = mW/cm² (1:1). 0x0625 = 1.573                                                |
| `Bat_V` falls below \~2.6 V                     | End of cell life                                                                | Replace the ER26500 + SPC1520 pack (§4)                                                                |
| No FPort 5 reply to `26 01`                     | Downlink not received — Class A only opens the RX window after an uplink        | Send the downlink immediately after an uplink, or press ACT to force one                               |
| Interrupt never fires                           | `AT+INTMOD` is 0 (disable), or the wrong edge is selected                       | Enable a mode (1/2/3) and confirm the edge on the bench — the manual's mode table and example disagree |
| BLE app cannot find the sensor                  | The 60-second BLE window has closed (§1.7)                                      | Press ACT again (uplink or activate) and connect within 60 s                                           |
| Sensor stopped after a "test"                   | Someone pressed ACT ×5 → deep sleep                                             | Long-press ACT > 3 s to reactivate                                                                     |
| Decoded JSON says `PS-LB`                       | TTN build of the official decoder labels sensor model `0x16` as PS-LB           | Cosmetic; patch the label or use the ChirpStack build                                                  |
| Decoder shows a `0–20 mA` field you never wired | Spare analogue channel                                                          | Ignore it, or confirm it reads 0 when shorted to GND                                                   |
| Firmware update via UART not found              | §6.2 defers to the generic _UART TTL Firmware Update_ page                      | Use the shared Dragino UART procedure or the OTA route (§5)                                            |

### Frequently asked questions

**What is the UV254-LB actually measuring?** UVC intensity at **254 nm** — the mercury-lamp disinfection wavelength — expressed in **mW/cm²**, 0 to 5. §1.1: "convert the UVC Intensity to LoRaWAN wireless data".

**How do I read the UVC field?** Bytes 6–7 of the 9-byte FPort 2 payload are a 16-bit value; `value / 1000` gives volts, and volts map 1:1 to mW/cm² (§2.3.4). `0x0625` = 1573 → **1.573 mW/cm²**.

**Why does the manual say 1.537 mW/cm² for that value?** A transposition in §2.3.4. 1573/1000 = 1.573. The official decoder computes 1.573.

**What is the difference between FPort 2 and FPort 5?** FPort 2 is the sensor value (9 bytes). FPort 5 is the device status: model, firmware, band, sub-band, battery (7 bytes), sent once after join and on request with `26 01`.

**Can I use it outdoors?** §1.1 calls it an "indoor UVC sensor" and no IP rating is published. The −40 \~ 85 °C figure is the device rating, not a promise about rain.

**How do I change the uplink interval?** `AT+TDC=60000` for 60 seconds over BLE/UART, or downlink `01 00 00 3C`. Default is 20 minutes (§2.1, §2.4).

**How do I request an uplink?** Press ACT for 1–3 s (§1.6). Simpler than a downlink on a Class A device.

**How do I know the battery level?** The first two bytes of FPort 2 and the last two of FPort 5 are the battery in millivolts (§2.3.3: `0x0B45` = 2885 mV).

**Does the sensor need a gateway on site?** Yes — the manual's own example is an LPS8v2 gateway (§2.2). There is no cellular variant of the UV254-LB.

**What happens if the CUV lamp is switched off?** The UVC reading goes to (or near) zero. Alarming on "value below threshold for N samples" is the intended use.

**Can the interrupt input measure a threshold?** No. `AT+INTMOD` selects an **edge** on a GPIO, and gives one extra uplink per event. Threshold logic belongs on the server.

**Can I set the time on the UV254-LB?** The UV254-LB manual does not document a timestamp field or an `AT+TIMESTAMP` command for this model. If you need time-stamped data, timestamp at the network server.

**Can I put the sensor back in deep sleep before shipping?** Yes — press ACT five times: "Red led will solid on for 5 seconds. Means UV254-LB is in Deep Sleep Mode" (§1.6).

**Where is the firmware?** §2.7's Dropbox changelog link; update OTA or over UART (§5).

**Is there an official decoder?** Yes, in `dragino-end-node-decoder/UV254-LB` (§2.3.6). It labels `0x16` as PS-LB in the TTN build — see the validation notes.

### Downloads and technical documents

| Resource                          | Link                                                                                                                                                                                                 | Purpose                                                                     |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| UV254-LB documentation page       | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/air-quality-water-quality-environmental/uv254-lb/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/air-quality-water-quality-environmental/uv254-lb/) | The primary source for this guide — §1 to §10                               |
| UV254-LB decoder folder           | [https://github.com/dragino/dragino-end-node-decoder/tree/main/UV254-LB](https://github.com/dragino/dragino-end-node-decoder/tree/main/UV254-LB)                                                     | Official TTN and ChirpStack payload decoders (§2.3.6)                       |
| Firmware changelog / firmware     | [https://www.dropbox.com/sh/hk4dpwtttyz8lpi/AAA6axLQ7u0hKcr8Cmz3yxaga?dl=0](https://www.dropbox.com/sh/hk4dpwtttyz8lpi/AAA6axLQ7u0hKcr8Cmz3yxaga?dl=0)                                               | §2.7 and §5 firmware download link                                          |
| AT commands and downlink command  | [https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/](https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/)                                                                         | The DLWS-005 common command set referenced in §3.1–§3.2                     |
| UART connection                   | [https://wiki.dragino.com/docs/LoRaWAN-FAQs/](https://wiki.dragino.com/docs/LoRaWAN-FAQs/)                                                                                                           | §6.1 "How to use AT Command via UART" — via the shared FAQ/connection pages |
| Firmware OTA update for end nodes | [https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/](https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/)                                                                                     | §5 "Firmware OTA Update for LoRaWAN End Node"                               |
| Battery life calculation          | [https://wiki.dragino.com/docs/FAQs/battery-life-calculation/](https://wiki.dragino.com/docs/FAQs/battery-life-calculation/)                                                                         | The battery-life calculator linked from §4                                  |
| Dragino LPS8v2 gateway            | [https://www.dragino.com/products/lora-lorawan-gateway/item/228-lps8v2.html](https://www.dragino.com/products/lora-lorawan-gateway/item/228-lps8v2.html)                                             | The gateway used in §2.2's network diagram                                  |

### References and validation

**Sources read on 26 December 2026:** the Dragino documentation page `https://wiki.dragino.com/docs/LoRaWAN-End-Node/air-quality-water-quality-environmental/uv254-lb/`, all sections (§1 to §10 together with the decoder link in §2.3.6), and the official `UV254-LB` decoder in `github.com/dragino/dragino-end-node-decoder` (TTN and ChirpStack builds). Retail price: the OpenELAB retailer comparison workbook, row 219, as of 18 December 2026.

**What was checked:** the FPort 2 field widths against §2.3.2 (2+2+2+2+1 = 9 bytes); the FPort 5 field order against §2.3.1; the band and sub-band code tables as printed; the flag-byte arithmetic for `0x09` recomputed from §2.3.5's own bit tests; the UVC scaling (`0x0625` = 1573 → 1.573 V) recomputed by hand, and compared with the decoder's arithmetic; the battery examples (2885 / 2889 mV) against the decoder's `Bat_V`; the price copied from the workbook row.

**Conflicts and gaps in the official manual, flagged for the reader:**

1. **UVC worked example** — §2.3.4 says `0x625` = 1573 → "1.573 V … Which means 1.537mw/cm²". 1573/1000 is 1.573, and the 1:1 mapping gives **1.573 mW/cm²**. The decoder agrees with 1.573.
2. **Sensor model label in the decoder** — the TTN build names `0x16` as `PS-LB` (and the ChirpStack build as `UV254-LB`); the manual says "For UV254-LB, this value is 0x16". Cosmetic but confusing in dashboards.
3. **`AT+INTMOD` mode descriptions** — the set-command row lists all four parentheticals for one value; the downlink example calls value 3 "rising edge trigger". The edge-to-number mapping must be verified on the bench.
4. **`0x06` downlink length** — text says "followed by 3 bytes"; both examples are 4 bytes after the opcode (`06 00 00 00`). This guide quotes the examples.
5. **`AT+TDC=?` example vs default** — the table shows `30000 OK` (30 s) while §2.1 and §2.4 say the default uplink interval is 20 minutes.
6. **FPort 7 is undocumented in §2.3** — the decoder handles a datalog port the text never mentions; the `0x31` poll format is not in this manual.
7. **"Internet Pin"** — §2.3.5 says "Note: The Internet Pin is a separate pin in the screw terminal", an evident typo for _interrupt_.
8. **`0–20 mA value` field** — present in the FPort 2 table and emitted by the decoder (`IDC_intput_mA`) but never described; the manual says only that the UVC probe is on `VDC_IN`.
9. **§9 dimensions and weights are blank** — "Device Size: cm / Device Weight: g / Package Size / pcs : cm / Weight / pcs : g".
10. **No §11 references, no datasheet link** — the page ends at §10 Support; there is no calibration, accuracy or response-curve data anywhere in the manual.
11. **Band list** — §1.2 names eight bands; §2.3.1 lists fourteen band codes (adding KZ865, RU864, AS923-1/2/3, MA869) that do not all exist as `XX` order codes.
12. **Encoder table wording for `AT+INTMOD=2`** — the manual's response column concatenates four different modes into one cell; transcribed as-is.
13. **"Step 5: add payload decode"** in §2.5 sits inside a Datacake walk-through whose earlier steps are only partly numbered in the page text.

**Disclaimer.** No hardware testing was performed; values were transcribed from the official documentation and should be confirmed against the current Dragino manual before procurement or deployment.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino CO2-LE indoor air sensor](dragino-co2-le-indoor-co2.md) · [Dragino AQS01 air-quality sensor](dragino-aqs01-co2-sensor.md) · [Dragino WQS-LB water-quality sensor](dragino-wqs-lb-water-quality-transmitter.md) · [Dragino PS-LB pressure and level sensor](dragino-ps-lb-ps-ls-pressure-sensor.md) · [Dragino LWL02 water-leak sensor](dragino-lwl02-water-leak-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md) · [OpenELAB Wiki home](../../)
