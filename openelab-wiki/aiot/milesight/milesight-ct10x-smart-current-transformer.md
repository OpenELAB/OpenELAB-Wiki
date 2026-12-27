---
description: >-
  Milesight CT10x smart current transformer guide (CT101, CT103, CT105): ranges,
  installation, payload decoding, downlinks, alarms, commissioning,
  troubleshooting and official sources.
keywords:
  - Milesight CT10x
  - CT101
  - CT103
  - CT105
  - LoRaWAN current transformer
  - smart current transformer
  - clamp current sensor
  - CT101 payload
  - CT10x decoder
  - CT10x datasheet
  - CT10x user guide
  - energy monitoring
  - ampere hour metering
  - kWh calculation
  - Milesight LoRaWAN
  - non-invasive current sensor
---

# Milesight CT10x LoRaWAN Smart Current Transformer: CT101, CT103 and CT105 Selection, Installation, P

{% hint style="info" %}
**The Milesight CT10x is a self-powered LoRaWAN clamp current transformer for single-phase AC current and cumulative energy monitoring. CT101, CT103 and CT105 cover 100, 250 and 500 A RMS primary ranges, sample up to 3.3 kHz and report over Class A LoRaWAN on FPort 85. The decisive checks are wire diameter, minimum reporting current, whether 5 V USB power is required for low-load sites, the cumulative unit (Ah or calculated kWh) and the difference between the official alarm table and the worked example.**
{% endhint %}

### What the CT10x is — and what it is not

The **Milesight CT10x** family is a set of indoor split-core current transformers with a small LoRaWAN transceiver, a removable CT on CT101 and CT103, a fixed large clamp on CT105, and an optional USB-C NTC lead for conductor-temperature monitoring. It clips around one insulated phase conductor and measures the AC current flowing through that conductor. From the current it also accumulates charge in ampere-hours and, when line voltage and power factor are entered, calculates cumulative energy in kilowatt-hours. Its sampling rate reaches **3.3 kHz**, with a stated resolution of **1 mA**, and it reports RMS current and cumulative register values at a configurable interval from 1 to 1440 minutes.

This is a monitoring device, not a protective relay. It does not trip a breaker, isolate a load, detect an earth fault as a certified protective function, measure voltage directly, measure power factor directly or replace a revenue meter. The `Total Energy Consumption` value is a derived number: `kWh = Ah × voltage × power factor`. If the site never enters the actual voltage and power factor, the datasheet's default of 1 for each turns the result into an explicitly calculated estimate rather than a metered reading. Good practice is to label it as calculated energy and compare it against an independent meter before using it for billing or savings claims.

**What it is not.**

* **Not a single device for all cable sizes.** CT101 and CT103 use the detachable small clamp, while CT105 uses a larger non-detachable assembly. Confirm the conductor outside diameter against the actual wire hole before ordering.
* **Not an all-current instrument without external power.** Below the published minimum reporting current the conductor-induced supply is insufficient; 5 V USB-C power is required to measure lower currents. The minimum also depends on the reporting interval.
* **Not a three-phase meter.** Each CT10x measures one phase conductor. Use one unit per phase or the three-clamp CT3xx family, and do not pass phase and neutral through one clamp.
* **Not an outdoor or hazardous-area device.** The datasheet lists IP30 and CE/FCC/UL508; it does not list ATEX or IECEx. Keep the transceiver indoors in a suitable enclosure.
* **Not a temperature logger without the NTC.** The USB-C NTC is an optional accessory and occupies the USB-C port. If the same port is needed for 5 V supply and local configuration, plan the maintenance access and cable arrangement explicitly.
* **Not a local-history recorder.** No storage/retransmission or history-query section is documented for CT10x. A network outage longer than the server's buffering window means missing samples unless the gateway or server provides store-and-forward.

### Order codes, box contents and the purchasing snapshot

| Item                    | Official or workbook detail                                                                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Models                  | **CT101** 100 A RMS, **CT103** 250 A RMS, **CT105** 500 A RMS                                                                              |
| CT design               | CT101/CT103 detachable design with optional 1 m extension cable; CT105 larger integral clamp                                               |
| Radio bands             | CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4                                                                      |
| Workbook rows           | 16–18 in the OpenELAB Milesight comparison workbook captured 18 December 2026                                                              |
| Workbook SKUs           | `MIL-CT101-868M`, `MIL-CT103-868M`, `MIL-CT105-868M`                                                                                       |
| Workbook price snapshot | €90.32, €103.41 and €117.69 incl. VAT respectively; dated snapshot only                                                                    |
| Packing list            | CT, USB-C NTC sensor (1 m), LoRaWAN stubby antenna, warranty card, quick guide; CT101/CT103 also transceiver cover and 1 m extension cable |
| Optional antenna        | Magnetic antenna is shown as an option; confirm which antenna is supplied in the exact SKU                                                 |
| Configuration           | USB Type-C through Milesight ToolBox, or LoRaWAN downlink                                                                                  |
| Power                   | Induced current from the monitored conductor, or 5 V USB Type-C                                                                            |
| Manufacturer resources  | CT10x product page, CT10x user guide and CT10x datasheet                                                                                   |

The workbook code carries an `868M` suffix, but the official datasheet treats frequency as an orderable regional variant. Confirm the exact band, CT primary rating, antenna type, whether the NTC and extension cable are included, and whether the unit is CT101, CT103 or CT105 in the quotation. The workbook price is a retail comparison snapshot captured on 18 December 2026; it is not an OpenELAB or Milesight quotation and it does not prove the SKU's band or accessory content.

### Specifications that drive the design

| Parameter                           | CT101                                 | CT103      | CT105      | Practical meaning                                                                  |
| ----------------------------------- | ------------------------------------- | ---------- | ---------- | ---------------------------------------------------------------------------------- |
| Rated primary current               | 100 A RMS                             | 250 A RMS  | 500 A RMS  | Select the smallest rating above the expected maximum continuous conductor current |
| Rated secondary current             | 100 mA RMS                            | 125 mA RMS | 150 mA RMS | Internal CT ratio; do not treat this as a LoRaWAN setting                          |
| RMS current range                   | 0–100 A                               | 0–250 A    | 0–500 A    | Over-range is outside the useful measurement range and can raise an alarm          |
| Minimum reporting current at 1 min  | 1.5 A RMS                             | 3 A RMS    | 5 A RMS    | Induced-current supply only; use 5 V USB for lower currents                        |
| Minimum reporting current at 10 min | 1.4 A RMS                             | 2.8 A RMS  | 4.7 A RMS  | A longer interval lowers the threshold slightly                                    |
| Sampling frequency                  | 3.3 kHz                               | 3.3 kHz    | 3.3 kHz    | Supports waveform sampling; it is not a guaranteed 1-second LoRaWAN uplink         |
| Working frequency                   | 50–60 Hz                              | 50–60 Hz   | 50–60 Hz   | Not a DC or variable-frequency-drive analyser                                      |
| Current accuracy                    | ±1% (>5 A), ±3% (≤5 A)                | Same       | Same       | Accuracy is stated in amps, not percent of full scale                              |
| Resolution                          | 1 mA                                  | 1 mA       | 1 mA       | Resolution is not accuracy; do not publish 0.001 A precision as truth              |
| Wire hole                           | Ø16 mm                                | Ø16 mm     | Ø36.5 mm   | Check cable insulation OD and clamp latch clearance                                |
| Insulation voltage                  | 2.5 kV RMS (1 mA/1 min)               | Same       | Same       | Device rating, not permission to work outside the panel's electrical rules         |
| Operating temperature               | −20 to +70 °C                         | Same       | Same       | Storage is −25 to +80 °C; relative humidity ≤95% non-condensing                    |
| Enclosure                           | IP30, PBT + PC (UL94 V0), blue        | Same       | Same       | Indoor, dry location only                                                          |
| Radio                               | Class A LoRaWAN, OTAA/ABP             | Same       | Same       | SMA female connector with 50 Ω antenna                                             |
| Tx power                            | 16 dBm @868, 22 dBm @915, 19 dBm @470 | Same       | Same       | Regional limits and duty cycle still apply                                         |
| Sensitivity                         | −137 dBm                              | Same       | Same       | Confirm real RSSI/SNR and packet loss on site                                      |
| NTC option                          | −20 to +100 °C, ±1%                   | Same       | Same       | Optional USB-C sensor; reads wire temperature                                      |
| Approvals                           | CE, FCC, UL508                        | Same       | Same       | No ATEX/IECEx statement in the datasheet                                           |

The headline difference between models is not just full-scale range. A CT101 on a 4 A load is closer to its sensitive end than a CT105, while a CT105 can physically accept a much larger cable. The **minimum reporting current** affects whether the device stays powered without USB, and the **wire-hole diameter** affects whether the clamp can close at all. Check both against the actual panel before choosing on price.

### How the measurement and cumulative registers behave

The CT measures the RMS value of the current through the closed clamp. It samples the AC waveform up to 3.3 kHz, so it can follow a 50/60 Hz conductor and produce a current reading with milliamps of numerical resolution. That does not make it an oscilloscope or a power-quality analyser: harmonics, switching transients, DC components and very distorted waveforms are not described as separate measurement channels. Use an independent power-quality instrument when the site needs harmonic, flicker, sag/swell or true-power-factor analysis.

Two cumulative registers are exposed in the periodic payload:

* `03 97` — **total current** in ampere-hours, UINT32 divided by 100. The guide says the register wraps to zero when it reaches `FFFFFFFF` (42949672.95 Ah).
* `10 99` — **total energy consumption** in kilowatt-hours, UINT32 divided by 100. It also wraps to zero at `FFFFFFFF`. The value depends on the configured cumulative data type, voltage and power factor.

The ToolBox parameter **Cumulative Data Type** selects either kiloampere-hour or energy consumption. When energy is selected, the **Voltage** field accepts 0–600 V with 0.01 V resolution and the **Power Factor** field accepts 0–1 with 0.01 resolution. If left unconfigured, each defaults to 1. That means a single-phase 230 V lighting circuit with a measured 0.95 power factor will not produce a meaningful kWh register until those values are written. Confirm the site convention: phase-to-neutral voltage versus phase-to-phase voltage, estimated versus measured power factor, and whether the dashboard should show Ah for a dedicated machine.

The device is powered from the conductor's induced current. The minimum current required to report is specified only for the stated 1-minute and 10-minute intervals; do not assume an unlisted interval automatically has a lower threshold. If the expected duty cycle includes long low-load periods, fit a regulated 5 V supply to USB Type-C. The same port is used for local configuration and for the NTC sensor, so a 5 V supply and NTC cannot simply be assumed to share a simple passive splitter without confirming the allowed wiring with Milesight.

### Installing the CT safely and accurately

Installation must be carried out by a **qualified electrical worker** under the site's energised-work permit, risk assessment and local electrical-code requirements. The product is designed for non-invasive installation, but that does not override a site rule that requires isolation, lockout/tagout, proving dead or a particular PPE category. Use insulated tools, keep the transceiver and antenna away from live terminals, and do not pull a cable through a CT clamp by its insulation.

For CT101 and CT103, the clamp can be separated from the transceiver. If the transceiver cannot sit beside the cable, use the supplied 1 m extension cable as shown in the guide: press the clip, separate the CT, disconnect the wiring socket, connect the extension cable to the CT, pass the other end through the transceiver cover and reconnect. Support both ends so the extension lead carries no mechanical load. CT105 uses its own clamp-to-transceiver connection and larger wire hole; do not attempt to force the CT105 clamp onto a conductor outside the specified diameter.

Fit one phase conductor through the clamp window. Do not place the phase and neutral together: the net current would cancel and the result would be wrong. Close the clip until a slight click confirms the latch is engaged. A partially closed latch changes the magnetic circuit and can produce a low reading, a noisy reading or a low-voltage warning even when the load is present. Put the CT on a conductor whose expected current is above the minimum for the selected reporting interval; otherwise connect 5 V USB power.

Screw the supplied stubby antenna into the SMA connector by hand, without over-tightening, and orient it vertically. Keep it clear of metal doors, cable trays, equipment chassis and dense wiring. A magnetic antenna is listed as an option for difficult placements; confirm that it is the supplied or approved part before substituting. Mount the transceiver with its cable-tie holes or integrated mounting features so its weight is carried by the enclosure, not by the antenna connector or USB lead.

For optional conductor-temperature monitoring, pass the USB-C NTC sensor around the tested wire, place its sensing end as close to the wire connector as practical, tighten the buckle and route the 1 m lead so it cannot touch a live terminal or become a trip hazard. The sensor is not a certified thermal-protection device. A threshold alarm indicates a measured temperature condition; the site still needs its own protection and investigation procedure.

### Power-on, LED states and USB Type-C configuration

The CT10x is configured locally through **USB Type-C** using Milesight ToolBox on a computer. It does not document NFC or Bluetooth configuration. Connect the device to a 5 V USB source or a computer port, launch ToolBox, choose the **General** device type and log in with the default password `123456`. Change that password on first use.

The LED provides a compact status indication:

* **Green blink every 2 s:** normal operation.
* **Green blink every 13 s:** low-voltage mode indication.
* **Red fast blink:** current over threshold/range or NTC temperature over threshold.
* **Quick press of RST:** reboot; the LED blinks green once.

The revision history for the user guide says the low-power operating mode was removed in V2.0, while the LED and settings tables still describe low-voltage behaviour and say the device stops reporting in that mode. Because firmware revisions differ, do not rely only on the LED or a single guide sentence. If a unit shows the low-voltage state, check the actual primary current against the minimum reporting table, confirm the latch is closed, inspect the conductor and phase supply, and check the USB supply if one is fitted.

Record the firmware version before changing anything. Use the configuration backup/export function to save a named template, but note that the backup is only guaranteed for an identical model. A CT101 template is not a substitute for commissioning a CT105. Keep templates in a restricted folder because they may contain keys and site network parameters.

### LoRaWAN identity, AppKey and payload framing

CT10x supports LoRaWAN 1.0.2 and 1.0.3, OTAA or ABP, Class A, with default application port **85**. The shared AppEUI is `24E124C0002A0001`. On units produced since Q4 2025, the default OTAA AppKey is the DevEUI repeated twice, for example `24e1241234567890` + `24e1241234567890`; earlier devices used the legacy key `5572404C696E6B4C6F52613230313823`. Confirm the rule in the delivery documentation for the exact hardware revision. ABP defaults use the legacy key for NwkSKey and AppSKey and the 5th–12th serial digits as DevAddr; replace those defaults before production.

All uplink and downlink messages use the little-endian channel/type/value structure:

> `Channel (1 byte) + Type (1 byte) + Data (N bytes)` repeated across the frame.

The basic-information packet reports power-on, protocol version, hardware and software versions, device type and the serial number on channel `ff` (with serial type `ff 16`, 8 bytes / 16 digits). The periodic packet can combine total current, current, temperature and total energy. Alarm packets are separate event frames. A decoder must walk the fields by channel/type and length rather than assuming one fixed payload layout.

| Uplink field                       | Channel/type      | Length  | Scaling / sentinel                                                  |
| ---------------------------------- | ----------------- | ------- | ------------------------------------------------------------------- |
| Total current (accumulated charge) | `03 97`           | 4 bytes | UINT32 ÷ 100, Ah; wraps at `FFFFFFFF`                               |
| RMS current                        | `04 98`           | 2 bytes | UINT16 ÷ 100, A; `FFFF` collection failure                          |
| NTC temperature                    | `09 67`           | 2 bytes | Signed INT16 ÷ 10, °C; `FFFD` over-range, `FFFF` collection failure |
| Total energy consumption           | `10 99`           | 4 bytes | UINT32 ÷ 100, kWh; wraps at `FFFFFFFF`                              |
| Current alarm                      | `84 98` per table | 7 bytes | Max/min/latest current plus status byte                             |
| Temperature alarm                  | `89 67`           | 4 bytes | Signed temperature and `01` alarm / `00` dismiss                    |
| Low-voltage alarm                  | `13 73` per table | 1 byte  | `01`                                                                |

**Conflict to resolve before production:** the CT10x alarm description table prints channel/type `84 98`, but the worked current-alarm example is `84 99 b80b d007 c409 01` and decodes with ÷100 as 30 A, 20 A and 25 A. The CT3xx family uses `84 99` with ÷10. Do not paste a decoder from one family to the other without testing the actual firmware frame. The low-voltage table also says `13 73`, while the worked example is `13 75 01`. Preserve the raw bytes and log the conflict in your decoder review.

### Worked payload decodes

**Periodic example:** `09 67 34 01 10 99 10 27 00 00`.

1. `09 67` is temperature. `34 01` is little-endian `0x0134` = 308; dividing by 10 gives **30.8 °C**.
2. `10 99` is total energy. `10 27 00 00` is `0x00002710` = 10000; dividing by 100 gives **100.00 kWh**.

That frame does not contain a current field; a decoder should not invent 0 A for the missing `04 98` channel. It should emit temperature and energy and record that current was absent.

**Current-threshold alarm example from the guide:** `84 99 b8 0b d0 07 c4 09 01`.

* Max current: `b8 0b` = `0x0bb8` = 3000; ÷100 = **30 A**.
* Min current: `d0 07` = `0x07d0` = 2000; ÷100 = **20 A**.
* Latest current: `c4 09` = `0x09c4` = 2500; ÷100 = **25 A**.
* Status `01` = **threshold alarm**.

The maximum and minimum are the extremes between the previous report and the current report, not necessarily the present value. A server dashboard that plots the latest value should not overwrite it with the maximum.

**Threshold-setting downlink example:** `ff 06 0a 00 00 3c 00 02 00 05 00`.

* `ff 06` = threshold-alarm command.
* Byte 1 `0a` = `00001010`: low bits select **over** (maximum threshold), function bits select **current**.
* Min value `00 00` = 0 A.
* Max value `3c 00` = 60 A.
* Alarm reporting times `02 00` = 2.
* Alarm reporting interval `05 00` = 5 minutes.

The channel/type table shows a 9-byte data block after `ff 06`; this example carries a nine-byte payload and must be decoded positionally. Validate the length and do not treat the last four bytes as an unrelated sensor reading. A separate `ff 02` command sets the alarm reporting interval and `ff f2` sets alarm reporting times, so check whether the deployed firmware expects the interval/times inside `ff 06`, via the separate commands or both.

### Thresholds, alarms and downlink commands

All downlinks use FPort 85. A `ff 10 ff` reboot is the safest initial command and should be followed by a new uplink. General-setting commands include:

| Command                  | Function                      | Example / note                                                                                                    |
| ------------------------ | ----------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `ff 10 ff`               | Reboot                        | Watch for a new join/periodic frame                                                                               |
| `ff 27 01`               | Clear accumulated current     | Clears the Ah register; re-check whether energy also needs attention                                              |
| `ff 28 ff`               | Query periodic report         | Device replies at the next available uplink opportunity                                                           |
| `ff 8e` + UINT16 minutes | Reporting interval            | Data is one `00` byte followed by little-endian UINT16 minutes; the guide's 20-minute example is `ff 8e 00 14 00` |
| `ff d0 00/01`            | Cumulative data type          | `00` = kiloampere-hour, `01` = energy consumption                                                                 |
| `ff ce` + UINT16/100 V   | Line voltage                  | Range 0–600 V, e.g. `ff ce 98 3a` for 150.00 V                                                                    |
| `ff cf` + UINT8/100 PF   | Power factor                  | Range 0–1                                                                                                         |
| `ff 06` + 9 bytes        | Threshold alarm configuration | Byte 1 selects below/over/within and current/temperature; bytes 2–9 encode min, max, times and interval           |
| `ff 02` + UINT16 minutes | Alarm reporting interval      | Range 1–1440 min                                                                                                  |
| `ff f2` + UINT16         | Alarm reporting times         | Range 1–1000                                                                                                      |

The interval example printed in the guide is `ff8e001400`, with the text `1400=>0014=20minutes`. The byte string and the narrative byte order are inconsistent in plain transcription. Always send the command as documented in the current PDF, read back the applied interval and do not copy a blog's hex blindly. For a controlled test, use a small harmless interval change, verify it in the next periodic report or readback, then restore the intended value.

The current threshold settings support **below**, **over**, **within** and **below or over** modes, while the temperature function uses the same command family with the temperature selector. Alarm reporting interval should be shorter than the normal reporting interval; otherwise alarms can arrive after the condition has cleared. Current over-range alarm is fixed enabled with a 5-minute interval and three reports, according to the guide, so do not assume all alarm timing is fully user-configurable.

When a threshold alarm fires, route the alarm frame to an event stream and keep the periodic stream separate. Raise and clear a test condition only where the electrical permit allows it. For a safe bench test, use a small signal source or the documented NTC path; never deliberately overload a live distribution cable.

### Reporting schedule, history and site-planning limits

Set the reporting interval between 1 and 1440 minutes, default 10 minutes. A shorter interval gives more samples but raises the minimum current required for induced power and consumes more LoRaWAN airtime. A longer interval lowers the minimum slightly but can hide short overloads. The device reports at the configured interval; the guide's "sampling rate up to 1 s" describes internal monitoring capability, not a promise of one-second LoRaWAN transmissions.

There is **no documented local history** for CT10x. The manual describes basic information, periodic data, alarms and downlinks, but no history-record channel, no `20 ce` query and no storage/retransmission setting. If the deployment needs data through a gateway outage, configure the gateway's store-and-forward queue or a network-server buffer, and test it. Do not assume that an interval of 1 minute plus a long gateway outage will be backfilled by the CT.

For energy accounting, define the site's reference point. A clamp on a feeder measures that phase's current, not necessarily the breaker's total load if multiple conductors or a neutral return are involved. Record whether the CT is on phase L1, L2, L3 or a single-phase feed; record the CT orientation, voltage basis and power-factor source; and store the raw Ah/kWh registers alongside any calculated field. Use UTC timestamps on the server and display local time in dashboards. Compare a week of readings with the existing meter before using the data for an energy-savings baseline.

### Site acceptance checks

1. **Label and identity:** model CT101/CT103/CT105, band, DevEUI, serial number, hardware/firmware revision and ToolBox password recorded.
2. **Electrical fit:** one phase conductor only, clamp fully latched, wire diameter within the wire-hole limit, CT and transceiver mechanically supported and no strain on the antenna or USB lead.
3. **Power condition:** conductor current above the minimum for the selected interval, or a regulated 5 V USB supply fitted and labelled; low-voltage LED state investigated.
4. **Radio:** antenna fitted, vertical and clear of metal; OTAA join accepted; FPort 85; RSSI/SNR and frame loss within the site's planning target.
5. **Identity decode:** basic information matches the label; serial `ff 16` is parsed as 8 bytes / 16 digits; hardware and software versions are stored.
6. **Measurement:** compare RMS current with an independent clamp meter at two known loads where permitted; confirm units are A and not Ah; confirm CT ratio is not double-counted.
7. **Cumulative configuration:** choose Ah or energy, enter voltage and power factor if required, and label derived kWh clearly; verify the register advances rather than jumps between unrelated values.
8. **Alarm path:** configure a benign threshold or NTC test condition, confirm alarm/dismiss frames, event routing and operator notification; do not create an unsafe over-current test.
9. **Downlink and recovery:** queue `ff 10 ff`, confirm the device returns; change a harmless setting and read it back; test gateway outage buffering separately.
10. **Evidence and handover:** final configuration export, wiring photos, panel label, acceptance readings, firmware/revision and date recorded; remove temporary test rules and keys.

### Troubleshooting

| Symptom                                  | Likely cause                                                                                                    | Check                                                                                                         |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| No join request at gateway               | No induced power, low current, open USB supply, wrong band or disconnected antenna                              | Check conductor current, latch, 5 V supply, label band and SMA connection; inspect LED                        |
| Join request seen, no accept             | Wrong JoinEUI/AppKey, channel mask, replay counter or server profile                                            | Compare exact key rule and network-server logs; confirm the gateway receives the join on the correct band     |
| Device joins but current reads near zero | Clamp around both phase and neutral, partially closed latch, very low current or wrong CT model                 | Verify single conductor, latch click, minimum reporting current and actual clamp-meter reading                |
| Current is ten times too high/low        | Decoder uses the CT3xx ÷10 scaling or treats Ah as A                                                            | Use CT10x `04 98` UINT16 ÷100 and keep `03 97` Ah separate                                                    |
| LED changes to low-voltage state         | Current below minimum, faulty conductor, open latch, or revision-dependent low-voltage behaviour                | Inspect primary supply and latch; fit USB 5 V if low load is expected                                         |
| Alarms arrive but no periodic values     | Decoder maps only alarm payload format, or report interval is long                                              | Inspect raw frame types; alarm `84 99`/`89 67` and periodic `03/04/09/10` are distinct                        |
| Energy is wrong by voltage/PF factor     | Voltage or power factor left at default 1, wrong phase voltage basis or derived value compared with metered kWh | Enter actual line voltage and PF, document the calculation and compare over a known period                    |
| No response to downlink                  | Class A window missed, command length wrong or FPort not 85                                                     | Queue before an uplink; confirm FPort and exact payload; read back after the next frame                       |
| NTC temperature reads `FFFD`/`FFFF`      | Sensor over-range or collection failure, not a normal temperature                                               | Check cable, connector, range −20 to +100 °C and whether the NTC is actually fitted                           |
| Measurement drifts after installation    | Conductor heating, CT temperature, poor contact or load changes                                                 | Compare with independent meter at steady load; do not use NTC or CT reading as a certified thermal protection |
| Device stops after firmware change       | Behaviour changed between revisions; guide has conflicting low-voltage wording                                  | Record firmware, consult current guide and Milesight support; restore the last known-good configuration       |

### Frequently asked questions

**Which CT10x should I order for a 32 A circuit?** CT101 covers 100 A RMS and is the closest range; CT103 and CT105 also measure 32 A but have different wire holes and minimum currents. Check conductor diameter first, then choose the smallest primary rating that covers the maximum continuous current.

**Can CT101 or CT103 be separated from the transceiver?** Yes. The guide shows a detachable design and includes a 1 m extension cable for CT101/CT103. CT105 is the larger clamp design. Do not force a detachable connector or extend with an unapproved cable.

**Why does the device stop reporting on a low-current load?** Its induced-current supply needs a minimum current, which is 1.4–5 A depending on model and interval. Use regulated 5 V USB power for lower currents and record that supply in the asset register.

**Does `03 97` mean amps?** No. `03 97` is accumulated charge in Ah (UINT32 ÷100). Instantaneous RMS current is `04 98` in A (UINT16 ÷100). CT3xx uses different channels and scaling, so do not reuse the same parser.

**Is the kWh value a revenue-meter replacement?** No. It is calculated from accumulated Ah, configured voltage and configured power factor. With defaults of 1 it is only a rough derived number. Compare against an independent meter, state the inputs and never use it for billing without validation.

**Can I read local history after a network outage?** No local history is documented for CT10x. Use gateway/network-server buffering or an external data logger, and test the buffer.

**Can I connect the NTC and a 5 V USB supply at the same time?** The guide does not document a dual-purpose splitter. The USB-C port is described for power, configuration, console and the NTC sensor; ask Milesight before assuming simultaneous use.

**What does the alarm `84 99` versus `84 98` conflict mean?** The CT10x table and worked example disagree; the example uses `84 99` with ÷100 scaling. Capture the actual frame, verify with the installed firmware and Milesight decoder, and keep the raw bytes.

**Is the device outdoor-rated?** No. IP30 and an indoor use statement apply. Keep it in a dry distribution room or suitable enclosure.

![CT10x waveform sampling diagram](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ct10x/new/part5/smart-current-transformer-high-frequency.png)

_Current is sampled at up to 3.3 kHz to derive an RMS reading, which is not the same as a one-second LoRaWAN uplink. Image: Milesight._ ![Accumulated ampere hour at one-second interval diagram](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ct10x/new/part5/smart-current-transformer-cumulative-energy-reporting.png)

_Milesight's chart shows accumulated ampere-hours at a one-second interval: charge is integrated internally, then reported on the configured schedule. Image: Milesight._ ![Current threshold alert diagram](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ct10x/new/part5/smart-current-transformer-four-alert-types-1.png)

_A current threshold alert is raised when the measured RMS current crosses the configured maximum or minimum band. Image: Milesight._ ![CT10x installation in a distribution board](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ct10x/new/part6/smart-current-transformer-antenna-1.png)

_A clamp around a single phase conductor inside a distribution board, with the transceiver and I/O module shown in the circular inset. Image: Milesight._ ![CT10x external temperature sensor option](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ct10x/new/part6/smart-current-transformer-external-temperature-sensor.png)

_The optional USB-C NTC probe and 5 V USB supply: the probe reads conductor temperature at the termination. Image: Milesight._ ![CT10x fleet and BACnet integration diagram](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ct10x/new/part6/smart-current-transformer-fleet-management.png)

_A LoRaWAN gateway passing CT data to a BACnet controller or client for building-management integration. Image: Milesight._ ![CT10x industrial machinery monitoring](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/ct10x/new/part7/smart-current-transformer-industrial-facility.png)

_Industrial machinery monitoring: the family targets load and energy visibility on assets such as robot arms and conveyors. Image: Milesight._

### Official downloads and reference conflicts

| Official source             | Link                                                                          |
| --------------------------- | ----------------------------------------------------------------------------- |
| CT10x product page          | https://www.milesight.com/iot/product/lorawan-sensor/ct10x                    |
| CT10x datasheet             | https://resource.milesight.com/milesight/iot/document/ct10x-datasheet-en.pdf  |
| CT10x user guide            | https://resource.milesight.com/milesight/iot/document/ct10x-user-guide-en.pdf |
| Milesight decoder reference | https://github.com/Milesight-IoT/SensorDecoders                               |
| Milesight download centre   | https://www.milesight.com/iot/resources/download-center/                      |
| Milesight support portal    | https://support.milesight-iot.com                                             |

**Documented conflicts and gaps.**

1. **Low-voltage mode wording.** The user-guide revision history says the low-power mode was removed, but the LED table and settings note still describe a low-voltage state and reduced/stopped reporting. Treat behaviour as firmware-dependent and verify on the unit.
2. **Alarm channel/type.** The alarm table prints `84 98`, while the worked example prints `84 99` and decodes with ÷100. The CT3xx family uses `84 99` with ÷10. Confirm the actual frame and decoder for the installed firmware.
3. **Low-voltage alarm channel/type.** The table says `13 73`; the worked example says `13 75 01`. Capture and verify.
4. **Reporting-interval example byte order.** The guide example `ff8e001400` and narrative `1400=>0014=20minutes` are not a clean little-endian presentation. Use the current PDF's exact command and read back the applied interval.
5. **Threshold command encoding.** The CT10x `ff 06` example embeds alarm reporting times and interval in bytes 6–9 while separately documenting `ff 02` and `ff f2`. The CT3xx example leaves bytes 6–9 zero. Confirm model/firmware behaviour rather than assuming one encoding.
6. **No local-history section.** No storage/retransmission or `20 ce` history query is documented. Use server-side buffering and do not infer features from another Milesight sensor.
7. **No hazardous-area approval shown.** The datasheet lists CE, FCC and UL508; no ATEX/IECEx statement is present. Confirm with Milesight for any hazardous-area project.

### LoRaWAN identity, keys and network-server profile

CT10x is a **Class A LoRaWAN application endpoint** on **FPort 85**. The radio sleeps between uplinks; a downlink is delivered only in a receive window that follows an uplink. That single fact changes how a remote configuration change should be scheduled: queue it before a periodic battery/current report or press the button, then read the result back. Do not treat a command as applied simply because the network server accepted it into a downlink queue.

| Setting                | Documented value                                                              | What to verify                                                                                                                          |
| ---------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN version        | 1.0.2 and 1.0.3                                                               | Match the installed firmware and network-server profile; do not mix regional assumptions inside one gateway                             |
| Activation             | OTAA preferred; ABP supported                                                 | OTAA gives a unique key and replay protection. ABP is a controlled migration tool, not the recommended new-site default                 |
| JoinEUI / AppEUI       | `24E124C0002A0001`                                                            | Shared by the family; it is not the DevEUI                                                                                              |
| Application port       | `85` by default                                                               | Keep uplinks and downlinks on the same configured port; record any deliberate change                                                    |
| AppKey rule            | DevEUI + DevEUI on units produced since Q4 2025                               | Example: `24e1241234567890` twice. Earlier units used `5572404C696E6B4C6F52613230313823`; confirm the exact hardware revision           |
| ABP defaults           | NwkSKey and AppSKey use the legacy AppKey string                              | The default DevAddr is the 5th–12th digits of the serial number. Replace default session keys before production use                     |
| Regional variants      | CN470, IN865, RU864, EU868, US915, AU915, KR920 and AS923-1/2/3/4, as ordered | The radio band is a factory variant, not a software afterthought. Check the product label and gateway plan                              |
| Maximum transmit power | 16 dBm @868 MHz, 22 dBm @915 MHz, 19 dBm @470 MHz                             | Regional duty-cycle and dwell-time limits still apply; an antenna or placement fault is not repaired by raising power                   |
| Receiver sensitivity   | −137 dBm at 300 bps                                                           | Use as a link-budget input, then confirm RSSI/SNR and frame error rate on site                                                          |
| Antenna                | Internal antenna for WS101/WS156; external SMA for CT10x/CT3xx                | Never operate a CT transmitter with its SMA port open; fit the supplied stubby or approved magnetic antenna and leave a strain-free run |

**Channel selection matters.** On CN470, US915 and AU915, a Milesight gateway normally uses the eight-channel block indexed **8–15**. Enable the gateway's actual channel plan on the network server instead of publishing random channels. If the gateway log shows a join request but the server does not answer, inspect JoinEUI, AppKey, band, channel mask and replay counters. If there is no join request at the gateway, start with power, antenna connection, antenna orientation and coverage.

**Store identity before joining.** Photograph the label and transcribe DevEUI, model/order code, serial number, hardware revision, firmware revision and frequency band into the asset record. A batch spreadsheet is useful, but the secret-bearing columns must be restricted and the join keys must not be shared in chat or committed to source control. Change the default ToolBox password from `123456` to a unique value and record that change in the site's secret store.

### Electrical installation, power and measurement boundaries

CT10x is an **indoor, non-invasive CT clamp assembly** intended for a single insulated phase conductor unless a three-phase CT3xx kit is being installed. The clamp is not a substitute for a certified energy meter, a protective relay, a disconnect device or an arc-flash boundary. Installation and maintenance must be completed by a qualified electrical worker under the site's energised-work permit, risk assessment, PPE, insulated-tool and local electrical-code rules. If the site procedure does not permit work on an energised conductor, de-energise and prove dead before fitting the clamp; the product's non-invasive design does not override that procedure.

The transceiver is rated **IP30**, so keep it indoors in a dry cabinet, distribution room or equipment enclosure that does not expose it to water, condensation or dust ingress. The CT clamp orientation arrow, if printed, and the closed-latch click must be checked before recording a baseline. Put only one phase conductor through each CT window; do not pass phase and neutral together, and do not force a cable that exceeds the stated wire-hole diameter. Support the transceiver with its cable-tie holes or integrated mounting feature so that the weight of the CT lead and antenna does not pull on a terminal or connector.

**Sampling rate is not reporting rate.** The 3.3 kHz sampling figure describes how the CT waveform is reduced to an RMS current; it does not mean that CT10x sends a LoRaWAN uplink every second. Uplinks follow the configured reporting interval (`ff 8e`, 1–1440 minutes), and the higher minimum reporting current at a 1-minute interval (CT101 1.5 A, CT103 3 A, CT105 5 A) is the price of that cadence. If a platform needs sub-minute trend data, plan a different device or a gateway-side buffer rather than describing CT10x as a one-second logger.

Use the USB Type-C port for **5 V power** when the conductor current is below the published minimum reporting current. Confirm the supply is a clean regulated 5 V source and that the cable cannot be confused with the optional USB-C NTC sensor. When an NTC sensor is fitted, route the 1 m lead clear of sharp edges and hot terminals, strap its sensing end close to the conductor termination as instructed, and protect the cable from being used as a pull cord. NTC range is −20 to +100 °C with ±1% stated accuracy; the reading is wire temperature, not a substitute for a certified thermal-inspection programme.

The clamp's electrical insulation rating is a device specification, not permission to exceed the conductor voltage, current, frequency or pollution-degree limits of the enclosure. Check the label, the CT primary rating, the wire diameter and the conductor's actual RMS load. The induced-current supply is taken from the monitored phase; it does not make the primary circuit de-energised or touch-safe. Use a calibrated clamp meter or revenue-meter reference to check steady-state current after installation, while clearly separating that independent reading from the device's own decoded output.

### Commissioning a wired CT without guesswork

1. **Plan the electrical job first.** Confirm phase labelling, panel drawings, isolation/permit requirements, CT primary rating, wire diameter, available space, antenna position and USB-C accessibility. Decide whether the CT must be detached from the transceiver and whether a 1 m extension cable is required.
2. **Record the identity before fitting.** Photograph the product label and record DevEUI, serial number, model, hardware and firmware revision, frequency band and ToolBox password policy. Do not alter the CT wiring while the network server or decoder is unknown.
3. **Configure on the bench over USB Type-C.** Use Milesight ToolBox with the device type selected as General, connect at 5 V, read first, change the password, and write the LoRaWAN, reporting interval, cumulative-data, voltage, power-factor and threshold settings as one controlled block. Save a template named with model, band, date and firmware.
4. **Decide the cumulative quantity.** Kiloampere-hours report accumulated charge; energy consumption is calculated as `Ah × voltage × power factor`. If the site expects kWh, enter the actual line voltage and load power factor, or publish the default-1 calculation as an explicitly labelled estimate. Do not compare default kWh with a revenue meter without checking those inputs.
5. **Set the reporting cadence against the minimum current.** A 1-minute interval has a higher minimum reporting current than a 10-minute interval. If the load is lower, connect USB power or choose a larger CT. Log the selected interval and the expected uplink cadence before leaving the bench.
6. **Fit the CT and antenna, then verify induced power.** Close the latch fully, route the antenna clear of metal, and confirm the LED reaches the normal state after the conductor is energised. Fast red blinking indicates alarm/over-range and needs a reading; the low-voltage LED state means the harness or USB supply needs investigation.
7. **Join through a known-good gateway with the frame log open.** Compare the first basic-information packet with the label, confirm FPort 85, FCnt, RSSI/SNR, serial number, model-specific fields and the first periodic frame. Trigger a safe electrical test only where the site permit allows it; do not create a deliberate over-current event on a live system.
8. **Exercise the recovery and configuration paths.** Queue a harmless reboot (`ff 10 ff`), a query-periodic-report command and one readback after the next uplink. Check that the network server recognises the reboot, the report interval readback matches the intended value and alarms are routed to a separate stream.
9. **Hand over evidence.** Photograph the CT window, latch, phase label, transceiver mounting, antenna, NTC and USB cable dressing. Record the final settings and the independent clamp-meter baseline. Re-check the panel schedule and remove temporary test tags.

The most common mistake is to commission the radio before the electrical measurement is understood. A device that joins perfectly can still report a small fraction of the real current, the wrong cumulative unit or an alarm state caused by a latch that was not fully closed. Treat electrical acceptance and radio acceptance as two separate sign-offs.

### Decoder checklist specific to current, energy and alarm records

A current-transformer decoder must preserve semantics as well as numbers. Read the exact model table and keep the raw frame; the same channel/type number is not a global standard.

* **Use model-specific scaling.** CT10x reports RMS current on `04 98` as UINT16 ÷ 100 A and total current on `03 97` as UINT32 ÷ 100 Ah. CT3xx reports phase current on `04/06/08 99` as UINT16 ÷ 10 A, with total charge on `03/05/07 97`. A decoder copied between families will be wrong by a factor of ten or by a channel mismatch.
* **Keep phase labels explicit.** On CT3xx, `03 97`, `04 99`, `10 99` are phase A; `05 97`, `06 99`, `11 99` are phase B; `07 97`, `08 99`, `12 99` are phase C. Never sum channels until you have confirmed which CT was physically placed on which phase.
* **Reject sentinel values.** `FFFF` and `FFFFFFFF` can mean collection failure or saturation behaviour depending on the field; follow the guide. `FFFD` in temperature means over-range, not −0.3 °C. Publish null plus a reason and retain the raw hexadecimal bytes.
* **Separate totalised charge from instantaneous current.** `03 97` is accumulated ampere-hours, not amps. Energy `10 99` is kWh only when voltage and power factor are configured. Do not name a dashboard field `energy` before those inputs are verified.
* **Decode alarms as events.** A 7-byte current alarm carries maximum, minimum, latest current and a status byte; a status of `01`, `02`, `04`, `08`, `05` or `0a` means different things. Do not fold an alarm frame into the periodic series as if it were another sample.
* **Assert lengths.** Basic information, periodic data, threshold alarms, temperature alarms and low-voltage alarms have different lengths. Reject a truncated frame rather than guessing the last field.
* **Record firmware and guide revision.** The CT10x worked example itself prints `84 99` where the alarm table says `84 98`; a production decoder must resolve that discrepancy against the actual firmware and frame before mapping the value. Keep a regression vector for each field and document the resolution.
* **Never invent local history.** No `20 ce` storage section is documented for CT10x or CT3xx. If outage backfill is required, use gateway/network-server buffering, a store-and-forward gateway or an external data logger. Do not query `ff 68` merely because a different Milesight sensor supports it.
* **Preserve time semantics.** The device uplinks carry no documented per-sample Unix timestamp in these frames. Tag the server receive time, UTC offset, gateway and network metadata, and do not claim that a received time is a device timestamp.
* **Check rounding at the boundaries.** Displays should show at least one decimal for amps and two decimals for Ah/kWh where useful, while retaining the raw integer. A 1 mA resolution does not imply ±0.001 A accuracy.

### Power, firmware, lifecycle and records

CT10x and CT3xx are **self-powered from the monitored conductor** or from **5 V USB Type-C**. There is no replaceable battery and no published battery-life estimate. The practical power budget therefore starts with minimum current: CT101 needs 1.5 A at a 1-minute report interval and 1.4 A at 10 minutes; CT103 needs 3 A / 2.8 A; CT105 needs 5 A / 4.7 A. CT303 needs 3 A / 2.5 A; CT305 5 A / 4.5 A; CT310 10 A / 8.5 A. If the load can fall below those figures, use USB power or a smaller CT range and record the supply arrangement.

The revision history says the low-power operating mode was removed in V2.0, while the LED table and settings notes still describe a low-voltage mode. Treat this as firmware/revision-dependent: do not use LED colour alone to diagnose a revenue-metering problem. If the LED indicates low voltage, inspect the primary conductor current, latch closure, phase-A supply on CT3xx, USB cable and PSU before changing alarm thresholds.

Upgrade locally with ToolBox over USB Type-C where the guide provides the procedure, and by FUOTA when the deployed firmware and network server support it. Do not interrupt an upgrade, confirm power stability first and repeat the payload regression after the upgrade. Keep the installed firmware revision, guide revision, decoder commit and configuration template in the asset record. At decommissioning, remove the device and its keys from the network server, export the final configuration, erase site secrets and retain the inventory/evidence required by the site's retention policy.

### Downloads, revisions and validation trail

Use the official sources below as primary evidence. Confirm the revision printed on the first page, the model/order code on the label and the installed firmware before treating a command, threshold or measurement limit as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a packet and price to investigate, not the legal frequency band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the product page keeps both statements visible in its conflict notes. No hardware was tested here; every numerical result is documentary and should be repeated during bench and site acceptance.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [CT3xx](milesight-ct3xx-smart-current-transformer.md) · [WS101](milesight-ws101-smart-button.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
