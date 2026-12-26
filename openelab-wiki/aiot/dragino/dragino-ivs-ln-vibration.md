---
description: >-
  Dragino IVS-LN guide: ISO 20816-1 vibration zones, stainless vibration probe
  and M5 or magnetic mounting, 12 V DC supply plus 1000 mAh backup battery,
  FPort 2 payload decoding with IEEE-754 frequency,
keywords:
  - Dragino IVS-LN
  - IVS-LN vibration sensor
  - IVS-LN LoRaWAN
  - LoRaWAN vibration sensor
  - IVS-LN payload decoder
  - IVS-LN FPort 2
  - IVS-LN AT+VIBE
  - IVS-LN alarm threshold
  - ISO 20816-1 vibration zones
  - IVS-LN datalog
  - IVS-LN downlink commands
  - IVS-LN 12V power supply
  - IVS-LN setup guide
  - IVS-LN troubleshooting
  - industrial vibration monitoring LoRaWAN
  - IVS-LN frequency band
---

# Dragino IVS-LN Industrial Vibration Sensor: Wiring, FPort 2 Payload, Alarms and ISO 20816-1

{% hint style="info" %}
**The IVS-LN is a LoRaWAN 1.0.3 Class A vibration monitor for motors, pumps and fans: a stainless composite vibration probe on a cable, read over Modbus-RTU by a separate LoRaWAN node and judged against ISO 20816-1 velocity zones.** It reports RMS velocity, displacement, acceleration, frequency and surface temperature on **FPort 2**, raises threshold alarms on **FPort 10**, and answers a `0x26 01` downlink with device status on **FPort 5**. **It is mains-powered: a 12 V DC supply is in the box and the 1000 mAh cell is only a backup.**
{% endhint %}

### What the Dragino IVS-LN is — and what it is not

The **Dragino IVS-LN** is a LoRaWAN industrial vibration sensor for rotating equipment: industrial motors, water pumps, fans and similar machinery. Dragino's description is explicit that the sensing element is "a composite vibration sensor" that "uses the standard Modbus-RTU protocol for data output", which the LoRaWAN node inside the enclosure reads, packages and uploads.

**Two parts, one product.** The box contains a **LoRaWAN node** (an IP-rated enclosure with an attachable antenna, a pressure balance valve, a push button, an LED, a 12 V DC input and a backup cell) and a **stainless vibration probe on a cable** (with an M5×0.8×7 mounting thread and a magnetic base). The probe is not an I²C or SPI sensor: the node powers it, speaks Modbus-RTU to it, and then converts the readings into a LoRaWAN uplink.

**What it measures.** Four vibration quantities plus temperature: **RMS vibration velocity** (0–50 mm/s, <1 % accuracy), **vibration displacement** (0–5000 µm peak-to-peak), **RMS acceleration** (16 g, <1 % accuracy), **vibration frequency** (10–1600 Hz or 10–5000 Hz depending on variant) and **surface temperature** (−40 to 80 °C). The measurement chain is stated as compliant with **ISO 20816-1**, the general guideline for evaluating machine vibration.

**What it is not.**

* **Not a battery-only sensor.** Dragino describes it as "powered by DC Power + 1000mAh BackUp Battery". The 12 V supply is the primary source; the cell exists to bridge power cuts and to keep the node alive for alarms. A buyer planning a five-year battery deployment should look at the battery-powered Dragino vibration and tilt products instead.
* **Not a raw waveform recorder.** The IVS-LN returns computed scalar metrics per axis (RMS velocity, displacement, acceleration, dominant frequency), not time-domain samples for FFT analysis on the server.
* **Not a certified condition-monitoring instrument.** ISO 20816-1 is cited as an evaluation guideline; Dragino does not claim a calibrated certification to it. Zone boundaries are for guidance.
* **Not a plug-and-play cloud product.** You need a LoRaWAN network server, a payload decoder, and a decision on alarm thresholds — all covered below.

### Order codes, frequency bands and what ships in the box

The order code is **`IVS-LN-XX`**, where `XX` is the factory-set LoRaWAN band. Dragino lists eight:

| Suffix   | Band          | Regional notes                                                                                                           |
| -------- | ------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `-AS923` | LoRaWAN AS923 | Asia-Pacific; confirm which AS923 sub-plan your network server uses (AS923-1/2/3 are also reported by the status uplink) |
| `-AU915` | LoRaWAN AU915 | Australia/New Zealand; dwell-time rules affect airtime                                                                   |
| `-EU433` | LoRaWAN EU433 | Limited to some markets; check national spectrum rules                                                                   |
| `-EU868` | LoRaWAN EU868 | Europe; the variant stocked by EU retailers                                                                              |
| `-KR920` | LoRaWAN KR920 | Korea                                                                                                                    |
| `-US915` | LoRaWAN US915 | North America; 0–8 sub-bands supported                                                                                   |
| `-IN865` | LoRaWAN IN865 | India                                                                                                                    |
| `-CN470` | LoRaWAN CN470 | China; sub-bands 0x0B–0x0C                                                                                               |

The feature list additionally names **RU864** and **MA869** as supported bands (the status uplink's band table includes `0x05 KZ865`, `0x06 RU864` and `0x0E MA869`), so the firmware knows about more bands than the eight suffixes in the order-info section. If you need one of those, confirm with the supplier before ordering.

**In the box (§8 Packing Info):** "IVS-LN LoRaWAN Industrial Vibration Sensor". Dragino's §1.9.1 also states: "By default, the device ships with a 12V DC power supply." Treat the probe, cable, antenna and 12 V adapter as part of the assembly rather than accessories. Dimensions and weights are not populated on the Dragino page — the packing table's "Device Size", "Device Weight", "Package Size / pcs" and "Weight / pcs" rows are empty — so ask the distributor for the shipping weight if you need it for freight.

**Variant caveat.** The specification lists two frequency ranges, **10–1600 Hz** or **10–5000 Hz**, without a documented order suffix that distinguishes them. Ask which sensor range is fitted before specifying the unit for a machine whose fault frequencies sit above 1.6 kHz.

### Measurement specification and ISO 20816-1 evaluation zones

The datasheet figures from §1.3, collected for specification review:

| Parameter                    | Range                             | Accuracy / note                           |
| ---------------------------- | --------------------------------- | ----------------------------------------- |
| Vibration frequency          | 10–1600 Hz or 10–5000 Hz          | Variant-dependent; the manual states both |
| RMS velocity                 | 0–50 mm/s                         | <1 %                                      |
| Vibration displacement       | 0–5000 µm peak-to-peak            | —                                         |
| RMS acceleration             | 16 g                              | <1 %                                      |
| Surface temperature          | −40 to 80 °C                      | Sensor surface, not ambient               |
| Operating temperature (node) | −40 to 85 °C                      | Common DC characteristics                 |
| LoRa RF                      | 862–1020 MHz                      | Max +22 dBm, RX sensitivity −139 dBm      |
| Backup battery               | 1000 mAh                          | <1 % per year self-discharge at 25 °C     |
| Sleep current                | 5 µA at 3.3 V                     | Same in IDLE between cycles               |
| Transmit current             | 125 mA at 20 dBm, 82 mA at 14 dBm | —                                         |

**ISO 20816-1 in practice.** Dragino reproduces the standard's "Typical Range of Boundary Values for Zones on Non-Rotating Parts — RMS Vibration Velocity (mm/s)" table. The boundary bands as read from the image are **A/B 0.71–4.5 mm/s**, **B/C 1.8–9.3 mm/s** and **C/D 4.5–14.7 mm/s**, with the note that the table "applies only to machines for which no specific standards exist and no adequate experience is available".

![ISO 20816-1 typical boundary values for zones A/B, B/C and C/D on non-rotating parts, RMS vibration velocity in mm/s](https://wiki.dragino.com/assets/images/iso-standard-reference-5088a8cec9a10ec92b2078909e4b49f1.png)

_Figure 3 — The ISO 20816-1 zone-boundary table reproduced in the Dragino manual, with its notes on small and large machines (official documentation)._

The standard's own caveats, also reproduced on the page, matter when you set thresholds:

* Small machines (electric motors up to about 15 kW) normally sit at the **lower** end of each boundary range.
* Large machines, and machines on flexible supports, normally sit at the **upper** end.
* A machine's normal zone must be established from a baseline, not from the table alone.

**How to use the numbers.** Pick the boundary that matches your machine class, take the **B/C** value as the alert threshold (for example 4.5 mm/s for a small pump on a rigid base) and the **C/D** value as the alarm threshold, then confirm with a baseline capture. The IVS-LN's alarm thresholds are configured in the sensor's own units via `AT+ALARM` and are compared against the measured RMS velocity, displacement, acceleration or frequency — see the alarm sections below.

### Mechanical installation, mounting and probe care

![IVS-LN node enclosure outline with attachable antenna, push button, LED indicator and pressure balance valve](https://wiki.dragino.com/assets/images/image-20250416143859-1-b3c9824e8356512944b9f193085713f1.jpeg)

_Figure 1 — Dragino's enclosure drawing for the IVS-LN node: attachable antenna, push button, LED indicator and pressure-balance valve (official documentation)._

![IVS-LN vibration probe dimension drawing: 67 mm body length, 50 mm mounting span, 30.5 mm and 26.5 mm diameters](https://wiki.dragino.com/assets/images/IVS%E5%B0%BA%E5%AF%B8-8a24256ba3c898c60ab84b205f0aec63.png)

_Figure 2 — The stainless vibration probe's outline dimensions in millimetres (official documentation)._

**Mounting the probe.** The probe has an **M5×0.8×7 thread** at its base and ships with a **magnetic mounting option**. Dragino's note is practical: "If you do not wish to use the magnetic mounting, you can unscrew the magnet from the head and use the threaded mounting instead." Choose by machine:

* **Stud mounting** (best) — drill and tap M5, screw the probe in, target a flat, unpainted surface within about 25 mm of the bearing housing. This gives the widest frequency response and the most repeatable readings.
* **Magnetic base** (quick) — good for survey and trial work; it holds well on clean cast iron but warns you against relying on it on thin sheet-metal guards, where the magnet damps high frequencies.
* **Not on a bracket or a guard.** Reading through a flexible cover will not represent the bearing vibration.

**Probe orientation and cable.** Mount the probe so the cable leaves without a tight radius, and clamp the cable to the machine so that the connector does not carry vibration. The probe is on a flying lead from the enclosure; the enclosure itself can be mounted nearby on a wall, a bracket or the machine frame.

**Enclosure.** The drawing shows an **attachable antenna**, a **pressure balance valve** (which prevents condensation being drawn in through the gland when the internal air expands) and an external 12 V DC connector. Mount the enclosure where lying water cannot pool on the cable gland, and do not paint over the pressure balance valve.

### Power supply: 12 V DC primary and the 1000 mAh backup pack

The IVS-LN is unusual among Dragino sensors in that its primary supply is external DC. §1.9.1: "Insert the male connector of the external 5\~12V DC power supply into the female connector on the outside of the LN version of the device. Note: By default, the device ships with a 12V DC power supply."

**Supply requirements.**

| Item                               | Value from §1.3                             | Practical meaning                       |
| ---------------------------------- | ------------------------------------------- | --------------------------------------- |
| Input voltage                      | 5–12 V DC (external connector)              | The supplied adapter is 12 V            |
| Backup battery                     | 1000 mAh, self-discharge <1 %/year at 25 °C | Buffers the node through outages        |
| Maximum continuous battery current | 130 mA                                      | Sets the usable peak load from the cell |
| Maximum boost current              | 2 A for 1 s                                 | Covers the transmit burst               |
| Sleep current                      | 5 µA at 3.3 V                               | Between cycles                          |
| Transmit current                   | 125 mA at 20 dBm, 82 mA at 14 dBm           | From the power spec table               |

**What the backup cell will and will not do.** A 1000 mAh Li-SOCl2-type cell with a 130 mA continuous limit can power a LoRaWAN Class A node for a long time — but not indefinitely, and Dragino does not publish a "days of backup" figure (§4 Battery & Power Consumption currently says "To be updated"). Treat the cell as an **outage bridge** and an **alarm-mode enabler** rather than as the deployment power source. With the default 20-minute uplink interval and typical short packets, a 1000 mAh cell is realistic for months of radio traffic; with alarm mode running (uplinks once a minute on FPort 10) the duty cycle rises sharply, and the cell is not the place to run that from for long.

**Installation notes.**

* Use the supplied 12 V adapter, or a 5–12 V DC supply that can deliver the transmit burst (2 A transient) without drooping. A weak adapter causes brown-out resets that look like LoRaWAN join failures.
* If the site has a 24 V cabinet rail, use a buck converter; Do not wire 24 V to the 5–12 V input.
* §4 in the fetched manual is marked "To be updated", so battery model, replacement procedure and expected life are not published; ask the supplier for the current cell type before planning field replacement.

### Button, LED behaviour and BLE configuration

The button is the only local control on the node. Its behaviour from §1.5:

| Action on ACT         | What the device does                                                                                                   | LED                                                  |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| **1–3 s press**       | Sends an uplink immediately (if already joined), and turns on BLE for configuration                                    | Blue blink once                                      |
| **More than 3 s**     | Activates the device: enters OTA mode for 3 s, then starts the OTAA join. Once joined, BLE is active for configuration | Green fast blink 5×, then green solid 5 s after join |
| **Five presses (x5)** | Deactivates the device into deep sleep                                                                                 | Solid red for 5 s                                    |

**BLE is a window, not a service.** §1.6: BLE is activated only when you press the button to send an uplink, press the button to activate the device, or the device powers on or resets. "If there is no activity connection on BLE in 60 seconds, sensor will shut down BLE module to enter low power mode." In practice: press 1–3 s, then connect a BLE scanner app or the Dragino configuration app within a minute. If the connection drops, press again.

**Deep sleep for storage and shipping.** §1.4: "Deep Sleep Mode: Sensor doesn't have any LoRaWAN activate. This mode is used for storage and shipping to save battery life." A unit that does nothing when you press the button for 3 s may simply be in deep sleep — the x5 press is a toggle, so press five times and try the long press again.

**Configuration routes.** §3.1 lists three: **AT commands over BLE** (recommended), **AT commands over UART** (enclosure open, see pin map), and **LoRaWAN downlinks** (remote). For a field engineer, BLE for commissioning and downlinks for later changes is the working combination.

### Pin definitions, UART and ISP access inside the enclosure

**What the connector map exposes.** Reading the annotated photo group by group:

* **Left header (sensor and expansion):** `VBAT OUT`, `+5V`, `RS485 A`, `RS485 B` (labelled just A and B), `BOARD_RX`, `BOARD_TX`, `GPIO_EXT1`, `SCL`, `SDA`, `ONE_WIRE`, `GND`. These are the pins through which the internal node talks to the vibration probe and could take an extra I²C, 1-wire or RS485 device.
* **Bottom left:** `+12V` input terminals, matching the external DC connector.
* **Top:** `ISP`, `RUN`, `LED`, a **power jumper** and `RESET`.
* **Right header (programming and console):** `GND`, `UART_TXD`, `UART_RXD`, `NRST`, `SWCLK`, `SWDIO`.

**UART configuration.** §3.1 points to Dragino's generic UART connection instructions for AT commands over serial. The right-hand header labelled `UART_TXD`/`UART_RXD`/`GND` is the console port: a 3.3 V USB-TTL adapter on TXD/RXD/GND is what the manual's screenshots use. Never connect a 5 V TTL adapter to these pins.

**ISP and SWD.** `SWCLK`, `SWDIO` and `NRST` are the ARM SWD programming port; `ISP` is the boot selector. These are factory-production and recovery interfaces: there is no user documentation for flashing over SWD, and the supported firmware paths are OTA-over-the-air or the Dragino UART update procedure named in §5.

**Power jumper.** The board has a power jumper used to connect or isolate the battery rail during storage and shipping. If a node refuses to power up from 12 V, check the jumper position first. The connector map is documented as a photo annotation rather than a schematic; there is no published pin table with voltage limits per pin, so treat every pin other than `+5V` and `+12V` as 3.3 V logic and confirm with Dragino support before connecting anything.

### Joining LoRaWAN with OTAA on TTN v3

§2.2 walks through a **The Things Network v3** registration with a Dragino LPS8v2 gateway. The workflow is the standard OTAA one:

1. **Create the gateway** in TTN (or use an existing one) and confirm it is online.
2. **Create an application** in TTN; give it a descriptive name and select the band that matches your `IVS-LN-XX` suffix.
3. **Register the end device** in TTN: "Add end device", select the **LoRaWAN version 1.0.3** and Regional Parameters v1.0.3 revision A, and enter the keys from the device label.
4. **Read the label.** The sticker carries `DevEUI`, `AppEUI` (as JoinEUI on newer consoles), `AppKey` and the serial number; Dragino's §2.2 screenshot shows a typical label with a QR code.
5. **Press the button for 5 s** (the manual's Step 3 wording) to activate the device — this is longer than the "more than 3 s" in §1.5, and both descriptions land in the same activate-and-join routine.
6. **Watch the join.** Green fast blink 5× first (OTA window), then the device begins the OTAA join; a solid green LED for 5 s means the join was accepted. The first uplink should appear within the default **20-minute** interval, or immediately if you press the button for 1–3 s.

**Band and sub-band.** US915 and AU915 networks require the correct **sub-band** (0–8). The device reports which sub-band it is using in the FPort 5 status payload, and the frequency plan chosen in TTN must match it. CN470 uses sub-bands 0x0B–0x0C.

**Keys and rejoin.** Every IVS-LN is "pre-load with a set of unique keys for LoRaWAN registrations". There is no published way to change the DevEUI, so if the label is lost the device cannot be re-registered. Photograph the label — all of it, including the QR code — before the enclosure is mounted.

**A repeatable sequence for a site visit:** record the label; register the end device; activate from the button; confirm the join and one FPort 2 uplink in the network server's live data; then send a `0x26 01` downlink and confirm the FPort 5 status reply. That is the minimum proof that the radio, the network and the application-level decoder all work.

### Uplink FPort 2: the single-packet sensor payload

In the default single-package mode (`AT+DATAUP=0`), periodic sensor data is sent on **FPort 2**. Dragino documents the format with the example configuration `AT+VIBE=15,1,2000` — all four items, one sample, 2000 ms sampling interval.

| Bytes | Field                          | Encoding                                                                             |
| ----- | ------------------------------ | ------------------------------------------------------------------------------------ |
| 2     | Battery                        | Millivolts, big-endian; `0x0B45` = 2885 mV, `0x0B49` = 2889 mV                       |
| 1     | Sampling Times                 | Number of samples in this payload; `0x01` = 1 sample                                 |
| 1     | Sampling Parameters            | Bit mask: 1 velocity, 2 displacement, 4 acceleration, 8 frequency; `0x0F` = all four |
| 2     | Temperature                    | Signed 16-bit, tenths of °C; `0x010B` = 26.7 °C, `0xFF3F` = −19.3 °C                 |
| 6     | X, Y, Z vibration velocity     | Three 16-bit unsigned values, 0.1 mm/s each; `0x0010` = 1.6 mm/s                     |
| 6     | X, Y, Z vibration displacement | Three 16-bit unsigned values, 0.1 µm each; `0x04E3` = 125.1 µm                       |
| 6     | X, Y, Z vibration acceleration | Three 16-bit unsigned values, 0.1 m/s² each; `0x0001` = 0.1 m/s²                     |
| 12    | X, Y, Z vibration frequency    | Three **IEEE-754 single-precision floats**, big-endian                               |

**Length is variable.** The fixed part is 4 bytes (battery, count, parameters, temperature). Each enabled item adds its width **per sample**: velocity 6 bytes, displacement 6, acceleration 6, frequency 12. So a full all-items payload with one sample is **4 + 6 + 6 + 6 + 12 = 34 bytes**, and with the default `AT+VIBE=15,1,2000` you should see exactly 34 bytes plus the LoRaWAN port byte on the network server.

![The Things Network Live data view showing an IVS-LN uplink decoded with the official Dragino payload decoder](https://wiki.dragino.com/assets/images/1782458477268-204-8aae59d06c6f6e3cb6cc045e0b7c6255.png)

_Figure 4 — TTN Live data with the IVS-LN payload decoder applied, as shown in the Dragino walkthrough (official documentation)._

**How the device picks a data rate.** The manual notes that the device "calculates the number of bytes in the uplink payload based on the customer-configured sampling parameters and sampling rate, and determines the minimum DR suitable for decoding". If the payload still exceeds the maximum packet size for that DR, "the excess groups are removed (the groups sampled first are removed ... the parameters within a single group are not split)". This trimming behaviour is designed for **ADR=1**; with ADR=0 the manual says to use the split-packet mode instead.

### Worked decode of an FPort 2 payload, scaling rules and IEEE-754 frequency

Dragino supplies worked examples for each field. Combined into a single walk-through, they show every conversion you need.

**1. Battery.** `0x0B45` = 2885 mV; `0x0B49` = 2889 mV. Two-byte big-endian, straight millivolts — no scaling.

**2. Sample count and parameters.** `0x01` = one sample. `0x0F` = 15 = velocity (1) + displacement (2) + acceleration (4) + frequency (8). Use the mask to know which fields follow: the decoder must branch on this byte.

**3. Temperature.** `(raw & 0x8000) == 0` → `raw / 10`. `0x010B` = 267 → 26.7 °C. `(raw & 0x8000) != 0` → `(raw − 65536) / 10`. `0xFF3F` = 65343 → −193 → −19.3 °C. A one-line shortcut in JavaScript is `(raw > 32767 ? raw - 65536 : raw) / 10`.

**4. Velocity (mm/s, 0.1 resolution).** `0x0010 0000 0017` → X = 16 → **1.6 mm/s**, Y = 0 → 0.0 mm/s, Z = 23 → **2.3 mm/s**. Divide by 10.

**5. Displacement (µm, 0.1 resolution).** `0x04E3 0000 071D` → X = 1251 → **125.1 µm**, Y = 0, Z = 1821 → **182.1 µm**.

**6. Acceleration (m/s², 0.1 resolution).** `0x0001 0002 0001` → X = 0.1, Y = 0.2, Z = 0.1 m/s².

**7. Frequency — this is the one that catches people.** The 12 bytes are three raw IEEE-754 floats, **not** fixed-point integers, and there is no divisor:

| Bytes         | Float             | Frequency    |
| ------------- | ----------------- | ------------ |
| `41 11 BA AB` | 9.108073234558105 | **9.108 Hz** |
| `40 B6 88 01` | 5.704102039337158 | **5.704 Hz** |
| `40 F7 D1 DC` | 7.744367599487305 | **7.744 Hz** |

In JavaScript: `const f = Buffer.from(hex, 'hex'); f.readFloatBE(0)`. In Python: `struct.unpack('>f', bytes.fromhex('4111BAAB'))[0]`. Dragino recommends a hex-to-float converter for manual checks.

**Sign and rounding watch-outs.** Temperature is the only signed field; velocity, displacement and acceleration are unsigned and cannot go negative. Round at presentation, not in the payload: 9.108073 Hz is the stored value, and rounding to 9.1 Hz before comparing with a threshold loses the only precision you have on a slow machine.

### Sampling configuration: AT+VIBE and how it drives payload size

`AT+VIBE=<enable_bits>,<MC>,<ST>` sets what the vibration sensor samples on each cycle:

* **`enable_bits`** — item mask: `1` velocity, `2` displacement, `4` acceleration, `8` frequency. Sum the codes you want: `3` = velocity + displacement, `7` = velocity + displacement + acceleration, `15` = all four.
* **`MC`** — number of samples. The manual text reads "range: 155", which is a run-together of **1 to 55** (both lines that contain it are missing the range dash, as is the sampling interval line).
* **`ST`** — sampling interval in milliseconds, range "100ms0,000ms" — i.e. **100 ms to 10 000 ms**.

Dragino's examples:

| AT command          | Meaning                                                         |
| ------------------- | --------------------------------------------------------------- |
| `AT+VIBE=3,3,1000`  | Velocity and displacement, 3 samples at 1000 ms                 |
| `AT+VIBE=7,3,1000`  | Velocity, displacement, acceleration, 3 samples at 1000 ms      |
| `AT+VIBE=15,3,1000` | All four items, 3 samples at 1000 ms                            |
| `AT+VIBE=15,1,2000` | All four items, 1 sample, 2000 ms (the payload-section example) |

**Downlink equivalents:** `B0 03 03 03 E8` (= `3,3,1000`), `B0 07 03 03 E8` (= `7,3,1000`), `B0 0F 03 03 E8` (= `15,3,1000`). Format: `0xB0` + enable bits + sample count + 16-bit interval in ms. Note that the 16-bit interval field caps the encoded value at 65535 ms even though the AT range is stated as 10 000 ms, so use the documented range.

**Think about the payload before you raise MC.** Each sample multiplies the payload: a one-sample all-items record is 34 bytes, five samples is about 150 bytes, and no LoRaWAN data rate can carry that in one packet. Either set `AT+ADR=1` and accept the manual's rule that earlier sample groups are dropped until the payload fits, or switch to subcontracting mode (`AT+DATAUP=1`) and accept that Dragino states "there are currently no decoders that support the sub-packet model".

### Single-packet versus subcontracting mode, and the regional payload limits

`AT+DATAUP` selects how the node handles payloads that do not fit:

| Command                 | Mode                                                                   | Downlink |
| ----------------------- | ---------------------------------------------------------------------- | -------- |
| `AT+DATAUP=0` (default) | Single-packet mode: auto-raises DR and trims overflowing sample groups | `AD00`   |
| `AT+DATAUP=1`           | Subcontracting / fragmented mode                                       | `AD01`   |

**The documented limits** (§2.3.2.2):

| Region        | Condition             | Max uplink bytes | Max payload bytes |
| ------------- | --------------------- | ---------------- | ----------------- |
| AU915 / AS923 | Uplink dwell time = 0 | 51               | 45                |
| AU915 / AS923 | Uplink dwell time = 1 | 11               | 5                 |
| US915         | Any                   | 11               | 5                 |
| Other bands   | Any                   | 51               | 45                |

"When `AT+ADR=0`, the maximum number of bytes in the payload is determined by the DR value." So the table describes the worst-case low-order modulation; with ADR on, the node steps up instead.

**The blunt warning.** §2.3.2.2 begins: "There are currently no decoders that support the sub-packet model." In fragments you receive the raw 5- or 45-byte chunks, and reassembling them is your job. Outside the US915 scenario, this is rarely worth the effort.

**When the problem actually occurs.** With US915's 5-byte payload DR0, even the fixed 4-byte header plus one 6-byte velocity triple is 10 bytes; one frequency triple takes it to 16 bytes. A small sub-band installation with a noisy gateway will therefore find only the smallest configurations fit at DR0. Options, in order of preference:

1. Set `AT+ADR=1`; if the link has margin, the node steps to DR1 or DR2.
2. Reduce the item mask (`AT+VIBE=3,...` for velocity + displacement = 16 bytes per sample; `AT+VIBE=1,...` for velocity alone = 10 bytes).
3. Reduce the sample count to 1 and shorten the sampling interval so the readings are still averaged over a sensible window.
4. Only then use `AT+DATAUP=1` and write a reassembly decoder.

**Testing:** after changing `AT+DATAUP` or `AT+VIBE`, press the button (1–3 s) for an immediate uplink and inspect its length against the limit. The default interval is 20 minutes, so waiting for the schedule is slow.

### Alarm mode on FPort 10

The IVS-LN raises alarms without waiting for the periodic schedule. When alarm mode is enabled and a measured value crosses a configured threshold, the node switches to an alarm cadence: the manual states alarms "are reported once every minute and uploaded via **FPORT=10**", and continues until "the monitored value falls within the configured threshold or a manual alarm cooldown period is set".

**The payload is the FPort 2 layout.** Dragino documents the FPort 10 alarm payload with the same table as sensor data — Battery (2), Sampling Times (1), Sampling Parameters (1), Temperature (2), X/Y/Z Velocity (6), Displacement (6), Acceleration (6), Frequency (12) — using the example configuration `AT+VIBE=15,1,2000` with `AT+ALARM=1,15,0,5,0,200,0,5,0,10`. The same decoder therefore works on both ports if it branches on FPort only to label the record.

**Example alarm values from the manual** (the screenshot's decoded fields):

| Channel             | X      | Y      | Z      |
| ------------------- | ------ | ------ | ------ |
| Velocity (mm/s)     | 30.4   | 31.4   | 50.0   |
| Displacement (µm)   | 692.9  | 1168.3 | 3250.1 |
| Acceleration (m/s²) | 7.1    | 10.7   | 11.8   |
| Frequency (Hz)      | 73.087 | 41.487 | 24.454 |

**Operational behaviour to design for.**

* **One alarm per minute is a lot of airtime.** If the condition persists for an hour that is 60 uplinks on FPort 10. Use the cooldown (`AT+CLRALARM`) and/or a server-side rule that acknowledges and suppresses.
* **During an alarm, sensor data is uploaded immediately after each reading** — Dragino explains this is "to prevent conflicts between the need to split data into multiple packets for multiple uploads and the 1-minute alarm interval". Expect normal FPort 2 traffic to become more frequent while an alarm is active.
* **Cancelling an alarm starts a cooldown.** "While an alarm is active, you can send a command to cancel it; once canceled, no further alarms will be triggered during the cooldown period. All communication during this time uses normal packet transmission (FPORT=2)."
* **When the cooling period ends, the flag in the AT command automatically resets to 0.**

### Alarm thresholds, mask semantics and cooldown: AT+ALARM and AT+CLRALARM

**`AT+ALARM=<enable>,<mask>,<thresholds...>`** — enable = 1 to arm, 0 to disarm; mask = the same bit weights as `AT+VIBE`; thresholds are listed "in ascending order of mask bits: velocity, displacement, acceleration, frequency", each as a **low, high pair** in that channel's units.

| Example                     | Downlink                           | What it sets                                   |
| --------------------------- | ---------------------------------- | ---------------------------------------------- |
| `AT+ALARM=1,1,28,56`        | `B1 01 01 00 1C 00 38`             | Velocity only: lower 28 mm/s, upper 56 mm/s    |
| `AT+ALARM=1,3,28,56,10,100` | `B1 01 03 00 1C 00 38 00 0A 00 64` | Velocity 28/56 mm/s and displacement 10/100 µm |
| `AT+ALARM=0,0`              | `B1 00 00`                         | Disable alarms                                 |

**Reading the downlink.** After `0xB1` and the enable byte comes the mask, then one **16-bit big-endian** value per threshold with no decimal scaling: `00 1C` = 28, `00 38` = 56, `00 0A` = 10, `00 64` = 100. The manual's descriptive sentence next to the second example ("vibration velocity: 286, vibration displacement: 1000") is a typo for 28–56 and 10–100, as the hex proves.

**Unit trap.** The uplink reports velocity in **0.1 mm/s** steps and displacement in **0.1 µm** steps, but the alarm thresholds in the examples are plain integers (28, 56 = mm/s). Whether the threshold is compared against the scaled or the raw value is not stated explicitly; set a test threshold you can cross deliberately and watch an FPort 10 alarm before trusting it. For displacement, the example's 10–100 presumably means µm.

**`AT+CLRALARM=<flag>,<cooldown_min>`** — clears the current alarm and sets a cooldown. Flag 1 enables the cooling function; the cooldown range is printed "15535, unit: min", i.e. **1 to 5535 minutes**.

| Example            | Downlink      | Effect                                              |
| ------------------ | ------------- | --------------------------------------------------- |
| `AT+CLRALARM=1,30` | `B2 01 00 1E` | Cancel the active alarm and hold off for 30 minutes |

Downlink format: `0xB2` + flag + 16-bit minutes (`00 1E` = 30). When the cooldown expires, the flag resets to 0 automatically. A server-side automation that sends `B2 01 00 1E` when an operator acknowledges an alarm gives you a one-command mute with a deterministic expiry.

### Device status on FPort 5 and the 0x26 01 downlink

Sending the two-byte downlink **`0x26 01`** asks the node to report its configuration; it answers on **FPort 5**.

| Bytes | Field            | Notes                                                       |
| ----- | ---------------- | ----------------------------------------------------------- |
| 1     | Sensor model     | **`0x51` for the IVS-LN**                                   |
| 2     | Firmware version | `0x0100` = v1.0.0                                           |
| 1     | Frequency band   | See table below                                             |
| 1     | Sub-band         | AU915/US915: 0x00–0x08; CN470: 0x0B–0x0C; other bands: 0x00 |
| 2     | Battery          | Millivolts; `0x0B45` = 2885 mV, `0x0B49` = 2889 mV          |

**Band byte values:**

| Value  | Band  | Value  | Band    |
| ------ | ----- | ------ | ------- |
| `0x01` | EU868 | `0x08` | AS923-1 |
| `0x02` | US915 | `0x09` | AS923-2 |
| `0x03` | IN865 | `0x0A` | AS923-3 |
| `0x04` | AU915 | `0x0B` | CN470   |
| `0x05` | KZ865 | `0x0C` | EU433   |
| `0x06` | RU864 | `0x0D` | KR920   |
| `0x07` | AS923 | `0x0E` | MA869   |

**Why the status uplink matters.**

* **Firmware audit.** A fleet's firmware version is otherwise invisible; the byte lets you spot units still on v1.0.0 before planning an OTA campaign.
* **Band/sub-band confirmation.** A US915 node that never joins is often on the wrong sub-band; FPort 5 tells you which one it was built for.
* **Battery health.** The two-byte millivolt reading is the backup cell's voltage. Compare successive readings rather than one: a healthy primary cell sits around 2.8–2.9 V, and a falling reading under a stable 12 V supply means the cell is being drained, not charged.

**Decoding in one line.** `model = b[0]`, `fw = (b[1]<<8)|b[2]` rendered as `v1.0.0`, `band = b[3]`, `subband = b[4]`, `mv = (b[5]<<8)|b[6]`. A reported model byte other than `0x51` means the downlink reached a different Dragino device on the same application — check the DevEUI.

### Datalog: store-and-forward, timestamps and FPORT 3 retrieval

The datalog feature is designed so that "IoT Server can get all sampling data from Sensor even if the LoRaWAN network is down". For each sampling, the node stores the reading in flash for later retrieval.

**How it works (§2.5.1).** The IVS-LN waits for an ACK for **every** uplink. When there is no network it marks the record as non-ACK and stores the data; after the network recovers it "will send all messages (10s interval)". Mechanically: the node transmits in confirmed mode, but "won't re-transmit the packet if it doesn't get ACK, it will just mark it as a NONE-ACK message"; the next time an uplink is acknowledged, it takes that as proof of connectivity and replays the backlog.

**Enabling it.** Two settings must be on:

* **`SYNCMOD=1`** (default) — synchronises time over LoRaWAN MAC commands (`DeviceTimeReq`/`DeviceTimeAns`).
* **`PNACKMD=1`** — enables the datalog feature.

After joining, the node sends `DeviceTimeReq` and the server replies with `DeviceTimeAns`. If no reply arrives it falls back to its internal clock and retries at the `AT+SYNCTDC` period, **default 10 days**.

**Server compatibility is the catch.** The header says the network server must support **LoRaWAN 1.0.3 (MAC 1.0.3) or higher**; ChirpStack, TTN v3 and LORIOT support it, but "TTN V3 v2 doesn't support" it — and "will through away uplink packet with this command, so user will lose the packet with time request for TTN V3 v2 if SYNCMOD=1". In other words, on an old TTN stack leave `SYNCMOD=0` or you will lose packets.

**Timestamps** are **Unix time** (seconds since 1970-01-01 UTC). Dragino links epochconverter.com and includes a screenshot of a conversion; the worked example below uses a timestamp of `0x6A3DF4AA`.

**Retrieval payload format (§2.5.5, FPort 3):**

| Bytes    | Value                       |
| -------- | --------------------------- |
| 4        | Unix timestamp              |
| 1        | Payload length              |
| variable | Data returned by the sensor |

So each retrieved record is a **timestamped copy of the FPort 2 payload**: after the 4-byte time and 1-byte length comes the same Battery / count / parameters / Temperature / velocity / displacement / acceleration / frequency structure.

### Datalog polling: the 0x31 downlink and a worked record decode

You do not have to wait for the replay. §2.5.4 lets the server pull a time window:

| Bytes | Field           | Notes                    |
| ----- | --------------- | ------------------------ |
| 1     | `0x31`          | Poll command             |
| 4     | Start timestamp | Unix time, big-endian    |
| 4     | End timestamp   | Unix time, big-endian    |
| 1     | Uplink interval | Seconds, range **5–255** |

**Manual example:** `31 6A3DF364 6A3DF4CC 05` polls the records between 2026-06-26 03:35:00 and 03:41:00 UTC, sending one packet every 5 seconds. (The manual's next line mentions "RS485-LB" — a copy-paste from Dragino's RS485-LB page; the timestamps are the ones to copy.)

**Worked datalog uplink (FPort 3)** from the manual:

```
6A 3D F4 AA | 24 | 0C DE 01 0F 01 17 01 41 01 06 01 F4 16 AB 1F EC
3A E2 00 5C 00 5D 00 43 42 63 2B BD 42 2C E1 A3 41 CB 4E D5
```

| Field              | Bytes                                  | Decode                                          |
| ------------------ | -------------------------------------- | ----------------------------------------------- |
| Unix time          | `6A 3D F4 AA`                          | 1782445226 → 2026-06-26 03:35:00 UTC            |
| Length             | `24`                                   | 36 bytes follow                                 |
| Battery            | `0C DE`                                | 3294 mV                                         |
| Samples            | `01`                                   | 1                                               |
| Parameters         | `0F`                                   | velocity, displacement, acceleration, frequency |
| Temperature        | `01 20`                                | 28.8 °C                                         |
| Velocity X/Y/Z     | `00 5C 00 5D 00 43`                    | 9.2 / 9.3 / 6.7 mm/s                            |
| Displacement X/Y/Z | `42 63 2B BD 42 2C E1 A3 41 CB 4E D5`… | see note                                        |

**The frequency block in this example** decodes from the last 12 bytes `42 63 2B BD`, `42 2C E1 A3`, `41 CB 4E D5` to **56.793 Hz, 43.220 Hz, 25.413 Hz** (IEEE-754 big-endian). The prose summary printed next to the record on the wiki lists different velocity and temperature figures, so it appears to come from a second example record: **trust the byte offsets, not the example summary** — timestamp 4, length 1, then the FPort 2 layout starting at the battery field.

### AT command reference: the IVS-LN-specific set

All three configuration transports (BLE, UART, downlink) reach the same command set. The general Dragino command family (DLWS-005 stack: `AT+ADR`, `AT+DR`, `AT+FCNT`, `AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`, `AT+PNACKMD`, `AT+SYNCMOD`, `AT+SYNCTDC`, `AT+CHS`, `AT+RXWIN2` and friends) is documented on Dragino's "AT Commands Downlink" page and behaves the same on every DLWS-005 node.

**Commands specific to the IVS-LN (§3.3):**

| AT command                         | Downlink                             | Purpose                                                                                                                                        |
| ---------------------------------- | ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `AT+TDC=<ms>`                      | `01` + 3 B (seconds)                 | Transmit interval. `AT+TDC=60000` → 60 s; `0100003C` → 60 s; `0100001E` → 30 s. Default 20 minutes, shown as `30000` in the `AT+TDC=?` example |
| `0x26 01`                          | `26 01`                              | Get device status → answer on FPort 5                                                                                                          |
| `AT+VIBE=<mask>,<MC>,<ST>`         | `B0` + mask + MC + 2 B interval      | Sampling items, sample count, sampling interval                                                                                                |
| `AT+ALARM=<en>,<mask>,<lo>,<hi>,…` | `B1` + en + mask + 2 B per threshold | Arm alarm thresholds                                                                                                                           |
| `AT+CLRALARM=<flag>,<min>`         | `B2` + flag + 2 B minutes            | Cancel alarm / set cooldown                                                                                                                    |
| `AT+5VT=<ms>`                      | `07` + 2 B ms                        | 5 V output duration before sampling (external sensor supply)                                                                                   |
| \`AT+DATAUP=<0                     | 1>\`                                 | `AD` + 1 B                                                                                                                                     |
| `AT+PDTA=<start>,<stop>`           | —                                    | Print flash pages from start to stop (max 416 pages)                                                                                           |
| `AT+PLDTA=<n>`                     | —                                    | Print the last _n_ data entries                                                                                                                |
| `AT+CLRDTA`                        | `A3 01`                              | Clear the flash datalog                                                                                                                        |

**`AT+5VT` in detail.** Before each sampling the node enables the 5 V output, keeps it on for the configured duration, reads the sensor, then switches it off. `AT+5VT=?` returns `0 (default) OK`; `AT+5VT=1000` closes it after 1000 ms; downlink `070000` = `AT+5VT=0`, `0701F4` = `AT+5VT=500`. The IVS-LN's vibration probe is an internal RS485 device, so this command is primarily there for consistency across the DLWS-005 family.

**Reading the flash manually.** `AT+PDTA=1,1` prints page 1 with its hex dump; `AT+PLDTA=10` prints the last 10 entries; `AT+CLRDTA` returns "Clear all stored sensor data OK". These are console/BLE diagnostics — there is no downlink for `AT+PDTA` or `AT+PLDTA`, so use the `0x31` poll for remote retrieval.

### Payload decoder setup in TTN and the decoded field names

① **Where the decoder lives:** Dragino points to the official decoder folder at `https://github.com/dragino/dragino-end-node-decoder/tree/main/IVS-LB`. Note the folder name: it is **`IVS-LB`**, not `IVS-LN`. The two product names share the decoder; do not waste time looking for an `IVS-LN` folder.

**Setting it up in TTN v3:**

1. Open your application → **End devices** → your IVS-LN → **Payload formatters**.
2. Set **Formatter type** to **Custom JavaScript**.
3. Paste the decoder from `IVS-LB` (`decoder.js`) and save.
4. Trigger an uplink — press the button for 1–3 s — and open **Live data**. You should see a decoded object next to the raw bytes.

**What the decoder returns.** Dragino's screenshots show named fields for battery, sample count, sampling parameters, temperature and the X/Y/Z triples for velocity, displacement, acceleration and frequency; the screenshots for §2.4 show the formatter editor with the decoder pasted and the resulting decoded uplink (see the FPort 2 decode figures above and the alarm screenshot in the alarm section).

**Points to check in the stock decoder:**

* **Frequency.** The three floats must be read with `readFloatBE`-style handling; if the decoded frequency looks like `1091882651` you have the raw integer, not the float.
* **Temperature.** Negative values must be handled with the two's-complement rule; a reading of 6534.3 °C is 65343 ÷ 10 without the sign conversion.
* **FPort.** The decoder is written for the FPort 2 layout. If your application shows FPort 10 (alarm) and FPort 3 (datalog) records as undecoded, add a branch: FPort 10 has the same layout; FPort 3 needs the 5-byte timestamp/length prefix stripped first.
* **Sample count > 1.** Confirm the decoder loops over `Sampling Times` groups; a single-record decoder will only decode the first.

**Alternative servers.** ChirpStack has its own codec tab (JavaScript) that takes the same function body; LORIOT and Datacake accept a JavaScript decoder in the same way. Whatever the platform, test with the `AT+VIBE=15,1,2000` default because it is the configuration Dragino's examples and decoder were written against.

### Retailer listing versus the official manual

The workbook records one EU retailer listing for the IVS-LN (prices as of **18 December 2026**):

| Retailer | SKU            | Price incl. VAT | Price excl. VAT |
| -------- | -------------- | --------------- | --------------- |
| Antratek | `IVS-LN-EU868` | **€177.31**     | **€149.00**     |

IoT-Shop and EXP-Tech do not list the IVS-LN in the comparison file. The workbook's own note on this row is "Single listing / match not confirmed".

**Checks worth doing before ordering.**

* **Match the manual's part number.** Dragino's order code is `IVS-LN-EU868` in the `IVS-LN-XX` pattern, so the Antratek SKU matches. Confirm the probe is included in the shipment: the manual's packing list says "IVS-LN LoRaWAN Industrial Vibration Sensor", and the product photo shows the probe on a cable — but a distributor can split a kit.
* **Check the frequency range of the fitted probe** (10–1600 Hz or 10–5000 Hz). Neither the SKU nor the workbook row says which. If your machine's fault frequencies need the wider range, ask.
* **Check the power supply for your destination.** The manual says the device ships with a 12 V DC supply, but the plug type is not documented. For a German or Dutch site, confirm the adapter is EU-plugged.
* **Budget for the mounting.** The probe needs an M5 tapped hole or a clean magnetic surface; no mounting bracket, stud or adhesive pad is in the packing list.
* **Compare with the battery-only options.** If the target machine has no mains, the IVS-LN is the wrong product; Dragino's battery vibration/tilt sensors are the alternative.

**Price sanity.** At €149 excl. VAT this sits above the usual Dragino sensor-node range but well below a cabled vibration-monitoring channel with an industrial PLC card. For a single pump, the total cost of ownership depends on whether the 12 V supply is already at the point of measurement.

### Commissioning checklist and acceptance testing

A repeatable sequence for a first article, built from the documented behaviour. All checks are readings from the server or the LED — nothing here has been performed on hardware for this article.

**Before power.**

1. Photograph the label: DevEUI, AppEUI/JoinEUI, AppKey, serial number, QR code.
2. Record the probe serial, mounting orientation (which axis is which) and the machine tag.
3. Confirm the probe is screwed into its M5 thread or firmly on its magnet, and that the cable is clamped.

**Power and join.**

4. Connect the 5–12 V supply (the supplied 12 V adapter). Confirm the LED: pressing the button >3 s should give green fast blink 5×, then a solid green for 5 s after a successful join.
5. Register the device in TTN with LoRaWAN 1.0.3 and the matching band; check **Live data** for a join-accept and the first FPort 2 uplink.

**Configuration.**

6. Over BLE (button press 1–3 s, connect within 60 s) or by downlink, set `AT+ADR=1` and confirm the transmit interval with `AT+TDC=?`.
7. Set `AT+VIBE` for your sampling plan (start with `AT+VIBE=15,1,2000` to match the documentation).
8. Send the `0x26 01` downlink and check the FPort 5 reply reports model `0x51`, the expected band and sub-band, and a plausible battery millivoltage.

**Acceptance numbers.**

| Check                  | Pass criterion                                                                     |
| ---------------------- | ---------------------------------------------------------------------------------- |
| Join                   | Join-accept within 10 minutes of activation; LED solid green 5 s                   |
| FPort 2 payload length | 34 bytes for `AT+VIBE=15,1,2000`                                                   |
| Decoded temperature    | Within a few °C of an infrared thermometer on the probe body                       |
| Velocity/acceleration  | Steady, plausible values on a stopped machine (near zero) and a running machine    |
| Frequency              | A plausible shaft or blade-pass frequency, not a raw integer                       |
| Status FPort 5         | Model `0x51`, band code matches the order suffix                                   |
| Alarm                  | A threshold crossed deliberately produces an FPort 10 uplink within about a minute |

### Troubleshooting

| Symptom                                          | Likely cause                                                                                         | Fix                                                                                                                                                        |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LED does not light when the button is pressed    | The device is busy sampling or transmitting; or it is in deep sleep                                  | Wait up to a minute (§6.1); if it still does nothing, press the button 5× (red solid 5 s = deep sleep toggle) and try again                                |
| Device does not join                             | Wrong band or sub-band in the network server; keys mistyped; antenna not fitted; no gateway coverage | Re-check the label keys, the band matching the `-XX` suffix, the US915/AU915 sub-band; fit the antenna; confirm gateway uplinks; press >3 s to re-activate |
| Joins then no FPort 2 uplink                     | Uplink interval default is 20 minutes                                                                | Press 1–3 s for an immediate uplink, or shorten `AT+TDC`                                                                                                   |
| Payload longer than the network server accepts   | `AT+VIBE` with several samples at 4 items; US915/AU915 DR0 limits                                    | Set `AT+ADR=1`, reduce the item mask or sample count, or use `AT+DATAUP=1` (no stock decoder)                                                              |
| FPort 2 decoded frequency is a huge integer      | Decoder read the 12 bytes as uint rather than IEEE-754 float                                         | Use `readFloatBE`; verify with `4111BAAB` = 9.108 Hz                                                                                                       |
| Temperature reads 6500 °C or similar             | Negative values not converted from two's complement                                                  | Apply `(raw − 65536)/10` when the high bit is set                                                                                                          |
| No alarm on FPort 10                             | Alarm mask includes an item not enabled in `AT+VIBE`; alarm disabled; threshold never crossed        | Align the `AT+ALARM` mask with `AT+VIBE`; re-arm with enable=1; check threshold units                                                                      |
| Alarm repeats every minute and drains the budget | Alarm remains active while the threshold is exceeded                                                 | Send `AT+CLRALARM=1,30` (`B2 01 00 1E`) to cancel and cool down                                                                                            |
| No datalog replay after an outage                | `PNACKMD=0`; `SYNCMOD=1` on a network server without 1.0.3 MAC (TTN v3 v2)                           | Set `PNACKMD=1`; on old TTN v2 set `SYNCMOD=0`; poll the window with `0x31`                                                                                |
| Readings near zero on a running machine          | Probe on a flexible cover, weak magnet, or wrong axis orientation                                    | Move the probe to a solid, flat surface near the bearing; check the mapped axis                                                                            |

### Downloads and technical documents

| Resource                          | Link                                                                                                                                       | Purpose                                                                    |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| IVS-LN documentation page         | [wiki.dragino.com/docs/LoRaWAN-End-Node/vibration-sensor/ivs-ln/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/vibration-sensor/ivs-ln/) | Manual: specs, payload, AT commands, datalog                               |
| IVS-LB decoder (GitHub)           | [github.com/dragino/dragino-end-node-decoder/tree/main/IVS-LB](https://github.com/dragino/dragino-end-node-decoder/tree/main/IVS-LB)       | Official payload decoder for TTN/ChirpStack                                |
| IVS-LN product page               | [dragino.com — IVS-LN](https://www.dragino.com/products/lorawan-vibration-sensor/item/393-ivs-ln.html)                                     | Datasheet, band list, photos                                               |
| Dragino AT command reference      | [wiki.dragino.com — AT Commands Downlink](https://wiki.dragino.com/docs/LoRaWAN-End-Node/at-commands-downlink/)                            | General DLWS-005 commands (`AT+ADR`, `AT+TDC`, `AT+SYNCTDC`, `AT+PNACKMD`) |
| Dragino OTA firmware update guide | [wiki.dragino.com — Firmware OTA Update](https://wiki.dragino.com/docs/LoRaWAN-End-Node/firmware-ota-update/)                              | Updating the node over the air                                             |
| Epoch converter                   | [epochconverter.com](https://www.epochconverter.com/)                                                                                      | Converting datalog Unix timestamps                                         |
| Dragino support                   | [support@dragino.cc](mailto:support@dragino.cc)                                                                                            | Weekday support, 09:00–18:00 GMT+8                                         |

**Not published on the page as reviewed (26 December 2026):** device dimensions and weights (§8 blank), the battery model and replacement procedure (§4 "To be updated"), the firmware changelog text (§2.7 "Firmware Change Log" is a heading with no entries), and a download URL for the firmware image.

**A note on the decoder folder.** Dragino's own §2.4 link is to the `IVS-LB` folder. Read the decoder source before trusting its field names: it is the authoritative statement of offsets, scaling and the float decoding for the FPort 2 layout, and it is short enough to audit in a few minutes.

### Frequently asked questions

**Is the IVS-LN battery powered or mains powered?** Mains — 5–12 V DC into the external connector, with the 12 V adapter supplied. The 1000 mAh cell is a backup.

**What is the default uplink interval?** §2.1 says the default is 20 minutes. The `AT+TDC=?` example in §3.3.1 returns 30000 ms. Check yours with `AT+TDC=?` rather than assuming.

**Does the IVS-LN output an FFT spectrum?** No. It outputs RMS velocity, displacement, acceleration, a dominant frequency per axis, and temperature — the quantities ISO 20816-1 evaluates.

**Which port carries what?** FPort 2 = periodic sensor data; FPort 10 = alarm data (same layout); FPort 5 = device status (after `0x26 01`); FPort 3 = datalog records (4-byte timestamp + 1-byte length + the FPort 2 layout).

**How do I read the frequency field?** As three big-endian IEEE-754 floats. `41 11 BA AB` = 9.108 Hz. In JS, `Buffer.from(hex,'hex').readFloatBE(0)`.

**Why did my payload get shorter when I increased the sample count?** Because it did not fit. With ADR on, the node drops the earliest sample groups until the payload fits the chosen data rate, and the sample count byte tells you how many survived.

**How do I silence an alarm?** Send `AT+CLRALARM=1,<minutes>`, e.g. `AT+CLRALARM=1,30` or downlink `B2 01 00 1E`. The flag resets when the cooldown ends.

**Why is the LED not responding?** The FAQ answer: the device is sampling; normal operation resumes when sampling and transmission finish.

### References and validation

**Sources read on 26 December 2026:** the Dragino documentation page `https://wiki.dragino.com/docs/LoRaWAN-End-Node/vibration-sensor/ivs-ln/` (sections 1–9, including the payload tables, AT command tables and the datalog examples), and the Dragino product page `https://www.dragino.com/products/lorawan-vibration-sensor/item/393-ivs-ln.html`. Retailer prices: OpenELAB's RAK/Dragino retailer comparison workbook, Antratek column, as of 18 December 2026.

**What was validated here:** payload offsets, scaling examples and float conversions were re-computed from the hex values printed in the manual; the ISO 20816-1 zone boundaries were read from the manual's embedded table image; downlink bytes were checked against the AT examples.

**Conflicts and gaps found in the official manual, flagged for the reader:**

1. **Default transmit interval.** §2.1 says "default uplink interval 20 minutes"; §3.3.1's `AT+TDC=?` example returns `30000` ms (30 s). Read the actual value from the device.
2. **Sample count and sampling interval ranges.** Printed as "155" and "100ms0,000ms"; context (examples use 1–3 samples, 1000–2000 ms, 16-bit ms field) reads them as 1–55 samples and 100–10 000 ms.
3. **Alarm example sentence.** "vibration velocity: 286, vibration displacement: 1000" contradicts the command (`28,56,10,100`) and the hex (`00 1C 00 38 00 0A 00 64`). Use 28/56 mm/s and 10/100 µm.
4. **Alarm cooldown range.** Printed "15535" — reads as 1–5535 minutes.
5. **Datalog example inconsistency.** The hex record and the prose summary printed beside it decode to different values (see the datalog section). Trust byte offsets.
6. **§2.7 Firmware Change Log is empty**, §4 Battery is "To be updated", §8 dimensions/weights blank, and the frequency range is listed as two alternatives (10–1600 Hz or 10–5000 Hz) with no order suffix to distinguish them.

**Disclaimer.** No hardware testing was performed; values were transcribed from the official documentation and should be confirmed against the current Dragino manual before procurement or deployment.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino LHT52 temperature and humidity node](dragino-lht52-temperature-humidity-sensor.md) · [Dragino S31/S31B LoRaWAN sensor](dragino-s31-s31b-temperature-humidity-sensor.md) · [Dragino LWL04 liquid level sensor](dragino-lwl04-water-leak-sensor.md) · [Dragino LSN50v2 sensor node](dragino-lsn50v2-sensor-node.md) · [AIoT documentation overview](../aiot-wiki-home-page.md) · [OpenELAB Wiki home](../../)
