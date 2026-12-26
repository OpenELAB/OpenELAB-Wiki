---
description: >-
  Milesight TS301 and TS302 TS30x LoRaWAN temperature sensor guide: PT100,
  DS18B20, TH and magnet switch probes, IP65, 2 x 4000 mAh ER18505,
  10,000-record storage, CSV/PDF export, payload decoding, hist
keywords:
  - Milesight TS30x
  - Milesight TS301
  - Milesight TS302
  - TS301 temperature sensor
  - TS302 temperature sensor
  - TS30x payload
  - TS30x user guide
  - TS30x datasheet
  - TS30x probes
  - SP11 PT100 probe
  - SP13 TH probe
  - SS21 magnet switch
  - TS30x history data
  - TS30x downlink commands
  - TS30x D2D
  - TS30x battery life
  - EN12830 temperature sensor
  - cold chain temperature sensor
  - FPort 85
  - Milesight temperature sensor
---

# Milesight TS301 and TS302 (TS30x) LoRaWAN Temperature Sensor: Probes, Payload and Downlinks

{% hint style="info" %}
**The Milesight TS30x is a LoRaWAN temperature/humidity probe sensor in two variants: TS301 (one 5-pin M12 connector) and TS302 (two connectors, but only one magnet switch). Probes are PT100, DS18B20, TH and SS21 magnet switch; the transceiver is IP65, runs −30…70 °C from 2 × 4000 mAh ER18505 Li-SOCl₂, logs 10,000 records and adds FUOTA and Milesight D2D in firmware V2.0. Accuracy is probe-specific, up to ±0.2 °C and ±2 % RH.**
{% endhint %}

### What the TS30x is — and what it is not

The Milesight **TS30x** is a LoRaWAN temperature and humidity probe sensor with a local segment LCD, a replaceable M12 probe, 10,000-record internal storage and NFC configuration. It is sold as two hardware variants that share one user guide and one datasheet:

* **TS301** — one 5-pin M12 A-coded male connector, for a single temperature/TH probe **or** one magnet switch.
* **TS302** — two 5-pin M12 A-coded male connectors, for two temperature/TH probes **or** one temperature/TH probe plus one magnet switch.

The probes are ordered separately and are not in the box. The validated probe families are **PT100** (five mechanical variants), **DS18B20** digital temperature, **TH** (temperature and humidity) and the **SS21 magnet switch**. The transceiver is IP65; each probe carries its own ingress rating — IP67 for most, IP30 for the 500 °C high-temperature probe. The instrument is aimed at cold chain, food processing, pharmaceutical storage and similar traceability work: the datasheet cites **EN12830**, HACCP record-keeping and the PDF export path used for audit documentation.

![Milesight TS30x temperature sensor](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ts30x/part2/sharp-lcd-display.png)

_The TS30x transceiver with its segment LCD. The probe is detachable, which is what makes the same transmitter usable with a freezer probe, a pipe baffle probe or a magnet switch. Image: Milesight product page._

![TS30x IP65 enclosure](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ts30x/part2/rugged-ip65-protection.png)

_The IP65 enclosure with dust plug. The rating applies to the closed housing and its gaskets, not to an open battery door or an unplugged Type-C port. Image: Milesight product page._

**What it is not.**

* **Not a single fixed sensor.** Accuracy, range and even measurement principle belong to the probe you attach. A TS301 with a DS18B20 and a TS301 with a Class A PT100 send the same payload types but do not have the same uncertainty. Buy the probe for the environment, not only the transmitter.
* **Not a logger that can live in the oven.** A probe may be rated to 125 °C, 500 °C or as low as −200 °C, but the **transceiver** is rated −30…70 °C and 0…95 % RH non-condensing. Only the probe and its cable enter the extreme zone; the housing stays in ambient space.
* **Not a two-magnet-switch device.** The TS302 has two connectors, but the datasheet footnote states that **TS302 does not support connecting both magnet switch sensors**. Two connectors means two temperature/TH probes, or one probe plus one magnet switch.
* **Not a wireless-only device.** An internal USB Type-C port is documented in both manuals, but the two descriptions differ: the datasheet lists “1 × Type-C Port for Power Supply” and “2 × 4000 mAh ER18505 Li-SOCl₂ batteries or Type-C USB (5 V/1 A)”, while the user guide's hardware table says Type-C is **used for data export** and describes encrypted PDF export over that port. Neither document offers Type-C as a configuration interface — configuration is NFC or downlink.
* **Not a D2D replacement for LoRaWAN.** D2D is an optional short-range control path. The LoRaWAN uplink stays on unless you deliberately disable it in the D2D settings.
* **Not a safety-rated instrument.** EN12830 suits temperature recording for cold chain; it is not a SIL rating for lethal temperatures, explosive atmospheres, medical device control or sterile barriers.
* **Not calibrated out of the box.** The datasheet recommends **annual calibration** for the DS18B20 and TH probes and quotes drift figures. PT100 Class A or Class B is an accuracy class, not a calibration certificate.
* **Not self-validating anti-tamper compliance.** The features list refers to “21 CFR Part 11B electronic record” authenticity and to encrypted, non-editable PDF output. The US regulation is 21 CFR Part 11, electronic records and signatures are a system-level property, and the PDF export itself is marked **under development, expected December 2026** in the same datasheet. Do not promise an audit-ready electronic record based on the brochure alone.
* **Not a condensation-proof humidity sensor.** The TH probe measures 0…100 % RH, while the transmitter allows 0…95 % RH non-condensing. High-humidity cold rooms need a probe arrangement and a site evaluation, not just a probe swap.

### Versions, order codes and what is in the box

| Version   | Sensor connectors          | What it can measure                                                                                      | Retailer listing (18 Dec 2026)                                                                             |
| --------- | -------------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **TS301** | 1 × 5-pin M12 A-coded male | one PT100, DS18B20 or TH probe, **or** one SS21 magnet switch                                            | `MIL-TS301-868M` — **€92.70** incl. VAT (listed as “TS301-868 LoRaWAN Single-Channel Temperature Sensor”)  |
| **TS302** | 2 × 5-pin M12 A-coded male | two temperature/TH probes, **or** one temperature/TH probe + one magnet switch (not two magnet switches) | `MIL-TS302-868-V2` — **€104.60** incl. VAT (listed as “TS302-868 LoRaWAN Dual-Channel Temperature Sensor”) |

The retailer's model codes are worth reading closely. The TS301 row is sold as `MIL-TS301-868M` (the “M” suffix does not appear on the datasheet, which just says TS301) and the TS302 row is a `-V2` code, which is consistent with the V2.0 firmware generation described below. Confirm the revision and firmware version in writing when ordering, because the V2.0 feature set is a genuine functional difference and not a cosmetic one.

| Probe (order code)      | Type                             | Measuring range        | Typical accuracy                                                             | Construction                                                                             | Retailer listing (18 Dec 2026)       |
| ----------------------- | -------------------------------- | ---------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------ |
| `SP11-B05-125-200`      | PT100, regular, Class B          | −40…125 °C             | ±0.5 °C (−40…40 °C); ±1 °C (40…125 °C)                                       | 304 stainless straight tube Ø4 × 50 mm, IP67; 2 m PVC cable, −30…105 °C                  | `MIL-SP11-B05-125-200` — **€10.59**  |
| `SP11-AF10-125-150`     | PT100, food, Class A             | −40…125 °C             | ±0.4 °C                                                                      | 316 food-grade stainless needle Ø4 × 100 mm, IP67; 1.5 m food-grade silicone, −60…250 °C | `MIL-SP11-AF10-125-150` — **€21.30** |
| `SP11-A03-050-150`      | PT100, low temperature, Class A  | −200…50 °C             | ±0.5 °C (−175…50 °C); ±0.6 °C (−200…−175 °C)                                 | 304 stainless straight tube Ø4 × 30 mm, IP67; 1.5 m PTFE/Teflon, −200…290 °C             | confirm SKU with seller              |
| `SP11-A05-500-150`      | PT100, high temperature, Class A | −50…500 °C             | ±0.4 °C (−50…125 °C); ±1.2 °C (125…500 °C)                                   | 304 stainless straight tube Ø4 × 30 mm, **IP30**; 1.5 m fibreglass, −50…500 °C           | `MIL-SP11-A05-500-150` — **€26.06**  |
| `SP11-A09-085-200-B046` | PT100, pipe baffle, Class A      | −20…85 °C              | ±0.4 °C                                                                      | 304 stainless tube with baffle Ø4.8 × 90 mm, IP67; 2 m PVC; baffle 46 × 14 mm            | confirm SKU with seller              |
| `SP12-125-150`          | DS18B20 digital                  | −40…125 °C             | ±0.5 °C (−10…85 °C); ±2 °C (−40…−10 °C and 85…125 °C)                        | 316 stainless straight tube Ø6 × 50 mm, IP67; 1.5 m PVC                                  | confirm SKU with seller              |
| `SP13-125-150`          | TH (temperature + humidity)      | −40…125 °C; 0…100 % RH | ±0.3 °C (−40…0 °C), ±0.2 °C (0…60 °C), ±0.5 °C (60…125 °C); RH ±2 % at 25 °C | 304 stainless straight tube Ø6 × 50 mm, IP67; 1.5 m PVC                                  | confirm SKU with seller              |
| `SS21-PN03-150`         | Magnet switch (door/window)      | 20–30 mm actuation     | —                                                                            | two magnets, each 31 × 14 × 7.5 mm; 1.5 m cable; wall screw or 3M tape                   | `MIL-SS21-PN03-150` — **€12.97**     |

| Item                           | Detail                                                                                                                                                                                                                                                                           |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Packing list                   | 1 × TS30x device, 2 × mounting kits, 2 × screw caps, 1 × quick start guide, 1 × warranty card; probe or magnet switch ordered separately                                                                                                                                         |
| Accessories in the manual      | 1 × Type-C cable (1.2 m) & power adapter; 1 × AC/DC-DC power converter kit; glass-bead thermal buffer bottle                                                                                                                                                                     |
| Firmware revisions             | **V1.0** (23 October 2023) initial release; **V2.0** (5 January 2026) adds TH and DS18B20 probes, FUOTA, Milesight D2D data transmission and controller, button collection/report, magnet-switch alarm delay, time zone and DST configuration, and configuration-query downlinks |
| Device dimensions / mass       | 109.35 × 75 × 29 mm; 175 g (TS301), 185 g (TS302)                                                                                                                                                                                                                                |
| Operating environment (device) | −30…+70 °C; 0…95 % RH non-condensing; IP65                                                                                                                                                                                                                                       |
| Battery                        | 2 × 4000 mAh ER18505 Li-SOCl₂, replaceable; 5 V/1 A Type-C also listed                                                                                                                                                                                                           |
| Local interface                | Segment LCD, 1 × external power button, 1 × internal reset button, 1 × internal status LED, NFC, USB Type-C                                                                                                                                                                      |
| Radio                          | LoRaWAN 1.0.2/1.0.3, OTAA/ABP, Class A (fixed), FPort 85, AppEUI `24E124C0002A0001`                                                                                                                                                                                              |
| Bands                          | CN470, IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4                                                                                                                                                                                                                   |
| Transmit power / sensitivity   | 16 dBm at 868 MHz, 22 dBm at 915 MHz, 19 dBm at 470 MHz; −137 dBm @ 300 bps; internal antenna                                                                                                                                                                                    |
| Approvals                      | CE, FCC, EN12830; RoHS                                                                                                                                                                                                                                                           |

Choosing a probe is the main engineering decision in a TS30x project:

* **Cold rooms and freezers (−25…−40 °C).** The DS18B20's ±2 °C accuracy below −10 °C is poor for a tight cold-chain window. Use a PT100 (Class A or B) and, for air temperature, the glass-bead thermal buffer bottle so the probe follows the air rather than the door-open transient.
* **Ultra-low-temperature work (−80 °C, dry ice, LN₂ vapour).** Only `SP11-A03-050-150` reaches −200 °C, with ±0.6 °C at the cold end and a PTFE cable. Nothing else in the probe list is suitable.
* **Hot processes (ovens, steam lines, oil baths).** `SP11-A05-500-150` reaches 500 °C but is **IP30** with a fibreglass cable — it is not a wash-down probe. The transmitter must still sit outside the hot zone, and the cable entry must be planned.
* **Food contact and hygiene.** The `SP11-AF10-125-150` needle is 316 food-grade stainless with a silicone cable rated to 250 °C and is designed for **insertion**, for example into product or a thermal simulator.
* **Pipe surface monitoring.** `SP11-A09-085-200-B046` has a baffle and screw mount for a pipe; it reaches 85 °C, so it is for chilled and domestic hot water, not steam.
* **Door/window state.** `SS21-PN03-150` gives a binary open/closed record on a spare channel — but only one per TS302, and only when a temperature probe is not using that channel.

### Hardware tour

The hardware overview in the user guide lists eight items: the **NFC area**, **mounting holes**, **power button**, **Type-C USB**, **batteries**, **LCD display**, **LED indicator** and the **sensor channel** connector(s).

**Buttons.** The external power button has three documented behaviours: a long press of more than 3 s powers the device on or off; a quick single press refreshes the latest temperature (and humidity) on the LCD; a quick double press switches the channel shown on the display, **TS302 dual temperature/humidity version only**. The V2.0 revision adds button-triggered data collection and reporting as a configurable feature, and `f9 69` can lock the button functions (lock power-off, lock collect and report, or both). A separate **reset button** held for more than 10 s restores factory defaults and makes the LED blink quickly.

**Screen.** The segment LCD only illuminates when a temperature sensor is connected. It stays off when no probe is fitted, or when only the magnet switch is attached. `ff 2d` can disable or enable the screen (`ff` is the default “enable when a temperature sensor is connected”). The screen shows time, threshold-alarm icon, door-opening alarm, battery level, LoRaWAN activation state, temperature and (with a TH probe) humidity.

**Connector.** Every variant uses 5-pin M12 A-coded male connectors: one on the TS301, two on the TS302. The connector is the mechanical and electrical weak point in wash-down or vibrating installations: seat it fully, hand-tighten the coupling and give the cable strain relief so its weight does not hang from the pins.

**USB Type-C.** The user guide describes a plug-and-play export of encrypted, non-editable PDF records over Type-C without a driver, and instructs you to remove the waterproof plug at the bottom of the device before connecting. The datasheet instead calls the Type-C port a **power supply** port (5 V/1 A). Treat both as “documented but unverified”: the PDF export is marked **under development (expected December 2026)**, and leaving the dust plug out compromises the IP65 enclosure.

### Probe ID detection and what the device reports about its probe

When the device detects a probe replacement, it sends a **Probe ID report** on channel/type `ff a0` with nine data bytes. Byte 1 encodes the channel in the low nibble (0 = CH1, 1 = CH2) and the probe type in the high nibble (1 = PT100, 2 = TH, 3 = DS18B20, 4 = magnet switch). Bytes 2–9 are:

| Probe         | Bytes 2–9                    |
| ------------- | ---------------------------- |
| PT100         | `FFFFFFFFFFFFFFFF`           |
| TH            | `00000000` + 4-byte probe ID |
| DS18B20       | 4-byte probe ID              |
| Magnet switch | `FFFFFFFFFFFFFFFF`           |

A probe ID of all `F` means **acquisition failure**. The user guide's worked example is `ff a0 12 00 00 00 00 ac 7c 11 43`, annotated as “CH2 probe: TH sensor, ID ac7c1143”. That annotation does not agree with its own nibble table: `12` has high nibble 1 (PT100) and low nibble 2, whereas “CH2 + TH” would be written `21` under the documented encoding. The `00000000 + ID` payload shape is clearly the TH format, so treat the `12` as a transposed typo in the guide, verify the first byte against your decoder, and do not write an alarm on the nibble until you have seen a live report.

### Installation and mounting

**Wall screw mounting.** Fix wall plugs to a flat surface using the mounting holes, secure the device with screws at **≤ 3 kgf·cm** torque, and optionally cover the screws with the supplied screw caps. The guide asks for the LCD to be vertical, below eye level, so the reading is legible from the floor.

**Magnetic mounting (optional).** Insert the screw through the device into the magnetic nut, then affix the assembly to the flat surface. The same LCD orientation guidance applies.

**Magnet switch installation.** Mount the two magnet parts on a door, window or similar moving element, aligned with the holes facing outward; fix with 3M tape or screws and then check alignment. The valid actuation gap is **20–30 mm**. Do not install magnets on or near iron objects, which will shunt the field and can hold the contact permanently closed.

**Thermal buffer bottle.** A glass-bead bottle is the recommended simulation for a refrigerator or freezer: unplug the stopper in the cap, replace the cap and insert the PT100 probe. The beads give the probe thermal mass so it tracks the air temperature instead of the compressor cycle and a door-open gust. The same idea is called “thermal buffer bottle installation” in the probe table for the contact-type PT100 variants.

**Cable management.** The probe cable rating matters as much as the probe tip:

| Variant                      | Cable                     | Cable temperature   |
| ---------------------------- | ------------------------- | ------------------- |
| PT100 regular (B05)          | 2 m PVC                   | −30…105 °C          |
| PT100 food (AF10)            | 1.5 m food-grade silicone | −60…250 °C          |
| PT100 low temperature (A03)  | 1.5 m Teflon              | −200…290 °C         |
| PT100 high temperature (A05) | 1.5 m fibreglass          | −50…500 °C          |
| PT100 pipe baffle (A09)      | 2 m PVC                   | −20…85 °C           |
| DS18B20 (SP12)               | 1.5 m PVC                 | −40…125 °C          |
| TH (SP13)                    | 1.5 m PVC                 | −40…125 °C          |
| Magnet switch (SS21)         | 1.5 m                     | confirm with seller |

A PVC cable that is dressed through a −35 °C freezer penetration will stiffen, crack and eventually leak. Match the cable to the duty, use a sealed cable gland or penetration, and leave a service loop.

### Battery life and power budget

| Published configuration                                              | EU868 (SF10)     | US915 (SF10)     |
| -------------------------------------------------------------------- | ---------------- | ---------------- |
| TS301 + one temperature/humidity probe                               | over 4 years     | over 3.3 years   |
| TS301 + magnet switch (10 triggers/day)                              | around 7.3 years | around 5.3 years |
| TS302 + temperature/humidity probe + magnet switch (10 triggers/day) | over 3.9 years   | over 3.2 years   |
| TS302 + two temperature/humidity probes                              | over 2.7 years   | over 2.4 years   |

Milesight states these figures come from laboratory tests with the standard supplied battery, and that real life varies with battery brand, environment and probe type. Read the table as a **worst-case SF10 budget**, not a promise: at SF7 in good coverage the same configuration lasts substantially longer, which is why the ADR setting on the network server changes the battery forecast. The relative ordering is the useful part: a TH probe draws more than a magnet-only configuration, and the second probe on a TS302 nearly halves the budget compared with a single probe.

Other drains to budget for: a shorter report interval, confirmed uplinks, frequent alarm re-triggers, retransmission of a long stored backlog after an outage, D2D transmissions, and frequent NFC sessions during commissioning. Retransmission is explicitly documented as increasing uplink traffic and shortening battery life.

Batteries must be **ER18505 Li-SOCl₂** — alkaline cells are not supported. Replace both with fresh cells, respect polarity, and remove the batteries if the device is stored unused for a long period. A Li-SOCl₂ cell has a high internal resistance at low temperature; cold-room designs should budget for the voltage sag during transmission and check the reported battery percentage against a freshly installed pack.

### Commissioning with NFC and ToolBox

The TS30x has no buttons for configuration. Everything is done with the **Milesight ToolBox** app over NFC (Android or iOS), or by downlink command from the network server.

1. **Record the identity.** On the label, note DevEUI, model, hardware and software versions, and the frequency band. The DevEUI is the only globally unique identifier; the AppEUI is shared.
2. **Read the device with ToolBox.** Enable NFC, take off thick cases, hold the phone's NFC antenna over the device's NFC area. The guide's own troubleshooting for a failed read is “move the phone away and reposition it”. Do not write before the identity page matches the label.
3. **Change the password.** The factory ToolBox password is `123456`. Change it during initial configuration and record the new value in the site handover, not in a public document.
4. **Synchronise the time.** On the ToolBox home page, open **Basic Information** and use the time-sync control. This matters because history records and PDF exports are timestamped. With **LoRaWAN 1.0.3** the device also sends `DeviceTimeReq` after joining and then **every 5 days** since the last sync — but a MAC time sync sets the time, **not the time zone**. Set the UTC time zone (`ff bd`, in minutes, or the ToolBox field) and the DST rule (`f9 72`, or the ToolBox DST screen) separately.
5. **Set the network parameters.** Choose OTAA or ABP. For OTAA, enter the Application Key: devices produced **since Q4 2025** default to **DevEUI + DevEUI**; earlier devices use the legacy default `5572404C696E6B4C6F52613230313823`. Choose the same frequency as the gateway; for CN470, US915 and AU915 also enter the enabled channel index list (for example `1,40`, `1-40`, `1-40,60`; blank disables all channels). Default AppEUI `24E124C0002A0001`; application port **85**; LoRaWAN version 1.0.2 or 1.0.3; work mode is **Class A, fixed**. Optionally set Confirmed Mode, ADR, spreading factor, TX power and the RX2 data rate/frequency (the last two must match any D2D peer).
6. **Set D2D if used.** On the D2D page, set the same D2D key as the peer (default `5572404C696E6B4C6F52613230313823`), the RX2 data rate and frequency of the receiver, and which channels are transmitted. Remember the receiving device only accepts D2D data from the **left channel (CH1)**.
7. **Set the device parameters.** Report interval, collect interval, data storage, retransmission, temperature unit, button lock, screen mode, calibration, thresholds, alarm delay, time zone and DST.
8. **Write with NFC, read back, then join.** The write is an NFC transaction — if the phone moves away mid-write the configuration can be partial. Read the settings back after writing. Then let the device join: watch the gateway log and the join-accept on the server, record the first uplinks (a basic-information frame plus the periodic report) and confirm the decoder produces the expected names.
9. **Check a negative path.** Unplug the probe and confirm the device reports the acquisition-failure state rather than stale data; power-cycle and confirm the time and settings survived; query one history record.

### Data storage, export and retransmission

**Local storage.** The device stores up to **10,000 historical records** locally, and continues to store even when the network is deactivated. Use `ff 68 01` (or ToolBox) to enable storage, and `ff 27 01` to clear the stored record.

**CSV export through ToolBox.** Enable Data Storage, then Home → Maintenance → Export, choose a time range and save. **The ToolBox export window is limited to 14 days**, so export a longer record in segments. This is a manual, phone-side operation, not a scheduled download.

**PDF export over USB.** The manual describes plug-and-play export of an **encrypted, non-editable PDF** from the device's USB disk without a driver. Three limits are stated: the device's disk folder can only be used to export that PDF and nothing may be written to it; the PDF cannot be edited (intended for FDA / 21 CFR traceability); and the PDF **stores temperature and humidity only — not door-switch data**. The feature is marked **“Under Development”** in the user guide's heading and the datasheet footnote says it is expected in **December 2026**. Do not design a validated process around it until you have confirmed it on the delivered firmware.

**Data retransmission.** With Data Storage and Data Retransmission enabled, the device resends records lost during an outage, in a different format that includes timestamps. The guide notes four behaviours: retransmission increases uplink traffic and shortens battery life; a reboot or power loss during retransmission causes the whole retransmission dataset to be resent after reconnection; a new disconnection during retransmission means only the latest outage's data is sent on the next reconnection; and the **default retransmission interval is 600 s**, adjustable by `ff 6a`. To use retransmission, the guide also asks for **OTAA with Rejoin Mode enabled** and the number of detection signals set.

### Calibration and alarms

**Calibration.** Calibration is additive: the device adds the calibration value to the measured value and reports and displays the result. Set it in ToolBox (Setting → Calibration, per channel and for temperature or humidity) or with `ff ea`. The command takes 3 data bytes: byte 1 selects the quantity and channel (00 disable CH1 temperature, 80 enable CH1 temperature, 01/81 CH2 temperature, 02/82 CH1 humidity, 03/83 CH2 humidity) and bytes 2–3 are an INT16/10 value in the range **−2000…10000 °C** or **−1000…1000 %RH**. The guide's example is printed as `feea8030f8`, which is missing its leading `f`: the intended frame is `ff ea 80 30 f8`, enabling CH1 temperature calibration with `30 f8` → `f8 30` → −2000/10 = **−200.0 °C** (the guide's prose says “−200 °C”).

**Threshold alarm.** ToolBox and `ff 06` configure an alarm per channel and quantity. Modes are **above**, **below**, **within**, **below or above**, and **shift change**. The collecting interval defaults to 1 minute and must be **less than or equal to** the reporting interval. `Alarm Reporting Times` (default 1) sets how many alarm packets are sent after a trigger, and `Alarm Dismiss Report` (`ff f5`) sends the current value when the reading returns inside the threshold. A new alarm is sent only after the previous one has cleared and the threshold is re-triggered. Note the guide's warning: **when you change the temperature unit, re-configure the thresholds** — the stored thresholds are numbers, not unit-aware.

**Shift alarm.** A shift alarm reports when the **absolute difference between the current value and the last collected value** exceeds the threshold. This is the right tool for a freezer door being left open or a cold chain excursion, where an absolute limit may be set too wide to notice a fast change.

**Magnet contact switch alarm delay.** When enabled, the alarm packet is only reported if the door remains open longer than the configured delay, filtering door-open transients. The command is `f9 9a` with a UINT16 in **seconds**, 4–65535; `0000` disables it. The guide's worked example `f9 9a 3c 00` is annotated “60 min” but `0x003c` is **60 seconds**. Read the field table, not the comment.

**Alarm reporting cadence.** `ff 7e` sets the alarm reporting interval (1–1440 minutes) and the number of reporting times (1–65535). The guide's example `ff 7e 00 0a 00 03 00` means 10 minutes and 3 times.

### Uplink payload reference

The TS30x uses the standard Milesight IPSO-style TSL format: channel (1 byte), type (1 byte), data (N bytes), little-endian, repeated per channel.

**Basic information packet** (sent on join, plus a reset report):

| Item             | Channel | Type | Bytes | Meaning                                             |
| ---------------- | ------- | ---- | ----- | --------------------------------------------------- |
| Power on         | ff      | 0b   | 1     | Device is on                                        |
| Protocol version | ff      | 01   | 1     | e.g. `01` = V1                                      |
| Hardware version | ff      | 09   | 2     | e.g. `03 10` = V3.1                                 |
| Software version | ff      | 0a   | 2     | e.g. `03 01` = V3.1                                 |
| Device type      | ff      | 0f   | 1     | 00 Class A, 01 Class B, 02 Class C, 03 Class C to B |
| Serial number    | ff      | 16   | 8     | 16 digits                                           |
| TSL version      | ff      | ff   | 2     | e.g. `01 00` = V1.0                                 |
| Reset report     | ff      | fe   | 1     | `ff` after a factory reset                          |

Worked example: `ff0bff ff0101 fffeff ff166508f12012660016 ff090200 ff0a0101 ff0f00 ffff0100` → power on, protocol V1, serial `6508f12012660016`, hardware V2.0, software V1.1, Class A, TSL V1.0.

**Periodic data packet:**

| Item              | Channel | Type | Bytes | Format             |
| ----------------- | ------- | ---- | ----- | ------------------ |
| Battery level     | 01      | 75   | 1     | UINT8, %           |
| Temperature CH1   | 03      | 67   | 2     | INT16 / 10, °C     |
| Humidity CH1      | 03      | 9a   | 2     | UINT16 / 10, %RH   |
| Magnet switch CH1 | 03      | 00   | 1     | 00 closed, 01 open |
| Temperature CH2   | 04      | 67   | 2     | INT16 / 10, °C     |
| Humidity CH2      | 04      | 9a   | 2     | UINT16 / 10, %RH   |
| Magnet switch CH2 | 04      | 00   | 1     | 00 closed, 01 open |

Worked example: `017564 0367f900 039a6602 040001` → battery `64` = 100 %, CH1 temperature `f9 00` → `00 f9` = 249 → **24.9 °C**, CH1 humidity `66 02` → `02 66` = 614 → **61.4 %RH**, CH2 magnet `01` → **open**. Use the same scaling for CH2: channel `04` with types `67`, `9a`, `00`.

**Alarm packets** (three families):

| Alarm                  | CH1 type | CH2 type | Bytes | Content                                                         |
| ---------------------- | -------- | -------- | ----- | --------------------------------------------------------------- |
| Temperature threshold  | 83 67    | 84 67    | 3     | value INT16/10 + status                                         |
| Humidity threshold     | 83 9a    | 84 9a    | 3     | value UINT16/10 + status                                        |
| Temperature shift      | 93 67    | 94 67    | 5     | value 2 B + shift 2 B + `00`                                    |
| Humidity shift         | 93 9a    | 94 9a    | 5     | value 2 B + shift 2 B + `00`                                    |
| Temperature over-range | b3 67    | b4 67    | 3     | status byte: 00 collection error, 01 over-range, 02 under-range |
| Humidity over-range    | b3 9a    | b4 9a    | 3     | same status codes                                               |

Threshold status codes: `00` above (max) alarm, `01` above dismiss, `02` below (min) alarm, `03` below dismiss, `04` within alarm, `05` within dismiss, `06` beyond alarm, `07` beyond dismiss.

Worked alarm examples: `83 67 14 01 02` → CH1 temperature `01 14` = 276 → **27.6 °C**, status `02` = **below alarm**. `93 9a 52 02 01 00 00` → CH1 humidity `02 52` = 594 → **59.4 %RH**, shift `00 01` = 0.1 %RH, last byte `00`.

Two cautions. First, the over-range table declares three data bytes but only documents the status values; capture a live frame before writing a decoder for `b3`/`b4`. Second, several alarm tables print “Byte 3” for what is really a single trailing status byte after a two-byte value, so code by type, not by the prose byte index.

### Downlink command reference

All commands go to FPort 85 (unless changed in ToolBox). The device is Class A, so a command is delivered after the next uplink.

**General settings**

| Function                | Command | Data                                                   | Notes                    |
| ----------------------- | ------- | ------------------------------------------------------ | ------------------------ |
| Reboot                  | ff 10   | `ff`                                                   | —                        |
| Report interval         | ff 8e   | 3 B: `00`, UINT16 **minutes**                          | 1–1440                   |
| Collect interval        | ff 02   | UINT16 **seconds**                                     | —                        |
| Data storage            | ff 68   | 00 / 01                                                | —                        |
| Data retransmission     | ff 69   | 00 / 01                                                | —                        |
| Retransmission interval | ff 6a   | `00` + UINT16 s                                        | 30–1200, default 600     |
| Temperature unit        | ff eb   | 00 °C, 01 °F                                           | then re-check thresholds |
| Button lock             | f9 69   | 01 lock power-off, 02 lock collect and report, 03 both | —                        |
| Clear history           | ff 27   | `01`                                                   | —                        |
| Enquire periodic report | ff 28   | `ff`                                                   | —                        |
| Screen                  | ff 2d   | 00 off, 01 on, `ff` auto                               | default auto             |
| Probe ID query          | f9 31   | 00 CH1, 01 CH2, 02 both                                | reply `ff a0`            |

Note the unit trap: the **report interval is in minutes** (`ff 8e`) while the **collect interval is in seconds** (`ff 02`), and the retransmission interval is also seconds. Sending “600” to the report interval means 10 hours.

**Time settings**

| Function             | Command | Data                                                                                        |
| -------------------- | ------- | ------------------------------------------------------------------------------------------- |
| Sync time            | ff 4a   | `00`                                                                                        |
| UTC time zone        | ff bd   | INT16 / 60                                                                                  |
| Time type            | ff e9   | 00 12-hour, 01 24-hour                                                                      |
| Daylight saving time | f9 72   | 9 B: byte 1 bit 7 enable + bits 6–0 bias in minutes (1–120); bytes 2–5 start; bytes 6–9 end |

The DST example `f9 72 bc 03 27 3c00 0a 27 3c00` reads: `bc` = 1011 1100 → enable DST, bias 60 min; start = March (`03`), second Sunday (`27`), 01:00 (`3c 00` = 60 min); end = October (`0a`), second Sunday (`27`), 01:00. In the `Week&Day` byte the high nibble is the week number 1–5 and the low nibble the weekday 1–7.

**Calibration**: `ff ea`, 3 data bytes — see the calibration section above.

**Threshold and alarm settings**

| Function                    | Command | Data                                          |
| --------------------------- | ------- | --------------------------------------------- |
| Alarm reporting             | ff 7e   | `00` + UINT16 minutes + UINT16 times          |
| Alarm dismiss report        | ff f5   | 00 / 01                                       |
| Threshold alarm             | ff 06   | 9 B (below)                                   |
| Magnet switch delayed alarm | f9 9a   | UINT16 seconds, `0000` disable, range 4–65535 |

`ff 06` byte 1 (CTRL) is the part that is always mis-typed by hand. Bits 2–0 select the mode: 000 disable, 001 below, 010 above, 011 within, 100 below or above, 101 shift change. Bits 5–3 select the quantity: 000 CH1 temperature, 001 CH2 temperature, 010 CH1 temperature shift, 011 CH2 temperature shift, 100 CH1 humidity, 101 CH2 humidity, 110 CH1 humidity shift, 111 CH2 humidity shift. Bit 6 enables (1) or disables (0) the threshold, bit 7 is 0. Bytes 2–3 are the min threshold, bytes 4–5 the max threshold (UINT16/10; temperature −30000…30000, humidity 0…1000, shift 1…1000), and bytes 6–9 are `0000`.

Two guide examples to check your bit arithmetic against:

* `ff 06 42 0000 7201 0000 0000` → CTRL `42` = 0100 0010 → above (010), CH1 temperature (000), enabled (bit 6 = 1) → **CH1 temperature above 37 °C** (max `72 01` → `01 72` = 370).
* `ff 06 55 0000 0a00 0000 0000` → CTRL `55` = 0101 0101 → shift change (101), CH1 temperature shift (010), enabled → **CH1 temperature shift above 1 °C** (max `0a 00` → `00 0a` = 10). The guide text misprints the value as `0d00` in its commentary.

**D2D settings**

| Function                 | Command | Data                                                                                                                                                  |
| ------------------------ | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| D2D data transmission    | f9 63   | Byte 1 00/01 send; byte 2 00/01 LoRa uplink; bytes 3–4 bit mask: bit 0 CH1 temperature, bit 1 CH1 humidity, bit 3 CH2 temperature, bit 4 CH2 humidity |
| D2D controller           | f9 66   | 00 / 01                                                                                                                                               |
| Milesight D2D key        | ff 35   | 4 B (first 16 hex digits; last 16 fixed as 0)                                                                                                         |
| D2D controller condition | ff 96   | 8 B: condition code, controller enable, LoRa uplink, 2-byte D2D command, `000000`                                                                     |

Example: `f9 63 01 01 0f 00` → enable D2D send, keep LoRa uplink, `000f` = 1111 → CH1 and CH2 temperature and humidity. Condition codes for `ff 96` are 01 CH1 temp threshold triggered, 02 released, 03 shift, 04 CH1 humidity triggered, 05 released, 06 shift, 07 CH1 magnet closed, 08 CH1 magnet opened, 09–10 the CH2 equivalents (0a–10 in the guide's list, which runs 01…10).

**Configuration query**: `f9 6f` + index. The index list covers 01 report interval, 03 temperature unit, 04 button lock, 05–0c thresholds and shift thresholds, 0d collect interval, 0e alarm reporting, 0f alarm dismiss, 10–21 D2D data transmission/controller and each controller condition, 22 data storage, 23 retransmission interval, 24 magnet switch delay, 25 historical data report interval, 26–29 calibrations, 2a DST, 2b time type, 2d screen, 2e data retransmission. The device replies with the setting in its native format: `f9 6f 01` → `ff 8e 00 0a 00` (report interval 10 min); `f9 6f 2a` → `f9 72 bc 03 27 3c00 0a 27 3c00`. The guide's first query example is misprinted as `f9 61`; the command is `f9 6f`.

**Historical data query**

| Function                | Command | Data                                        |
| ----------------------- | ------- | ------------------------------------------- |
| Query one time point    | fd 6b   | Unix timestamp, 4 B                         |
| Query a time range      | fd 6c   | start timestamp 4 B + end timestamp 4 B     |
| Stop query report       | fd 6d   | `ff`                                        |
| History report interval | ff 6a   | byte 1 `01` + UINT16 s, 30–1200, default 60 |

The prerequisites are a correct device time and Data Storage enabled. **A range query returns at most 300 records.** For a point query the device returns the closest record within the current reporting interval; the guide's example is a ±10-minute tolerance around 17:00 with a 10-minute report interval.

The reply starts with `fc 6b` or `fc 6c` and a status byte: `00` success, `01` invalid time point or range, `02` no data. Records follow on `20 ce` (CH1) or `21 ce` (CH2) in the format **4-byte timestamp + 1-byte channel mask + 4 bytes of data**.

Channel-mask nibbles (high nibble temperature/magnet, low nibble humidity): 0 none, 1 above alarm, 2 above dismiss, 3 below alarm, 4 below dismiss, 5 within alarm, 6 within dismiss, 7 beyond alarm, 8 beyond dismiss, 9 shift alarm, A periodic report, B magnet alarm, C over-range alarm, D button report.

Data layout by probe: **TH** = humidity (2 B) + temperature (2 B); **PT100 / DS18B20** = `0000` + temperature (2 B); **magnet switch** = `19fc17fc` open, `19fc18fc` close; an out-of-range value is reported as `16fc`.

Worked example: request `fd 6c 64735b63 7c885b63` (range 1666937700 → 1666943100 s); reply `fc 6c 00` then `20 ce 0d755b63 04 1a02 1601` → timestamp `0x635b750d` = 1666938125, mask `04`, humidity `0x021a` = 538 → **53.8 %RH**, temperature `0x0116` = 278 → **27.8 °C**.

**One inconsistency to know about:** the channel-mask table above maps `4` to “below dismiss”, but the guide's own worked example annotates `04` as “Above Dismiss”. The table is the more authoritative of the two, but do not silently pick one — preserve the raw mask byte in your database and decide the semantics after you have seen frames whose alarm state you can cross-check.

### Milesight D2D: controller and data transmission

D2D is Milesight's own short-range protocol for device-to-device control without a gateway. The TS30x can act in both roles.

**As a D2D data transmitter** (`f9 63`), it sends sensor data directly to another Milesight device that supports D2D receiving. Requirements: the RX2 data rate and RX2 frequency must match the receiving device, and the D2D key must be the same (default `5572404C696E6B4C6F52613230313823`). Choose which channels are sent by the bit mask (CH1/CH2 temperature and humidity, with bit 2 and bit 5 unused). If the LoRa uplink is enabled in byte 2, a LoRaWAN uplink carrying the corresponding alarm status is also sent after the D2D command packet; if disabled, nothing goes to the gateway. **The receiving device only accepts D2D data from the left channel (CH1)** — a TS302 cannot push CH2 data over D2D to a peer that is only listening on CH1.

**As a D2D controller** (`f9 66`, `ff 96`), the TS30x sends a 2-byte D2D command to agent devices when a threshold alarm is triggered or dismissed. The controller condition list covers temperature threshold triggered/released, temperature shift change, humidity threshold triggered/released, humidity shift change, and door magnet closed/opened, for both CH1 and CH2. Example: when the door is opened, the device sends command `ff01` to the D2D agents. The guide's written example `ff96 040101 0100 0000000` is one byte short of the documented 8 data bytes — count your payload against the table (condition, enable, LoRa uplink, 2-byte command, three zero bytes) before sending.

### FUOTA, templates and maintenance

**FUOTA.** V2.0 adds Firmware Update Over the Air. FUOTA requires a supported network server and a multicast group; it is not the same as the local upgrade path. On the bench, firmware is installed from the ToolBox maintenance page: download the firmware to the phone, Maintenance → Upgrade, select the file and hold the phone to the device. The guide warns that no other ToolBox operation may run during the upgrade.

**Configuration templates.** ToolBox can save the current configuration as a template (**Set Template**) and write it to other units of the same model (Device → Template → open the template → Write → NFC). Templates can be exported as JSON and deleted. This is the practical way to configure a rack of 20 sensors; the guide says the function applies only to devices of the same model, so a TS301 template does not carry over to a TS302.

**Reset.** ToolBox Maintenance → Reset, or the internal reset button held for more than 10 s. A factory reset is confirmed by the `ff fe` reset report on the next join.

### Decoding the TS30x in practice

Milesight publishes reference decoders in the `Milesight-IoT/SensorDecoders` repository: the current **`ts-series/ts301-v2`** and **`ts-series/ts302-v2`** directories, plus the legacy `ts301` and `ts302` folders for earlier firmware. Use the v2 decoders for V2.0 units and keep the decoder version beside the firmware version in your records.

A minimal checker for the two most common frames is enough to catch most decode mistakes on the bench:

```python
def ts30x_periodic(payload: bytes):
    i = 0
    out = {}
    while i + 1 < len(payload):
        ch, ty = payload[i], payload[i+1]
        if ty == 0x75:                      # battery
            out["battery"] = payload[i+2]
            i += 3
        elif ty == 0x67:                    # temperature, signed INT16 / 10
            v = int.from_bytes(payload[i+2:i+4], "little", signed=True)
            out[f"t_ch{ch}"] = v / 10
            i += 4
        elif ty == 0x9a:                    # humidity, unsigned UINT16 / 10
            v = int.from_bytes(payload[i+2:i+4], "little")
            out[f"rh_ch{ch}"] = v / 10
            i += 4
        elif ty == 0x00:                    # magnet switch, 1 byte
            out[f"magnet_ch{ch}"] = "open" if payload[i+2] else "closed"
            i += 3
        else:
            break
    return out

print(ts30x_periodic(bytes.fromhex("0175640367f900039a6602040001")))
battery 100, t_ch3 24.9, rh_ch3 61.4, magnet_ch4 open  (printed output)
```

Three decoding habits that matter for this device:

1. **Channel numbers are raw**, not index-corrected. Temperature and humidity on the left connector arrive on channel `03`; the right connector on `04`; the battery on `01`; device-level fields on `ff`. Do not renumber CH1 to 0 without a written convention.
2. **Temperature is signed.** A freezer at −18.5 °C arrives as a negative INT16; decoding it unsigned turns −18.5 into 6535.5 °C. Humidity, battery and thresholds are unsigned.
3. **Absent channels simply do not appear.** A TS301 with a PT100 has no humidity fields and no `04` channel at all; a TS302 with one probe has no `04` channel until a second probe is attached. A decoder that assumes every key exists will crash on the first single-channel device.

### Troubleshooting

| Symptom                                         | Likely cause                                                        | What to check                                                                                                                   |
| ----------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Device never joins                              | wrong band, wrong channel mask, or wrong AppKey                     | gateway log shows JoinRequest? If no, band or channel index; if JoinRequest without Accept, AppKey/AppEUI or network server key |
| Join accepted but no application data           | decoder bound to the wrong port, or FPort changed                   | confirm FPort 85 and that the formatter is attached to the application payload                                                  |
| Humidity missing from the payload               | PT100 or DS18B20 probe fitted                                       | TH probe (`SP13`) is the only humidity probe                                                                                    |
| CH2 always empty                                | TS302 with one probe, or TS301                                      | TS301 has one channel; TS302 reports `04` only when a second probe is attached                                                  |
| Screen is blank                                 | no temperature probe; only magnet switch; screen disabled           | `ff 2d` state; reconnect the temperature probe; LCD only lights when a temperature sensor is present                            |
| Display shows °F after a change                 | temperature unit changed but thresholds were not re-entered         | `ff eb` unit, then re-configure `ff 06` thresholds                                                                              |
| Probe reads out-of-range / `16fc`               | probe outside range, disconnected, or faulty                        | check the probe ID report `ff a0`; all `F` means acquisition failure                                                            |
| History query returns `01`                      | invalid time point or range                                         | device time must be correct (sync via ToolBox or `ff 4a`); check timestamps are in seconds                                      |
| History query returns `02`                      | no data in the range                                                | Data Storage enabled? (`ff 68 01`); the range may precede storage; max 300 records per query                                    |
| History timestamps off by whole hours           | time zone or DST not set                                            | `DeviceTimeReq` gives UTC only; set `ff bd` and `f9 72`                                                                         |
| Retransmission never replays                    | OTAA with Rejoin Mode not enabled, or storage off                   | guide requires storage + retransmission + OTAA + Rejoin Mode; interval default 600 s (`ff 6a`)                                  |
| Door alarm fires on every door opening          | magnet alarm delay disabled                                         | `f9 9a` delay in **seconds** (4–65535); enable the delay in ToolBox                                                             |
| Alarm repeats endlessly                         | alarm not cleared; dismiss report not enabled                       | alarms re-trigger only after clearing; `ff f5` enables the dismiss report                                                       |
| ToolBox cannot read the device                  | phone NFC alignment, thick case                                     | move away and reposition; the guide recommends removing the phone case                                                          |
| A write appeared to work but values are wrong   | NFC write interrupted                                               | read back after writing; re-write one page at a time                                                                            |
| Type-C produces no disk                         | PDF export under development; cable/port                            | datasheet lists Type-C as power supply; PDF export expected December 2026                                                       |
| TS302 with two magnet switches only reports one | not supported                                                       | datasheet footnote: TS302 cannot connect two magnet switches                                                                    |
| Device will not power off                       | button lock `f9 69` set                                             | change or clear the button lock                                                                                                 |
| Battery drops much faster than the estimate     | SF10 assumption, ADR, short report interval, retransmission, alarms | compare against the published SF10 table; check ADR, interval, retransmission                                                   |

### FAQ

**Can one TS302 replace two TS301s?** Yes for two temperature/TH probes: two probes, two channels, one DevEUI and one battery pack. It cannot do two magnet switches.

**Which probe for a −30 °C freezer?** A PT100 (`SP11-B05-125-200` for a buffer bottle, `SP11-AF10-125-150` for insertion) rather than the DS18B20, whose accuracy degrades to ±2 °C below −10 °C. Use the glass-bead buffer bottle for air measurement.

**Is the 5-pin M12 connector described in the datasheet a standard?** Yes — 5-pin M12 A-coded male, the same family used by the TS101/TS201 probes. Confirm probe compatibility with the seller when mixing generations.

**Does the device keep logging when the network is down?** Yes, storage continues when the network is deactivated; with retransmission enabled the backlog is sent when the link returns (with timestamps, in the retransmission format).

**Can I run it from USB power permanently?** The datasheet lists Type-C 5 V/1 A as a power source, but the same manual describes the port as a data-export port and warns the dust plug must be in place for IP65. Confirm continuous-powered operation and enclosure sealing with Milesight before designing for it.

**How do I change the LoRaWAN band after purchase?** You do not: the band is a hardware option. Order the correct regional model.

**What is the default AppKey?** DevEUI + DevEUI for devices made since Q4 2025; the legacy default is `5572404C696E6B4C6F52613230313823` for earlier units.

**Does it support Class B or Class C?** The work mode is fixed Class A. A device-type field exists in the basic-info packet, but this product is Class A only.

**What do I get with the retailer's €92.70 TS301?** The transceiver only; probes are separate line items in the same price list, from €10.59 (PT100 regular) to €26.06 (PT100 high temperature), with the SS21 magnet switch at €12.97.

### Documentation conflicts and errata (read before deploying)

1. **USB Type-C: power or data?** Datasheet says “1 × Type-C Port for Power Supply” and lists Type-C USB (5 V/1 A) as a power supply; the user guide's hardware table says Type-C USB is “used for data export”. Both statements are in official documents.
2. **PDF export status.** The user guide's section heading says “Export as PDF file (Under Development)” and the datasheet footnote says expected **December 2026** — while the feature lists present PDF export as available. Confirm on the shipped firmware.
3. **Calibration example typo.** `feea8030f8` is missing a leading `f`; the command is `ff ea 80 30 f8`.
4. **Magnet delay example typo.** `f9 9a 3c 00` is annotated “60 min” but `0x003c` is 60 seconds, and the field table says the unit is seconds.
5. **Probe ID example nibble.** `ff a0 12 ...` is annotated CH2 + TH, which the nibble table would encode as `21`; the payload shape (`00000000` + ID) is clearly TH.
6. **History channel-mask example conflict.** Table: `0100` = Below Dismiss. Worked example: `04` = Above Dismiss.
7. **Threshold shift example typo.** The commentary prints `0d00` for a value the frame carries as `0a00`.
8. **Configuration query typo.** The first query example prints `f9 61` where the command is `f9 6f`.
9. **D2D controller example length.** `ff96 040101 0100 0000000` is one byte short of the documented 8 data bytes.
10. **Over-range alarm byte count.** The `b3`/`b4` table says 3 bytes and then lists only status values. Capture a live frame before decoding.
11. **README-level compliance wording.** “21 CFR Part 11B electronic record” appears in the feature list; the regulation is 21 CFR Part 11, and compliance depends on the whole record system. Also, the PDF excludes door-switch data.
12. **Retailer code suffix.** `MIL-TS301-868M` and `MIL-TS302-868-V2` do not match the datasheet naming; confirm what the suffix means (mounting kit, revision) in writing.
13. **Not tested.** No hardware was tested for this page; every value comes from Milesight's datasheet, user guide and product page as reviewed on 27 December 2026.

### Sources and downloads

| Document                   | Link                                                                          |
| -------------------------- | ----------------------------------------------------------------------------- |
| TS30x datasheet (EN)       | https://resource.milesight.com/milesight/iot/document/ts30x-datasheet-en.pdf  |
| TS30x user guide V2.0 (EN) | https://resource.milesight.com/milesight/iot/document/ts30x-user-guide-en.pdf |
| Product page               | https://www.milesight.com/iot/product/lorawan-sensor/ts30x                    |
| Decoders (TS301 v2)        | https://github.com/Milesight-IoT/SensorDecoders/tree/main/ts-series/ts301-v2  |
| Decoders (TS302 v2)        | https://github.com/Milesight-IoT/SensorDecoders/tree/main/ts-series/ts302-v2  |
| Milesight support portal   | https://support.milesight-iot.com                                             |
| Milesight download center  | https://www.milesight.com/iot/resources/download-center/                      |

![TS30x data storage and retrieval](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ts30x/part2/robust-data-storage-and-retrieval.png)

_10,000 records on board; export as CSV from ToolBox (14-day window per export) or as an encrypted PDF over USB once that feature ships. Image: Milesight product page._

![TS30x D2D communication](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ts30x/part2/instant-d2d-communication.png)

_Milesight D2D lets the TS30x trigger another Milesight device locally without a gateway. Receiving devices listen to the left channel (CH1) only. Image: Milesight product page._

### Commissioning the TS30x without guesswork

The fastest reliable commissioning sequence is local-first: give the sensor its radio settings over NFC while it is still on the bench, add the same DevEUI and AppKey to the network server, then power-join the device with the gateway running and the decoder already installed. Doing it in the other order produces joins that look successful to the radio but decode to nothing useful, because the server is listening on the wrong port or has no formatter. The steps below apply to every TS30x revision described in the current Milesight user guide; the exact ToolBox labels move slightly between app versions, but the fields and the order do not.

1. **Record the identity before touching the configuration.** On the label or in ToolBox, write down the **DevEUI** (16 hex digits), the **model/order code**, the **hardware and firmware versions** and the **frequency band**. Photograph the label and attach the image to the asset record. The DevEUI is the only identifier that must be unique across the whole network; the AppEUI is shared across the family and does not identify the unit.
2. **Install Milesight ToolBox on an NFC-capable Android phone.** Enable NFC, remove thick cases, and hold the phone's NFC antenna over the marked area of the enclosure. Read the device first; do not write until the identity screen has loaded and matches the label. ToolBox asks for a password before protected settings can be written — the factory default is **`123456`**. Change it on units that will be handled by contractors, and record the new value in the site handover rather than in a public spreadsheet.
3. **Set the network parameters.** Confirm the join mode your server expects (OTAA is the normal choice), the **AppEUI `24E124C0002A0001`**, the correct regional frequency plan, the channel mask approved for that plan, and **data port 85**. For OTAA, enter the DevEUI and AppKey exactly as the server holds them. Milesight states that devices produced since **Q4 2025** use **DevEUI + DevEUI** as the default AppKey; older units use the legacy global default. Try the date-appropriate key first and the other second if the join fails with a MIC error. For an ABP test bench, the user guide defines the default DevAddr from the serial number and the matching session keys; never take an ABP device to a production site without re-keying it.
4. **Set the reporting cadence deliberately.** The factory interval is designed for a long battery life. Choose the collection interval, reporting interval, alarm thresholds, retransmission and storage policy as one decision, because changing only the report interval leaves the collection interval and the alarm logic at their defaults. Write the values back and read them again in ToolBox: a write that was interrupted by the phone moving away from the NFC field can be partial.
5. **Install the decoder before the first join.** Publish the payload formatter in the network server (or run a stack such as ChirpStack, TTN, ThingsBoard or the Milesight Development Platform with a JavaScript decoder derived from Milesight's public SensorDecoders repository). Confirm the server is subscribed to port 85, that the formatter handles every channel present on this model, and that the decoded names are what the dashboard expects. Test the formatter with a known hexadecimal sample from this guide before the real device transmits: a sample byte string catches endian and scaling mistakes far faster than a live join.
6. **Power-join in radio range of the gateway.** Watch the device LED, ToolBox status page, gateway live frame log and server join-accept log together. A valid OTAA join produces a JoinRequest and JoinAccept within seconds; a payload appears at the next report, and often a basic-info frame appears immediately on join. Record the first five uplinks, the RSSI/SNR of the best gateway, the spreading factor and the reported battery percentage. If the device is on a display model, confirm that the screen refreshes and that the units are what the site expects.
7. **Leave the bench with a negative test.** Disable the join accept on the server or move the device out of range for one reporting interval and confirm retransmission/storage behaviour, then restore it and check that the stored record is replayed. This validates the recovery path before installation, when the sensor is still accessible. Finish by locking the enclosure, sealing cable glands where fitted, and writing the final configuration to the site record.

**Configuration that should be documented per unit.** DevEUI, AppEUI, AppKey or ABP session keys (stored in a secrets manager, not in the wiki), band, channel mask, gateway/network server, data port, join mode, class, collection interval, reporting interval, alarm thresholds, retransmission policy, storage policy, decoder version and firmware version. The TS30x device is -30 to 70 C while probes reach -200 to 500 C; the report interval ff 8e is minutes but the collect interval ff 02 is seconds. TS302 cannot use two magnet switches, and D2D receivers only see CH1. PDF export is under development (expected Dec 2026). A photo of the installed position, the NFC password owner and the replacement date complete the asset record. Accuracy comes from the probe datasheet rather than the user guide; the guide has several typo-level conflicts (calibration feea, magnet delay 60 min comment, probe-ID nibble, history mask example, f9 61 query example) that are listed in the errata section.

### LoRaWAN network-server settings that matter

The TS30x is a LoRaWAN end device on **FPort 85** and is **Class A**. Every setting below is easy to get wrong once and hard to see later, because a mis-configured device can still be seen in gateway logs while never producing a useful application payload.

* **Regional parameters and band.** Order the band that matches the country. Milesight builds the same sensor family on EU868, US915, AU915, AS923 and other regional plans depending on model, and the band is fixed in hardware. A US915 sensor will not join an EU868 gateway, and the channel mask in the user guide is written for a specific plan. Record the band with the asset; do not infer it from the product photo.
* **OTAA versus ABP.** OTAA is recommended for production because the session keys are derived at join and the device can rejoin. ABP is useful for a lab gateway or a migration from an old network, but it loses replay protection if the frame counter resets. Whichever mode is chosen, make the network-server configuration and the ToolBox configuration agree.
* **AppEUI, AppKey and the Q4 2025 rule.** The AppEUI is `24E124C0002A0001`. The AppKey default changed for units produced since Q4 2025 to the DevEUI repeated twice; older units use the legacy Milesight global key. The join-server log distinguishes a wrong key (MIC failure) from a wrong band or gateway (no JoinRequest at all). Store the AppKey in the network server and the asset register, never in a screenshot or public ticket.
* **Class and receive windows.** Class A behaviour determines when the device listens for a downlink. On Class A, a queued command is delivered only after the next uplink; on Class C, the receiver is normally open between uplinks. Schedule downlinks with that in mind, and do not expect an immediate response to a downlink command sent to a sleeping Class A device. The command-response section later in this guide gives the expected reply bytes.
* **ADR and data rate.** Adaptive Data Rate is normally enabled on fixed outdoor or ceiling-mounted sensors with a stable gateway path. In a dense indoor deployment or a moving asset, ADR can push the device to a fast data rate with poor headroom, or leave it at a slow rate after the environment changes. Start with a conservative data rate, record the RSSI/SNR, and only then let ADR take over. Battery estimates in this guide are quoted at specific spreading factors, so an ADR change changes the battery forecast.
* **Confirmed versus unconfirmed uplinks.** Most periodic reports are unconfirmed to conserve battery and airtime. Threshold alarms may be configurable as confirmed, and downlink commands are confirmed by the device's reply. Do not set every report to confirmed unless the application truly needs an acknowledgement per sample: the retransmission cost is visible in the battery budget.
* **Downlink queue and duty cycle.** The device is a low-power sensor, not a real-time actuator. A downlink sent while the device is asleep waits in the server queue; if the queue is full, older commands are dropped. Send one configuration change at a time, read the reply, and only then send the next. In the EU868 band the downlink duty cycle is tight, so a batch of twenty commands in a row is slower than the same commands spaced over a few reporting intervals.
* **FPort and decoder boundary.** Application payloads and command replies use FPort 85. MAC commands, join requests and join accepts are handled by the network server and are not application data. If a decoder is installed on the wrong port, the server will show raw bytes and no decoded fields; if a MAC command is fed to the application decoder, it will usually fail silently. Keep the decoder versioned alongside the dashboard and record it in the asset register.
* **Clock and timestamps.** History records carry a device timestamp derived from the device clock. Some commands set the UTC offset and DST, and time-point history requests use the device time base. Check the guide's time-zone command for the model, and remember that a timestamp is not a substitute for the network-server receive time when diagnosing latency, because the device clock can drift between syncs.
* **Firmware and regional certification.** Use only firmware published for the exact model and band. Do not cross-flash a sibling model to gain a feature; the sensor complement and the RF front end differ. Keep the firmware version with the configuration record so a future support case can be reproduced.

### Decoder implementation checklist

Milesight payloads use a channel-type-value structure: one byte for the channel, one byte for the data type, then a fixed or variable number of data bytes. Numbers are little-endian, signed where the guide says signed, and scaled by the divisor given in the table (10 for temperature, 2 for humidity, 100 or 1000 for gas concentration). The following checklist catches nearly every decoder defect seen in the field.

* **Split on the declared lengths, not on assumptions.** A frame may contain only the channels that changed or only the channels supported by that model. Never index a fixed byte offset and never assume a periodic frame has the same length as the previous one. Walk the buffer: read channel and type, then consume the length defined for that channel/type pair.
* **Mask and sign correctly.** Temperature is usually a signed 16-bit integer divided by 10; humidity is often one byte divided by 2, or an unsigned 16-bit value divided by 2 on some models. A negative temperature decoded as 6553.5 °C is a signed/unsigned bug, not a sensor fault. Apply the sign before dividing.
* **Respect the error sentinels.** Milesight uses values such as `0x8001`, `0x8002`, `0x8003`, `0xffff` and `0xff` to mean sensor error or over-range rather than a real measurement. A decoder that divides `0x8001` by 10 and publishes 3276.9 °C will poison a dashboard. Emit `null` with an error reason instead.
* **Treat `ff` as configuration, not measurement.** Channel `ff` carries basic information, TSL version, reset events and command replies. It must be routed to a diagnostic topic, not merged into the telemetry topic as if it were a sensor value.
* **Keep the raw frame.** Store the original hexadecimal payload alongside the decoded values. When a firmware revision adds a channel, the raw frame is the evidence needed to extend the decoder without a site visit.
* **Unit-test the published examples.** Every worked decode in this guide is a test vector. Put them in the decoder repository as assertions, including the alarm and error frames as well as the happy-path periodic report. A decoder change that breaks one of these should never reach production.
* **Version and sign the decoder.** Record the commit or version in the network-server configuration. Milesight publishes reference decoders in the `Milesight-IoT/SensorDecoders` GitHub repository; treat that repository as a reference implementation to review and test, not as an unreviewed dependency.

### Firmware, security, spares and end of life

A LoRaWAN sensor is a long-lived field asset, so the operational plan matters as much as the first join. Keep a spare of the same model and band on the shelf, pre-configured except for DevEUI and keys, so a failed unit can be swapped without waiting for an international order. Store join keys and NFC passwords in a secrets manager and restrict who can read them. When a unit is retired, delete its keys from the network server, remove it from the dashboard and wipe the configuration before the hardware leaves the organisation. Keep the firmware version and the datasheet revision with the asset record; a future accuracy question is far easier to answer when the revision is known.

For deployments that use FUOTA, schedule the update outside critical reporting windows, confirm the device is on mains or has adequate battery, and read back the version after the update. Do not assume that a successful FUOTA transfer means every sensor channel survived: run the full payload test after the reboot. For deployments that do not use FUOTA, check the installed firmware against the download centre at handover and record the decision not to update.

Spare parts and accessories should be ordered with the exact band and connector type. A probe, antenna or mounting bracket that fits mechanically can still be wrong electrically. Keep the packing list with the asset record and photograph the label of every installed unit. If the site has a change-control process, add the gateway, network server, decoder and dashboard as dependencies of the sensor, so a gateway firmware change triggers a regression check of the sensor payload.

### Downloads, revisions and validation trail

The table at the end of this page lists the product page, datasheet, user guide and decoder repository for this family. Before quoting a specification, open the current revision on Milesight's resource server and check the revision date printed on the first page; before troubleshooting a command, confirm the firmware version because Milesight adds channels and downlinks in minor revisions. The OpenELAB retailer comparison workbook is a purchasing snapshot, not a technical specification: use it to find a seller and an order code, then confirm the band and revision with the seller in writing.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [TS101 insertion probe](milesight-ts101-insertion-temperature-sensor.md) · [TS201 probe sensor](milesight-ts201-temperature-sensor.md) · [EM300-TH](milesight-em300-th-temperature-humidity-sensor.md) · [EM320-TH](milesight-em320-th-temperature-humidity-sensor.md) · [AM319 Class C](milesight-am319-class-c-iaq-sensor.md) · [GS301 odor detector](milesight-gs301-bathroom-odor-detector.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
