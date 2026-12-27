---
description: >-
  Milesight WS523 smart portable socket guide: plug-in LoRaWAN switching in
  seven socket types from 10 A to 16 A, voltage, current, power and energy
  measurement, overcurrent alarm and protection, power-
keywords:
  - Milesight WS523
  - WS523 portable socket
  - WS523 smart plug
  - WS523 datasheet
  - WS523 user guide
  - WS52x smart portable socket
  - LoRaWAN plug socket
  - WS523 16A-EU
  - WS523 13A-UK
  - WS523 15A-US
  - WS523 16A-CN
  - WS523 payload decoder
  - WS523 downlink
  - power outage alert
  - overcurrent protection WS523
  - smart socket power measurement
  - Milesight WS series
  - OpenELAB wiki
---

# Milesight WS523 Smart Portable Socket: Plug-In LoRaWAN Switching, Power Measurement, NFC Configurati

{% hint style="info" %}
**The Milesight WS523 is the plug-in LoRaWAN socket of the WS52x family: a portable 100–250 VAC socket that adds remote and local switching, delay tasks, electrical measurement, overcurrent protection, multicast, Milesight D2D Agent operation and a capacitor-backed power-outage alert without any wiring. It is ordered in seven socket/current variants from `10A-AU` to `16A-EU`, reports voltage, current, power factor, active power and consumption at ±3 % typical and ±5 % maximum accuracy, and joins LoRaWAN as a fixed Class C end device configured over NFC in Milesight ToolBox, with an internal antenna, IP20 polycarbonate enclosure and a −20 to +60 °C indoor rating.**
{% endhint %}

### What the WS523 is — and what it is not

The WS523 is the portable member of the Milesight socket range. Where the WS513 is wired into a wall box, the WS523 is plugged into an existing outlet and the appliance is plugged into it. Milesight's current product page shows a CoWork-series smart portable socket, but the downloadable datasheet cover and order table name the model WS523 while the file names and the product-page specification heading use the family name WS52x. The datasheet, user guide and product page describe one device; the user guide carries the latest feature updates and revision history, while the datasheet gives the ordering matrix.

The socket is intended for indoor lights, fans, heaters, machines and other appliances that need switching by hand and also by schedule, dashboard, multicast command or a nearby Milesight sensor. It is a switched outlet with metering, not a universal power conditioner.

| Not this                                     | Consequence                                                                                                                                                                                       |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A wired in-wall socket                       | The WS523 plugs into an existing outlet and needs no electrician to connect a fixed circuit. Its current limit is set by the ordered socket/current variant and by the building outlet behind it. |
| A universal voltage converter                | Operating voltage is 100–250 VAC, 50–60 Hz; the device switches the supply but does not change its voltage or frequency.                                                                          |
| A dimmer or motor controller                 | The output is switched on or off. There is no phase-cut dimming, 0–10 V, DALI, soft start or variable-speed drive function.                                                                       |
| A multi-outlet power strip                   | One socket outlet is switched and measured. Plugging a strip into it multiplies the load and can exceed the rated current.                                                                        |
| A billing-grade energy meter                 | ±3 % typical and ±5 % maximum accuracy gives consumption awareness and scheduling feedback, not a reference instrument for tenant billing.                                                        |
| A gateway-free controller for other devices  | The device is a Milesight D2D **Agent only**. It receives D2D commands from a controller; it does not transmit D2D commands to other devices.                                                     |
| A socket for wet or outdoor locations        | IP20, −20 to +60 °C and 10–90 % RH non-condensing. It is not protected against rain, jets, condensation or dusty sites.                                                                           |
| A surge protector or UPS                     | The internal capacitor supports a power-outage alert on hardware V1.2 and later; it is not an energy store for continued appliance operation or a surge-protection rating.                        |
| A battery device                             | Mains powered from the socket it occupies. It has no battery and no battery-status uplink; the power-outage alert is a separate event frame.                                                      |
| A device that is always live after insertion | The guide says the socket switches on automatically when first plugged in, then the power button toggles supply. Confirm the state you want before connecting a load.                             |

### Order codes, packing and the model matrix

The OpenELAB retailer comparison workbook (18 December 2026 snapshot) carries one WS523 row:

| Workbook row | SKU           | Listing                                                 | Price (snapshot) |
| ------------ | ------------- | ------------------------------------------------------- | ---------------- |
| 120          | No SKU listed | Milesight WS523 LoRaWAN Smart Portable Socket (868 MHz) | €90.32           |

The row names the model and the 868 MHz band in the listing but gives no order code, and it prices the WS523 at the same €90.32 as the in-wall WS513 in row 119. The socket type and maximum current therefore cannot be inferred from the workbook. The official ordering table is the only place that maps the seven suffixes to Type A/B/E/F/G/I and to 10, 13, 15 or 16 A; confirm the exact part number before quotation.

| Model | PN suffix | Socket / region              | Maximum current |
| ----- | --------- | ---------------------------- | --------------- |
| WS523 | `16A-EU`  | Type F, EU standard          | 16 A            |
| WS523 | `10A-AU`  | Type I, AU standard          | 10 A            |
| WS523 | `13A-UK`  | Type G, UK standard          | 13 A            |
| WS523 | `15A-US`  | Type B, US standard          | 15 A            |
| WS523 | `10A-CN`  | Type A + Type I, CN standard | 10 A            |
| WS523 | `16A-CN`  | Type I, CN standard          | 16 A            |
| WS523 | `16A-FR`  | Type E, FR standard          | 16 A            |

The datasheet's electrical table also prints the generic formula "US-15A/EU-16A/AU-10A/UK-13A/CN-10A/CN-16A/FR-16A, etc."; the ordering table above is the finite list of seven PNs.

The packing list is **1 × WS523 socket, 1 × quick guide and 1 × warranty card**. There are no screws, no wall box and no external antenna — the antenna is internal. The device itself carries the plug, but the datasheet notes that the overall dimension figure excludes the plug.

| Item                     | Documented value                                                                                                                                                              |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Socket types             | Type F 16 A (`16A-EU`), Type I 10 A (`10A-AU`), Type G 13 A (`13A-UK`), Type B 15 A (`15A-US`), Type A+Type I 10 A (`10A-CN`), Type I 16 A (`16A-CN`), Type E 16 A (`16A-FR`) |
| Input voltage            | 100–250 VAC, 50–60 Hz                                                                                                                                                         |
| Measurement              | Voltage (VAC), current (mA), power factor (%), active power (W), power consumption (kWh)                                                                                      |
| Measurement accuracy     | ±3 % typical, ±5 % maximum; ±1 % customizable                                                                                                                                 |
| Radio                    | LoRaWAN and Milesight D2D, internal antenna                                                                                                                                   |
| Frequency bands          | CN470, IN865, RU864, EU868, US915, AU915, KR920 and AS923-1/2/3/4                                                                                                             |
| TX power and sensitivity | 16 dBm at 868 MHz, 22 dBm at 915 MHz, 19 dBm at 470 MHz; −137 dBm                                                                                                             |
| Network mode             | OTAA or ABP; fixed Class C                                                                                                                                                    |
| Configuration            | Mobile app over NFC, or downlink                                                                                                                                              |
| Power control            | Local button or remote command                                                                                                                                                |
| Advanced functions       | Delay switch, button lock, overcurrent protection and alarm, multicast, power-outage alert, Milesight D2D Agent                                                               |
| Indicator and button     | 1 × network/power LED; 1 × power button (on/off or reset)                                                                                                                     |
| Enclosure                | Polycarbonate UL94 V0, white; IP20                                                                                                                                            |
| Environment              | −20 to +60 °C; 10–90 % RH non-condensing                                                                                                                                      |
| Size and weight          | 110 × 62.3 × 34.6 mm (dimension figure excluding the plug); 117.5 g                                                                                                           |
| Approvals                | CE, FCC, RCM, SAA, UKCA; RoHS                                                                                                                                                 |

### Socket types, local control, outage alert and power measurement

The socket face is the only electrical interface. The appliance plugs into the WS523, the WS523 plugs into the wall, and the power button below the LED switches the socket output. The guide's setup sequence is explicit: **plug the WS523 into a wall socket and it switches on automatically; press the power button to supply power to the appliance**. For a heater or machine, decide at commissioning whether automatic energisation on insertion is acceptable, and use the "When Power is Restored" setting for behaviour after a mains interruption.

The single button does two jobs. A short press toggles the socket between supplying power and cutting it; holding the button for more than 10 seconds performs a factory reset and makes the LED blink quickly. The network-status LED blinks once when the device sends a join request and twice when the join succeeds. Network blinking appears only when the LED indicator is enabled and on, and the LED stops blinking after 32 failed join requests. The guide states that reset still works even when the button lock is enabled or the LED indicator is disabled, which is useful in the field and also means a locked public socket can still be reset by anyone who can reach the button.

The power-outage alert is a hardware-dependent feature. A capacitor keeps enough energy to transmit an alert when the supply is disconnected. The guide qualifies it as working **only with hardware version 1.2 and later**. Check the hardware version in the basic-information uplink or in ToolBox before promising outage events for a fleet; older hardware will not send `ff 3f ff` just because the mains fails.

The measurement block is the same five electrical quantities used across the WS mains family and is taken at the load terminals. It reports voltage in tenths of a volt, current in milliamps, power factor in whole per cent, active power in watts, and accumulated consumption in watt-hours. The guide lists accuracy as ±3 % typical and ±5 % maximum, with ±1 % available as a customisation. The reading is a monitoring signal for dashboards, schedules and anomaly rules. It is not a substitute for a calibrated meter when the figure will be used for billing or a regulatory claim.

### Uplink payloads: basic information, periodic report, socket change report and power-outage alert

The application port is 85 by default. Multi-byte data is little-endian. The guide's basic-information packet is sent whenever the device joins the network:

`ff0bff ff0101ff166762d21130962038 ff090100 ff0a0108 ff240000 ff30010a ff250000 ff2601`

| Field                  | Channel / type | Bytes | Example decoding                                             |
| ---------------------- | -------------- | ----- | ------------------------------------------------------------ |
| Power on               | `ff 0b`        | 1     | `ff` — the device is on                                      |
| Protocol version       | `ff 01`        | 1     | `01` = V1                                                    |
| Serial number          | `ff 16`        | 8     | `6762d21130962038` — 16 digits                               |
| Hardware version       | `ff 09`        | 2     | `0100` = V1.0                                                |
| Software version       | `ff 0a`        | 2     | `0108` = V1.8                                                |
| Overcurrent alarm      | `ff 24`        | 2     | byte 1: `00` disabled / `01` enabled; byte 2: threshold in A |
| Overcurrent protection | `ff 30`        | 2     | `01 0a` = enabled, 10 A                                      |
| Button lock            | `ff 25`        | 2     | `00 00` disabled, `00 80` enabled                            |
| Power consumption      | `ff 26`        | 1     | `01` enabled, `00` disabled                                  |

Two omissions matter for a shared parser. The WS52x basic-information table has **no TSL-version field `ff ff`** (the WS51x V1.1 guide adds one) and **no device-type field `ff 0f`** (the WS558 adds one). Do not make either record mandatory for this model. The button-lock value is the two-byte `00 80`, not a one-byte boolean.

**Periodic report** (default every 20 minutes, range 1–1080 minutes):

| Field             | Channel / type | Bytes | Encoding                            |
| ----------------- | -------------- | ----- | ----------------------------------- |
| Voltage           | `03 74`        | 2     | UINT16 ÷ 10, V                      |
| Active power      | `04 80`        | 4     | UINT32, W; 0 when the socket is off |
| Power factor      | `05 81`        | 1     | UINT8, %                            |
| Power consumption | `06 83`        | 4     | UINT32, Wh                          |
| Total current     | `07 c9`        | 2     | UINT16, mA                          |
| Socket status     | `08 70`        | 1     | `00` close, `01` open               |

Worked example: `087001 058164 07c90200 0374b208 068301000000 048001000000`.

| Record  | Bytes         | Decoding                     |
| ------- | ------------- | ---------------------------- |
| `08 70` | `01`          | socket open, supplying power |
| `05 81` | `64`          | power factor 100 %           |
| `07 c9` | `02 00`       | `00 02` = 2 mA               |
| `03 74` | `b2 08`       | `08 b2` = 2226 → 222.6 V     |
| `06 83` | `01 00 00 00` | 1 Wh = 0.001 kWh             |
| `04 80` | `01 00 00 00` | 1 W                          |

**Socket change report.** An immediate `08 70` packet is sent when the socket changes state:

| Byte | Meaning           |
| ---- | ----------------- |
| `00` | closed by command |
| `10` | closed by button  |
| `01` | opened by command |
| `11` | opened by button  |

The example `087011` decodes as "open by button". Preserve the provenance bit rather than reducing the byte to a boolean: `01` and `11` both mean the socket is supplying power, but only `11` tells you a person pressed the button. The state names follow the guide: "close" means the socket contacts are closed and power is supplied; "open" means the supply is cut.

**Power-outage alert.** The guide prints the frame `ff3fff` and describes the value as "Reversed". It is an event from hardware V1.2 or later when the mains supply is disconnected, supported by the internal capacitor. There is no accompanying timestamp or duration in the frame; timestamp it at the network server when it arrives. Because the value description is not explained, decode it as a power-outage event and do not infer more from `ff`.

### Downlink commands: socket control, general settings and delay tasks

All commands use application port 85 unless changed in ToolBox. **Socket control** uses channel `08` with no type byte and three data bytes:

| Function      | Channel | Bytes | Value                                       |
| ------------- | ------- | ----- | ------------------------------------------- |
| Socket status | `08`    | 3     | `0000ff` socket close, `0100ff` socket open |

The worked example `080100ff` opens the socket. Because there is no type byte, a decoder built around "channel, type, data" must special-case this record. The WS52x guide contains no "Socket Status Reverse" (`ff a5`) row; that command appears only in the WS51x guide and is not documented for the WS523.

**General settings** use the `ff` channel:

| Function                  | Channel / type | Bytes | Value                                                     |
| ------------------------- | -------------- | ----- | --------------------------------------------------------- |
| Reboot                    | `ff 10`        | 1     | `ff`                                                      |
| Report interval           | `ff 03`        | 2     | UINT16, seconds                                           |
| Overcurrent alarm         | `ff 24`        | 2     | byte 1: `00` disable, `01` enable; byte 2: threshold in A |
| Button lock               | `ff 25`        | 2     | `0000` disable, `0080` enable                             |
| Power consumption         | `ff 26`        | 1     | `00` disable, `01` enable                                 |
| Reset power consumption   | `ff 27`        | 1     | `ff`                                                      |
| Enquire electrical status | `ff 28`        | 1     | `ff`                                                      |
| LED indicator             | `ff 2f`        | 1     | `00` disable, `01` enable                                 |
| Overcurrent protection    | `ff 30`        | 2     | byte 1: `00` disable, `01` enable; byte 2: threshold in A |

Worked examples:

| Command             | Meaning                                                     |
| ------------------- | ----------------------------------------------------------- |
| `ff10ff`            | reboot the device                                           |
| `ff03b004`          | set the reporting interval to `04 b0` = 1200 s = 20 minutes |
| `ff24010a ff30010a` | enable overcurrent alarm and protection at 10 A (`0a`)      |
| `ff2f00`            | disable the LED indicator                                   |

**Task settings.** `ff 22` adds a one-shot delay task and takes four data bytes: byte 1 is `00`, bytes 2–3 are the delay in seconds (little-endian), and byte 4 is `10` for close or `11` for open. The device stores only one task; a later add command covers the previous task. `ff 23 00ff` deletes the task.

| Command        | Meaning                                     |
| -------------- | ------------------------------------------- |
| `ff22003c0011` | after `3c 00` = 60 seconds, open the socket |
| `ff2300ff`     | delete the delay task                       |

The delay task is a local one-shot, not a recurring schedule. Recurring time-of-day switching belongs in the network server, Milesight IoT Cloud or the Milesight Development Platform, because the device has one task slot and no documented clock-based scheduler command in the protocol chapter.

### LoRaWAN radio, network settings and the D2D agent role

The WS523 is a fixed Class C LoRaWAN end device with OTAA or ABP join, the default AppEUI (join EUI) `24E124C0002A0001`, application port 85 and LoRaWAN 1.0.2 or 1.0.3. Class C keeps RX2 open between transmissions, so a network server can deliver a downlink promptly; confirmed uplinks are acknowledged and resent once if no ACK arrives. The mains supply powers that continuous receive mode.

**Channel Mode and band selection are specific to this guide.** Channel Mode can be `Standard-Channel` (the band's full plan) or `Single-Channel` (uplinks on one selected channel only). The supported-frequency field accepts a channel list for CN470, AU915 and US915: `1,40` enables channels 1 and 40, `1-40` is a range, `1-40,60` adds one channel, `All` enables everything and `Null` disables everything. On US915 or AU915 with a Milesight gateway on default settings, use channel index 8–15. The band list includes CN470 here, unlike the WS51x in-wall socket, and the datasheet gives 19 dBm at 470 MHz alongside 16 dBm at 868 MHz and 22 dBm at 915 MHz.

**D2D is Agent only.** Enable D2D Agent, match the RX2 data rate and RX2 frequency to the controller, set the D2D key to the controller's (default `5572404C696E6B4C6F52613230313823`), then add up to **16 two-byte command rules**. The guide's example is receiving `1510` from a D2D controller and turning on the socket. The same limits apply to any controller in the range — a rule maps a 2-byte command to the socket action, and the device does not originate D2D traffic.

**Multicast.** Four multicast groups can be configured, each with an address and McNetSkey/McAppSkey pair. The guide's defaults for groups 1–4 are `…1823`, `…1824`, `…1825` and `…1826` on the same `5572404C696E6B4C6F526132303138` stem. Add the matching group on the network server, keep application ports aligned, then send the socket-control command to the group. Multicast is one-way: the socket does not report multicast reception, so periodic and change uplinks remain the confirmation path.

### Electrical limits, protection, outage behaviour and environmental envelope

The WS523 is rated at 100–250 VAC, 50–60 Hz and the maximum current is fixed by the ordered socket type: 10, 13, 15 or 16 A. The datasheet gives one current rating per variant and no separate inductive or capacitive figure, so motors, heaters, LED drivers and other high-inrush loads need engineering margin and a check that the wall outlet and circuit breaker behind the socket are at least as capable as the WS523 variant.

The guide exposes two overcurrent functions. **Overcurrent Alarm** sends socket status and electrical parameters when current reaches the configured threshold. **Overcurrent Protection** stops supplying power when current reaches the threshold. Both thresholds are in amperes. The guide adds a non-configurable fallback: even when alarm and protection are disabled, the socket stops supplying power when current exceeds the rated current by **30 %** and sends an alarm packet. For a 16 A variant that is 20.8 A; for a 10 A variant it is 13 A. This is a last-resort cutoff, not a substitute for a correctly sized breaker.

The power-outage alert and the "When Power is Restored" setting answer different questions. The alert reports that supply was lost (hardware V1.2 or later). On restoration the guide says the socket switches on or off according to the configured parameter. Test both with a planned outage: pull the socket from the wall or open the upstream breaker, watch for `ff3fff`, restore power, and confirm the appliance is in the intended state. Do not rely on the capacitor to keep a load running.

Environmentally the device is an indoor portable unit: IP20, polycarbonate UL94 V0, white, 117.5 g, 110 × 62.3 × 34.6 mm excluding the plug, −20 to +60 °C and 10–90 % RH non-condensing. Avoid bathrooms, kitchens with grease and steam, unheated outbuildings and anywhere the socket can be pulled out or splashed. The approvals listed are CE, FCC, RCM, SAA and UKCA, with RoHS for environmental compliance.

### Settings, thresholds and power-restore behaviour

ToolBox groups the configurable behaviour into reporting, LED, consumption recording, power-restore state, button lock, overcurrent alarm, overcurrent protection and password. The practical defaults and ranges are:

| Setting                          | Documented choice                  | Operational note                                                                           |
| -------------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------ |
| Reporting interval               | 20 minutes default, 1–1080 minutes | Every interval sends the electrical block and socket status; change reports are additional |
| LED indicator                    | Enable or disable                  | Disabling hides network blinks only while enabled; it does not block factory reset         |
| Power consumption recording      | Enable or disable                  | Disabling freezes the accumulated value rather than clearing it; use reset to clear        |
| When Power is Restored           | Configure on or off                | Must be tested with the actual load; not the same behaviour as first insertion             |
| Button Lock                      | Enable or disable                  | Stops the power button toggling the socket; reset still works                              |
| Overcurrent Alarm threshold      | Amperes, enable/disable            | Sends status plus electrical parameters at the threshold                                   |
| Overcurrent Protection threshold | Amperes, enable/disable            | Cuts supply at the threshold; the 130 % fallback still applies                             |
| Password                         | Change from `123456`               | Controls ToolBox access; record the owner                                                  |

The guide does not state a factory default for "When Power is Restored", so the safe commissioning step is to read the setting, write the required value, read it back, and include the choice in the asset record. Similarly, a threshold copied from another site may be wrong because it depends on the appliance and the socket variant.

### Network commissioning with NFC ToolBox

The WS523 can be fully configured before it is put into service. Plug it into a wall outlet, let it power up, install Milesight ToolBox on an NFC-capable Android or iOS phone, enable NFC, select NFC mode and hold the phone's NFC area to the device. Read, edit, write, then read again. Remove a thick case and move the phone away and back if the first read fails. The default password is `123456`; change it before handing the unit to a site team.

For network setup choose OTAA or ABP, select the band matching the gateway and enter the channel list if the region uses indices. OTAA is required for Milesight IoT Cloud and the Milesight Development Platform. Set the reporting interval, LED, power-restore choice, button lock and overcurrent thresholds, then write the settings. Press the power button to supply power to the connected appliance, and confirm the first basic-information and periodic packets arrive at the network server. The guide's LED patterns are the quickest bench check: one blink on join request, two on success, rapid blinking on a more-than-10-second reset hold, and no further network blinking after 32 failed join attempts.

The WS523 has no USB configuration port. NFC ToolBox and downlinks are the documented configuration paths. If a phone cannot read the unit, check that NFC is enabled, try a different phone position, take the case off the phone and ensure the device is powered. If the device will not join, check the band, channel mask, AppEUI and network server port before replacing hardware.

### Deployment, installation and site layout

Installation is deliberately simple: select the socket variant that matches the wall outlet and the appliance current, plug the WS523 into the wall, then plug the appliance into the WS523. Milesight's product page gives a LoRaWAN range of up to 2 km in urban areas and 15 km in rural areas, and the datasheet gives up to 15 km line of sight. Those are best-case figures. Keep the socket away from metal enclosures, metal-backed furniture and other obstructions, and confirm the gateway receives the join and periodic packets at the actual location.

The product page maps socket types to example markets: Type G for GBR, IRL, MLT, MAS and SIN; Type I for AUS, AGR, CHN and NZL; Type B for USA, MEX, CAN and JPN; Type F for Europe; Type E for FRA, BEL, POL, SVK and CZE; and Type A + Type I for China. Treat this as a selection aid, not a substitute for checking the actual outlet and the local electrical code. A Type A+Type I unit is not a universal adapter, and a 10 A variant cannot be treated as a 16 A unit because the plug fits.

Typical deployments are indoor lights, fans, heaters, vending equipment, chargers and small machines that already have a wall outlet. The socket is best where the appliance can be switched as a whole, the load is within the chosen rating and the outlet is accessible for the first NFC commissioning visit. For fixed lighting circuits, a wall switch or light controller may be the better product; for a wired receptacle, the WS513 is the in-wall alternative. Document which outlet and circuit each unit occupies as well as its DevEUI, because a portable device can be moved.

For load planning, use the ordered variant's current rating, not the maximum in the product family. Keep the wall circuit breaker, cable and outlet rating above the load, allow margin for inrush, and avoid daisy-chaining power strips. Confirm the outlet is earthed as required by local rules and that the appliance is suitable for switched supply — some compressors, laser printers and electronic loads should not be switched off without a controlled shutdown.

### Maintenance, firmware and reset

Firmware upgrade is performed in Milesight ToolBox App. The guide notes that the device cannot be operated during the upgrade and that only the Android version supports upgrade. Download firmware only from Milesight, record the software version before and after, and retest the socket from the button, a downlink and the periodic report. Do not remove power or break the NFC link during a write or upgrade.

Backup and restore are allowed only between devices of the same model and frequency band. In ToolBox, read the configured device, save the configuration as a template with Set Template, go to Device > Template and write it to the target. Templates can be exported as JSON and deleted. Keep the template out of shared folders because it contains keys and thresholds.

A factory reset is a hold of more than 10 seconds on the power button until the LED blinks quickly, or the Reset control in ToolBox. The guide says reset is unaffected by button lock and LED disable. A reset clears the join and configuration; re-commission, re-join and verify the power-restore and overcurrent settings afterwards. There is no battery or consumable to replace. An annual check should include a local button toggle, a remote toggle, a clamp-meter comparison of voltage and current, a look for heat or discolouration at the plug and outlet, and a read-back of the reporting interval, thresholds and template.

### Frequently asked questions

**Which socket type should I order?** Match the wall outlet: `16A-EU` Type F, `10A-AU` Type I, `13A-UK` Type G, `15A-US` Type B, `10A-CN` Type A+Type I, `16A-CN` Type I or `16A-FR` Type E. The workbook row does not name a type, so the exact PN must come from the supplier.

**What is the maximum load?** The ordered variant's current rating at 100–250 VAC, with no separate inductive rating in the datasheet. Size motors and LED drivers with margin and keep the outlet and breaker appropriate.

**Does the WS523 measure energy?** Yes: voltage, current, power factor, active power and accumulated consumption, with ±3 % typical and ±5 % maximum accuracy. It is not a billing meter.

**Can the WS523 control other D2D devices?** No. The advanced-features list says Milesight D2D Agent only. It receives up to 16 two-byte commands from a D2D controller; it does not originate commands.

**What is the difference between the WS523 and the WS513?** The WS523 plugs into an outlet, has seven international socket variants and a power-outage alert, and includes CN470. The WS513 is an in-wall 16 A socket with two Type F/E variants and no CN470 in its band list.

**What happens after a power cut?** On hardware V1.2 and later it can transmit `ff3fff`; on restoration the socket follows the "When Power is Restored" setting. Test the chosen state with the real load.

**Why did the socket stop at about 1.3 times its rated current?** The guide says the device cuts supply above rated current plus 30 % even when alarm and protection are disabled, and sends an alarm packet. That automatic limit is not documented as configurable.

**Can Button Lock stop a factory reset?** No. The guide explicitly says reset still works when button lock is enabled.

**Is there a `ff a5` socket-status-reverse command?** No such row appears in the WS52x guide. It is present only in the WS51x guide and is not defined.

### LoRaWAN Class C end-device architecture, mains switching and the data model

**WS523 is the plug-in socket of the WS52x family.** Milesight titles the documents WS52x and names the files `ws52x-*`, while the datasheet cover still reads WS523. Seven part numbers fix the socket type and current: `16A-EU` (Type F), `10A-AU` (Type I), `13A-UK` (Type G), `15A-US` (Type B), `10A-CN` (Type A + I), `16A-CN` (Type I) and `16A-FR` (Type E). Workbook row 120 lists no SKU at all — the suffix must be confirmed before quoting.

**A LoRaWAN switch is a relay with a radio, not a meter that happens to switch.** A sensor wakes, samples, decides and sleeps; a mains switch does the opposite. It is powered continuously, listens continuously (Class C) and switches a relay or solid-state output on command from a button, a downlink, a multicast group or a peer device. The measurements it reports — voltage, current, power factor, active power, consumed energy — are a by-product of the switching circuit, taken at the load terminals. Treat the product as a remotely operated relay with monitoring: size it by contact rating, wiring and duty cycle, and treat the numbers it reports as consumption awareness rather than as a certified billing meter.

**The status byte carries provenance, the measurement block is the family one.** `08 70` uses the same four codes as the WS513: `00` closed by command, `10` closed by button, `01` opened by command, `11` opened by button. Voltage `03 74`, active power `04 80`, power factor `05 81`, consumption `06 83` and current `07 c9` are identical in unit and scaling. `08 70` is one byte here; the WS558's two-byte `08 31` mask and the WS50x `08 29` bit pair are different layouts entirely.

| Layer             | What to verify                                                                       | Why it changes the result                                                                |
| ----------------- | ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| Switching element | Relay type, number of gangs, SPST contacts, resistive and inductive rating           | A 10 A resistive rating is not 10 A of LED-driver inrush, and gang totals are shared     |
| Measurement       | Voltage, current, power factor, active power, consumption; typical and maximum error | ±3 % typical and ±5 % maximum is energy awareness, not a reference instrument            |
| Local control     | Button action, LED indicator, button lock, reset lock, delay task                    | A local press changes the load without the network; the status report is the only record |
| Uplink payload    | Channel/type pairs, bit masks for each gang or output, byte order                    | The status record differs by model: `08 29`, `08 70` or `08 31`                          |
| Downlink control  | Command bytes, fixed lengths, allowed-control mask, Class C receive timing           | A short or over-long command is ignored; a masked bit is not switched                    |
| Mains boundary    | Neutral requirement, wire cross-section, back box, breaker, overcurrent threshold    | The device sits on 100–250 VAC wiring; a wiring error is a shock and fire risk           |

**The WS mains family shares one LoRaWAN dialect.** Every model in this batch is a fixed Class C end device with OTAA or ABP join, the default AppEUI (join EUI) `24E124C0002A0001`, application port 85 and selectable LoRaWAN 1.0.2 or 1.0.3. Confirmed uplinks are acknowledged by the network server and resent once when no ACK arrives, so duplicate payloads at the receiver are normal. Class C is the important difference from a battery sensor: the device keeps its RX2 receive window open whenever it is not transmitting, so the network server can deliver a downlink without waiting for an uplink-triggered window. The price is continuous listening current, which is why the family is mains-fed. The RX2 data rate and RX2 frequency set in ToolBox must match what the network server uses for downlinks; they are also the channel a Milesight D2D receiver listens on. The WS558 additionally reports its device type as `ff 0f` with value `02` for Class C; the other models in this batch do not include that field in their basic-information table.

**Uplink packets are typed hex records.** Each record is a channel byte, a type byte and N data bytes, with multi-byte integers little-endian. Channel `ff` carries device management: `ff 0b` power-on, `ff 01` protocol version, `ff 09` hardware version, `ff 0a` software version and `ff 16` serial number (8 bytes, 16 digits); the WS51x adds `ff ff` for the TSL version and the WS558 adds `ff 0f` for the device type. Load state is reported on its own channel/type pair — `08 29` on the WS50x wall switch, `08 70` on the WS51x and WS52x sockets, and `08 31` on the WS558 — and the bit layout differs by model. The electrical values use the same pairs across all four families: `03 74` voltage, `04 80` active power, `05 81` power factor, `06 83` power consumption and `07 c9` total current. A shared decoder can therefore cover the measurement block of every model in this batch, but not the status byte.

**Two frames, and one field the WS52x does not have.** The join packet is `ff0bff ff0101 ff166762d21130962038 ff090100 ff0a0108 ff240000 ff30010a ff250000 ff2601`-style WS51x/WS52x form — serial on the 8-byte `ff 16`, overcurrent alarm `ff 24`, protection `ff 30`, button lock `ff 25` and power consumption `ff 26` — but there is no `ff ff` TSL field and no `ff 0f` device type. The periodic example `087001 058164 07c90200 0374b208 068301000000 048001000000` gives socket open, PF 100 %, 2 mA, 222.6 V, 1 Wh and 1 W.

**Decode from bytes, not from names or assumptions.** The measurement block is uniform, so it is tempting to write one parser for everything. Do not extend that assumption to the status field. On the WS50x the status byte is a two-bit mask whose bit 1 exists only on the 2-gang WS502; on the WS51x and WS52x a single byte encodes four distinct events (close or open, by command or by button); on the WS558 the state is carried in the second byte of a two-byte record with the first byte always `00`. A decoder that reads the WS50x status as a boolean will silently miss the second gang, and one that reads the WS558 record as one byte will read the always-zero byte as "all off".

| Field             | Channel/type              | Encoding                   | Pitfall                                                                                         |
| ----------------- | ------------------------- | -------------------------- | ----------------------------------------------------------------------------------------------- |
| Voltage           | `03 74`                   | UINT16 ÷ 10, V             | `b2 08` is `08 b2` = 2226 → 222.6 V                                                             |
| Active power      | `04 80`                   | UINT32, W                  | listed in the table but omitted from some worked examples; do not assume the packet contains it |
| Power factor      | `05 81`                   | UINT8, %                   | `64` = 100 %, so the unit is one percent, not 0.1 %                                             |
| Power consumption | `06 83`                   | UINT32, Wh                 | `01 00 00 00` = 1 Wh = 0.001 kWh                                                                |
| Total current     | `07 c9`                   | UINT16, mA                 | `02 00` = 2 mA; the WS558 alarm example decodes `41 3f` as 16.193 A                             |
| Load status       | `08 29`, `08 70`, `08 31` | 1 or 2 bytes, mask or code | not interchangeable; use the per-model table on this page                                       |

**Status arrives in two shapes and both should be decoded.** A periodic report embeds the current state in the measurement packet; a status-change report is sent immediately when a button, a downlink, a task or the relay changes state, and on the WS50x it carries extra "changing" bits that mark which gang moved. A platform that decodes only the periodic packet shows the state up to one reporting interval late. Decode both, key the event on the status bytes, and de-duplicate the periodic copy against the change event that preceded it.

**Decoding and scaling rules.** The worked examples on this page are the unit tests for any decoder: feed the hex in and compare the decoded volts, watts, milliamps and watt-hours field by field. Handle unknown channel/type pairs by preserving the raw frame and logging it rather than dropping the packet. Milesight publishes decoder examples in the SensorDecoders repository, and the same payloads should decode identically on Milesight IoT Cloud, a third-party network server and a local decoder. Where a value is scaled, apply the divisor after assembling the little-endian integer, never to the individual bytes.

### Mains power, load ratings, protection and enclosure envelope

**The plug type sets the current.** 10 A on the AU and Type A + I CN parts, 13 A on the UK Type G, 15 A on the US Type B, 16 A on the EU Type F, CN Type I and FR Type E. The datasheet prints one figure per variant with no inductive or capacitive split, so motors, heaters and LED drivers need margin and a check that the wall outlet and breaker behind them are at least as capable. `ff 24` alarms and `ff 30` cuts at the configured amps; a fixed cutoff at rated current plus 30 % applies even with both disabled.

**The load is the specification.** A smart switch is bought for what it can carry, not for its radio. Milesight quotes separate resistive and inductive/capacitive ratings because the relay contact and the inrush behave differently: an incandescent or heater load is resistive, while LED drivers, drivers with capacitor input, motors, contactors and electronically ballasted luminaires present inrush current many times their steady value. The family also caps the total across gangs, so two 10 A circuits on one 2-gang switch are not allowed just because each gang alone would pass.

| Load question                  | What the official documents state                                                                                                                                                           | What it means on site                                                            |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Resistive rating               | WS50x 10 A per gang, total 10 A, max 1000 W per gang and 0–2000 W total; WS558 10 A per output (LN) or per switch (Switch type), total 16 A for the LN                                      | Sum the connected loads per gang and against the shared total                    |
| Inductive or capacitive rating | WS50x 5 A per gang, total 10 A; WS558 5 A per output (LN, total 16 A) or per switch                                                                                                         | LED fittings and motors belong in this column, not in the resistive column       |
| Socket rating                  | WS51x 16 A maximum (Type F or Type E, with safety door); WS52x by plug type from 10 A to 16 A                                                                                               | Never exceed the plug or socket type fitted, not the highest rating in the table |
| Neutral                        | WS50x is 3-wire, neutral required: the 2-wire variant listed in V1.1 of the guide was removed in V1.2 (January 2025)                                                                        | A switch box without a neutral cannot take a WS50x; check before ordering        |
| Overcurrent alarm              | WS51x and WS52x: `ff 24` enables an alarm and sets a current threshold in amps; WS558-LN closes all outputs and reports an alarm when current stays above 13 A for more than 30 s           | Set the threshold below the wiring's rating, not at the device maximum           |
| Overcurrent protection         | WS51x and WS52x: `ff 30` enables cutoff at a configured threshold; the guides add that even with the setting disabled the device cuts supply above rated current by 30 % and sends an alarm | Treat the hard cutoff as the last line of defence, not as the design limit       |

**No battery, but a mains-loss blind spot.** None of the wired models in this batch has an energy store, so none can report that mains has failed: when the supply goes, the device simply stops transmitting, and its silence looks identical to a radio or gateway fault. Of the five models only the WS523 has a documented power-outage alert (`ff 3f ff`, generated from a capacitor), and its guide restricts the feature to hardware version 1.2 and later. Plan mains-failure detection separately — on the gateway, on a UPS-backed controller, or on a sensor with its own battery — and do not read "last seen" as proof that the load is still energised.

**Thermal, enclosure and derating limits are indoor limits.** Every model in this batch is rated IP20 and indoor only, −20 to +60 °C with non-condensing humidity (0–95 % for the wall devices, 10–90 % for the WS523). Polycarbonate rated UL94 V0 is used for the WS50x, WS51x and WS52x enclosures; the WS558 uses creamy-white ABS. A relay dissipating heat inside a closed wall box runs hotter than the datasheet's ambient figure suggests, so do not fill a box with switches, keep the wires tidy and leave the ventilation the box was designed for. Mount away from metal objects and obstacles: the internal antenna sits behind the plastic, and a metal back box or a metal consumer unit will cost range.

**The one model with a mains-loss alert.** `ff 3f ff` reports that supply was lost, generated from a capacitor as the supply collapses; the guide restricts it to hardware version 1.2 and later. It is a single byte with the description “Reversed” and no further semantics, so test it with a real outage before depending on it. The “When Power is Restored” setting is separate and has no printed factory default: read it, write it, read it back.

**Envelope.** 110 × 62.3 × 34.6 mm excluding the plug, 117.5 g, polycarbonate UL94 V0, white, IP20, −20 to +60 °C, 10–90 % RH non-condensing. Packing list: 1 × WS523 socket, 1 × quick guide, 1 × warranty card — no screws, no wall box, no antenna. Approvals: CE, FCC, RCM, SAA and UKCA. It is a portable device: secure it where it cannot be pulled out or splashed.

**Isolation before anything else.** Milesight's safety instructions require installation and maintenance by a qualified service person in line with local electrical safety regulations, the breaker to be powered out during installation, no objects left inside the switch box and the device never modified. Switch the breaker off, lock or tag it, prove dead with a tester at the terminals you are about to touch, and work one conductor at a time. Re-energise only after the front panel is back on. A LoRaWAN switch is still a mains accessory: the radio does not reduce the voltage, the neutral requirement, the need for an earthed enclosure or the local rules on who may connect it.

### Commissioning: ToolBox over NFC (and USB on the WS558), LoRaWAN join and LED behaviour

**Plug in, then configure over NFC.** The socket must be powered from a wall outlet for ToolBox to read it: enable NFC, select NFC mode, Read, edit, Write, read back. The settings are the reporting interval (default 20 minutes, 1–1080), LED, consumption recording, power-restore state, button lock, the two overcurrent thresholds and the password — change `123456` before the unit is handed to a site team.

**ToolBox is the configuration surface.** Install the Milesight ToolBox app from Google Play or the Apple App Store on an NFC-capable phone, enable NFC and choose NFC as the mode. Hold the phone's antenna area against the device's NFC position, tap Read, and confirm the device information, data and settings load. Edit the settings, tap Write, then read again to prove the values were stored. Remove a thick phone case and, if the read fails, move the phone away and back before retrying. The default device password is `123456`; change it at first configuration and record who owns the new password. A lost password is a site visit to a switch on 230 V wiring. Configure the unit before it is screwed into the wall box where practical, and verify the write after the front panel is back on.

**Templates and firmware.** ToolBox can save the current configuration as a template (Set Template) and write that template to other units from the Device > Template page. Backup and restore are permitted only between devices of the same model and frequency band. Templates can be exported as JSON for a configuration repository and deleted when obsolete. Firmware upgrade runs from ToolBox with the firmware file downloaded from Milesight; the guide notes that the device cannot be operated during the upgrade and that only the Android version of ToolBox supports the upgrade function. Schedule upgrades as a change, not during the evening lighting schedule, and never interrupt the phone's NFC link while a write or an upgrade is in progress.

**Join the right network on the first attempt.** Select OTAA or ABP as required; OTAA is necessary when connecting to Milesight IoT Cloud or the Milesight Development Platform. Select the frequency band that matches the gateway, and on US915 or AU915 use channel indices 8–15 if the gateway is a Milesight gateway on its default settings. Check the channel index syntax if you type it by hand: `1,40` enables channels 1 and 40, `1-40` a range, `1-40,60` a range plus one channel, `All` every channel and `Null` none (which would silence the device). With ADR enabled the network server sets spreading factor, bandwidth and TX power; with ADR disabled the device sends at the spreading factor you choose and the TX power is defined by the LoRa Alliance. The default AppKey is the Device EUI repeated twice (for example `24e124123456789024e1241234567890`) for devices shipped since Q4 2025; earlier devices default to `5572404C696E6B4C6F52613230313823`. In ABP mode the default NwkSKey and AppSKey are the same legacy string and the default DevAddr is digits 5–12 of the serial number. Request a random AppKey from Milesight sales before purchase if the deployment policy requires unique keys.

**WS52x network settings.** Channel Mode is Standard-Channel or Single-Channel; the supported-frequency field takes `1,40`, `1-40`, `1-40,60`, `All` or `Null` on CN470, AU915 and US915, with 8–15 for a Milesight gateway on defaults. The band list is CN470, IN865, RU864, EU868, US915, AU915, KR920 and AS923-1/2/3/4, with 16 dBm at 868 MHz, 22 dBm at 915 MHz and 19 dBm at 470 MHz.

**Rejoin and confirm.** Rejoin mode is available in OTAA only: for reporting intervals of 35 minutes or less the device sends LinkCheckReq MAC packets every reporting interval or every double interval to validate connectivity and rejoins if there is no response; above 35 minutes it uses every reporting interval. The number of packets actually sent is the configured number plus one. Confirm the setting matches the network server's tolerance for MAC traffic before enabling it on a large fleet, and remember that a Class C device that has lost its join is still powered and listening, so a silent switch usually means a join or band problem rather than a flat battery.

**Button, LED and factory reset.**

**LED, button, reset.** One network/power LED (`ff 2f` `00` disable, `01` enable) and one power button that switches the socket and performs the reset. The button lock stops the button toggling the socket; the LED setting does not block a factory reset. Because the socket is unplugged to be moved, expect a rejoin: keep the AppKey and the template in the record so a moved unit can be recommissioned on site.

**After power is restored.** A mains switch has one setting a battery sensor never needs: what the relays do when the supply comes back. The guide calls this "When Power is Restored" on the WS50x, WS51x and WS52x and "The device returns to the power supply state" on the WS558; in each case the outputs follow the configured choice rather than an assumed default. Decide the choice per site before deployment — a circuit that comes back on after an outage is expected for lighting but not for a heater or a machine — write the decision into the commissioning record, and prove it with one planned power cut while someone watches the load.

### Downlink control, Milesight D2D and platform integration

**Socket control is `08` with three data bytes.** `080100ff` opens the socket, `080000ff` closes it. `ff 10 ff` reboots, `ff 03` plus UINT16 seconds sets the interval (`ff03b004` = 1200 s), `ff 24` alarm, `ff 25` button lock (`0080`), `ff 26` consumption recording, `ff 27 ff` reset, `ff 28 ff` enquire electrical status, `ff 2f` LED and `ff 30` overcurrent protection (`ff24010a ff30010a` = alarm and protection at 10 A).

**A Class C downlink does not wait for an uplink.** Unlike the battery sensors in earlier batches, this family keeps its RX2 receive window open whenever it is not transmitting, so the network server can deliver a queued command without waiting for the next report. Two conditions still have to be met. The network server must know the device is Class C, or it will hold the command back until the next uplink; and the RX2 data rate and RX2 frequency in ToolBox must match the server's receive parameters for the region, because a Class C device listens on RX2 only. When a command appears to do nothing, check in this order: the device is joined and reporting, the server has the device class as C, the RX2 settings agree, the application port is 85, and the command length matches the table exactly. After a configuration downlink, read the device back in ToolBox, or watch the next uplink for evidence.

**Format rules.** The application port is 85 by default and can be changed in ToolBox; keep it at 85 unless the network server requires otherwise. A command is a hex string in which the first byte is the channel and the second the type. Configuration and control commands use channel `ff` with the type listed in the guide for that model, except the relay control commands, which use channel `08` with no type byte at all (WS50x, WS51x and WS52x) or with a two-byte payload after the channel (WS558). Multi-byte values are little-endian and the byte count is fixed by the table, so `ff 03 b0 04` (1200 s) must not be sent as two or three bytes. Keep a written command log with the device EUI, the hex string, the time queued, the time it was sent and the observed result.

**One delay task. `ff 22` + `00` + UINT16 seconds + `10` close or `11` open** — `ff22003c0011` opens after 60 s, `ff 2300ff` deletes it, a second add overwrites the first. There is no “Socket Status Reverse” (`ff a5`) row in this guide: that command appears only in the WS51x document. Multicast supports four groups with the shared key stem (`…1823` to `…1826`) and an address per group.

**Decoding and platform integration.** **D2D agent only.** Enable D2D Agent, match RX2 data rate and frequency to the controller, set the shared key and add up to 16 two-byte command rules — the guide's example is receiving `1510` to turn the socket on. Decode `08 70` whole, add `ff 3f` as an optional event field (hardware V1.2 and later) and treat the absence of measurement records as the socket simply being closed.

| Integration decision | Recommended practice                                                            | Failure mode if skipped                                                     |
| -------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Device identity      | Key records by DevEUI or serial number, never by a mutable name                 | Duplicated or merged assets after a rename                                  |
| Port and payload     | Accept port 85 and decode by channel/type for the exact model and firmware      | Silent mis-scaling, for example a current read in amps instead of milliamps |
| Boot and join events | Treat basic information separately from load state                              | A rejoin counted as a switch event                                          |
| Retransmission       | De-duplicate on timestamp plus field set when confirmed uplinks repeat          | Inflated histories and false switch counts                                  |
| State model          | Store the command, the button press and the resulting status as separate events | An audit trail that cannot tell a remote command from a local press         |
| Retention and export | Keep raw hex alongside decoded values; define retention                         | Inability to replay a decoder fix over past data                            |
| Clock and time zone  | Normalise to UTC at ingest and display local time explicitly                    | Duty schedules and event logs that move by an hour at the clock change      |

**Decode defensively.** Preserve the raw frame, decode only fields present in the document for that model, and mark missing fields as missing rather than zero. Some values carry meaning only in combination: on the WS51x and WS52x a socket status of `11` means "open by button", not "open by command", and on the WS50x the change report sets a "changing" bit alongside the new state so that one event can report both gangs. A platform that flattens these bytes into a single on/off will lose the difference between a scheduled command and somebody pressing the wall button — the very difference most building audits ask for. Unit-test the decoder against the worked examples on this page before it meets a live device.

### Acceptance, maintenance, security and field support

**Acceptance: plug in a known load and prove the alert.** Confirm the join packet and serial, then press the button for `087011` and send `080100ff`/`080000ff` for `01`/`00`. Set `ff24010a ff30010a` and read them back. Then, on a unit at hardware V1.2 or later, remove power and confirm `ff3fff`, and restore it to check the power-restore choice. Record the socket type, current rating, thresholds, interval and the firmware of the unit tested.

**Maintenance is inspection, firmware and the evidence trail.** There is no battery to replace in this batch, so the routine check is physical and electrical: confirm the load still switches from the button and from a downlink, compare the reported voltage and current against a clamp meter, look for discolouration or a warm terminal, check that the front panel and the wall box are secure, and confirm the reporting interval is still what the record says. Re-read the device in ToolBox once a year and archive the template. When firmware changes, record the version before and after, retest one unit, and note in the asset record that the payload layout was re-verified.

**Maintenance.** Compare voltage, current and power against a clamp meter; check the plug pins, the outlet and the casing for heat or discolouration; confirm the thresholds and the power-restore choice still match the record; re-read the unit in ToolBox and archive the template. Because the device is portable, treat every unplugging as a change: verify the rejoin and the setting retention afterwards.

**Security and data protection.** Change the default ToolBox password `123456` on every unit and keep a record of the new one. Store AppKeys, NwkSKeys, AppSKeys, multicast keys and template JSON files as credentials, not as text files in a shared folder. Rotate keys through a documented process, revoke a device on the network server when it is retired, and remove its template from shared phones. Physical access matters as much as the keys: the button lock stops a passer-by from toggling the load or factory-resetting the device, and the reset lock stops accidental resets, but neither is a substitute for putting the device in a locked enclosure. Keep ToolBox and the firmware under a change process, download firmware only from Milesight, and avoid posting screenshots that show device EUIs, keys or live occupancy data in public tickets.

**Escalate with evidence, not adjectives.** A support request that states the model, order code, firmware version, DevEUI, gateway and network server, the exact uplink or downlink hex, the observed and expected result and the configuration screenshot will be resolved in one exchange. Check the simple causes first — join state, band and channel plan, application port, command length, button lock, overcurrent threshold, RX2 settings, power-restore state — and record what was already tried. Milesight lists a technical support mailbox, an online support portal and a resource download centre at the end of each user guide.

**Escalate with the frame.** State the model, the full part number (the suffix is the socket type), hardware and software versions, DevEUI, gateway, network server, the hex sent, the `08 70` or `ff 3f` byte received, the load and the thresholds. Milesight lists `iot.support@milesight.com`, support.milesight-iot.com and a resource download centre. Cite the `ws52x` file names when pointing at the official documents.

**A handover record for the asset register.** Record the site and room, the circuit the device controls and its load type and rating, the model and order code, DevEUI, serial number, firmware version, radio band and channel plan, network server and application, reporting interval, overcurrent alarm and protection thresholds, button lock and reset lock state, the power-restore setting, the RX2 and D2D settings if used, the mounting position, the installation date, the commissioning date, who owns the ToolBox password, the electrician who certified the wiring, and the last verified payload. That record is what makes an installation reproducible when the installer has moved on and when the next batch of identical units arrives.

![Milesight WS523 smart portable socket, front view](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws523/ws523-smart-portable-socket-1-small.png)

_The WS523 carries the plug, so it goes into an existing wall outlet: 110 × 62.3 × 34.6 mm excluding the plug, 117.5 g, polycarbonate UL94 V0, IP20. Image: Milesight._ ![Milesight WS523 smart portable socket, angled view](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws523/ws523-smart-portable-socket-2-small.png)

_The face carries the socket outlet, one power button and one network/power LED. The button switches the load and resets the device. Image: Milesight._ ![WS523 socket types](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws523/ws523-smart-portable-socket-type.jpg)

_Seven part numbers cover Type F, I, G, B, E and the CN Type A + I combination, at 10, 13, 15 or 16 A. Confirm the suffix — the workbook row carries no SKU. Image: Milesight._ ![WS523 remote control illustration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws523/ws523-smart-portable-socket-remote-control.jpg)

_A downlink on application port 85 switches the socket: `080100ff` opens it and `080000ff` closes it, on channel `08` with three data bytes. Image: Milesight._ ![WS523 time-based control illustration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws523/ws523-smart-portable-socket-time-based-control.jpg)

_The single delay task (`ff 22`) is a one-shot; recurring time-of-day switching belongs in the network server or Milesight IoT Cloud. Image: Milesight._ ![WS523 power consumption illustration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws523/ws523-smart-portable-socket-power-consumption.jpg)

_Voltage, current, power factor, active power and accumulated consumption are reported every 20 minutes by default, at ±3 % typical and ±5 % maximum accuracy. Image: Milesight._ ![WS523 overload protection illustration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws523/ws523-smart-portable-socket-overload-protection.jpg)

_Overcurrent alarm `ff 24` reports and overcurrent protection `ff 30` cuts supply at a configured amperage; a fixed 130 % cutoff applies even when both are disabled. Image: Milesight._ ![WS523 LoRaWAN connectivity illustration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws523/ws523-smart-portable-socket-lorawan.jpg)

_The socket is a fixed Class C end device with an internal antenna, OTAA or ABP join, port 85 and LoRaWAN 1.0.2 or 1.0.3. Image: Milesight._ ![WS523 NFC configuration, step 1](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws523/ws523-smart-portable-socket-nfc-configuration-1.png)

_Plug the socket in to power it, open ToolBox, enable NFC and hold the phone to the device: Read, edit, Write, read back. Image: Milesight._ ![Milesight WS523 smart portable socket](https://www.milesight.com/static/og/en/iot/product/lorawan-sensor/lorawan-smart-portable-socket-ws523.png)

_Milesight also documents the model as WS52x and names the files `ws52x-*`; the datasheet cover still reads WS523. Image: Milesight._

### Official downloads and reference conflicts

| Official source                                       | Link                                                                          |
| ----------------------------------------------------- | ----------------------------------------------------------------------------- |
| WS523 product page                                    | https://www.milesight.com/iot/product/lorawan-sensor/ws523                    |
| WS52x datasheet (covers WS523)                        | https://resource.milesight.com/milesight/iot/document/ws52x-datasheet-en.pdf  |
| WS52x user guide (covers WS523; V1.3, 9 January 2023) | https://resource.milesight.com/milesight/iot/document/ws52x-user-guide-en.pdf |
| Milesight SensorDecoders                              | https://github.com/Milesight-IoT/SensorDecoders                               |

**Documented conflicts and gaps.**

1. **The workbook row has no SKU.** Row 120 names the WS523 as an 868 MHz portable socket at €90.32 but does not give a socket-type/current suffix, so the datasheet ordering table cannot be used to identify the quoted unit.
2. **WS523 and WS52x are used for the same documentation.** The datasheet cover and order table say WS523, while the PDF filenames are `ws52x-*` and the product-page specification panel is headed "WS52x". Treat WS52x as the family file name, not a different order code.
3. **Power-outage alert is hardware-dependent.** The guide limits `ff 3f ff` to hardware version 1.2 and later, but the workbook and listing do not state a hardware revision.
4. **`ff 3f ff` is described only as "Reversed".** The guide does not explain the word or give a timestamp. Record it as a power-outage event and confirm semantics with Milesight before using it for critical alarms.
5. **No socket-status-reverse command.** The WS51x guide has `ff a5 01`; the WS52x guide omits it and defines no equivalent.
6. **The 130 % cutoff is not configurable.** Alarm and protection thresholds are configurable, but the fallback cutoff at rated current plus 30 % has no setting or downlink.
7. **No default is printed for power-restore behaviour.** The guide says the socket follows the parameter but does not state a factory default; read it in ToolBox and record the chosen value.
8. **Socket/current text is not exhaustive in the electrical table.** The electrical overview ends with "etc." while the order table lists seven PNs; use the PN table for procurement and check the label.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WS513 in-wall smart socket](milesight-ws513-in-wall-smart-socket.md) · [WS501 1-gang wall switch](milesight-ws501-smart-wall-switch.md) · [WS558 smart light controller](milesight-ws558-smart-light-controller.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
