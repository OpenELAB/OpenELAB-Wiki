---
description: >-
  Milesight WT102 self-powered LoRaWAN radiator thermostat guide: thermal energy
  harvesting from the radiator water, USB-C emergency charging and NTC probe,
  Class A or Class B work mode with multicast,
keywords:
  - Milesight WT102
  - WT102 energy harvesting
  - MIL-WT102-868
  - self-powered thermostat
  - LoRaWAN TRV
  - WT102 datasheet
  - WT102 user guide
  - WT102 payload
  - WT102 downlink
  - WT102 Class B
  - thermal energy harvesting
  - radiator thermostat
  - Milesight thermostat
  - WT10x
  - USB-C NTC probe
  - multicast LoRaWAN
  - WT102 schedule
  - valve adapter M30
  - Milesight radiator valve
  - OpenELAB wiki
---

# Milesight WT102 Self-Powered Smart Radiator Thermostat: Thermal Energy Harvesting, Class B Multicast

{% hint style="info" %}
**The Milesight WT102 is a LoRaWAN radiator thermostat that powers itself from the temperature difference between the radiator water and the room air. There is no battery to replace: a thermoelectric generator charges an internal energy store, USB Type-C is there for emergency charging and an optional NTC probe, and two +/- buttons plus a power button and a white LED display replace the numbered dial. It is an OTAA or ABP end device on FPort 85 whose work mode is selectable — Class A or Class B, fixed Class A outside the heating period — with multicast requiring Class B, one heating date period with up to 16 heating events, 1,000 local records, open-window detection, freeze protection, child lock, motor stroke calibration, NFC configuration through the Milesight ToolBox app and firmware update over the air.**
{% endhint %}

### What the WT102 is — and what it is not

The WT102 is the self-powered half of Milesight's radiator thermostat line. It screws onto an M30 × 1.5 mm radiator valve, or a Danfoss, Giacomini or M28 adapter, and does the job of the old wax head with three additions: it holds a schedule, it reports over LoRaWAN, and it can be told what to do from a network server. The difference from the WT101 is the power supply: there is no AA cell in the box. A thermoelectric generator converts the temperature difference between the water in the radiator and the air in the room into electrical energy, stores it, and the device runs from that store. The datasheet's "maintenance-free, self-powered by temperature difference" is true only while the radiator actually gets hot — the single fact that decides whether this is the right thermostat for a site.

It is also the model that can listen between uplinks: where the WT101 is fixed Class A, the WT102 can be put into Class B and negotiate ping slots, and Class B is a precondition for the multicast groups the guide documents. That, the USB-C NTC probe and 1,000 local records are what the extra price buys.

| Not this                              | Consequence                                                                                                                                                                                                                                                                       |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A battery thermostat                  | There is no cell to change; energy comes from the radiator-to-room difference and, in an emergency, from USB-C. A radiator that is never hot charges nothing, so a device on a heater that runs a few hours a day has a far smaller budget than the 3–12 % per day table implies. |
| A device that works from a flat state | The store ships partly charged. It will not power up after charging below 17 %, raises the low-energy alarm below 15 % and switches off at 0 %. Plan a USB-C charge before the first commissioning session.                                                                       |
| A fixed Class A device                | Class A and Class B are both selectable, but the mode is fixed to Class A during the non-heating period, and multicast needs Class B. A multicast site must be in Class B and inside its heating date period.                                                                     |
| A heat meter or an energy meter       | It reports ambient temperature, target temperature, valve opening and energy level — it does not measure flow or energy. It proves that a valve was driven, not how much heat passed.                                                                                             |
| A mains-powered fan coil thermostat   | The WT102 drives a radiator valve with a stepping motor. It has no relay, no fan output and no 0–10 V output; that is the WT30x family.                                                                                                                                           |
| A reference thermometer               | ±0.5 °C from 0 to 50 °C, and Milesight states the device is not intended as a reference sensor. Calibration is a one-value offset, not a certificate.                                                                                                                             |

### Order codes, packing and the model matrix

The OpenELAB retailer comparison workbook (18 December 2026 snapshot) carries one WT102 row:

| Workbook row | SKU             | Listing                                       | Price (snapshot) |
| ------------ | --------------- | --------------------------------------------- | ---------------- |
| 125          | `MIL-WT102-868` | Milesight WT102-868 Smart Radiator Thermostat | €139.11          |

The `-868` suffix is the EU868 band. The WT102 datasheet lists a wider spread of bands than the WT101: **IN865, RU864, EU868, US915, AU915, KR920 and AS923-1/2/3/4**, with 16 dBm at 868 MHz and 22 dBm at 915 MHz. Read the band from the label and from ToolBox rather than assuming the WT101's EU-only list. The price is a December 2026 retail snapshot of the thermostat only; the packing list below is what is in the box.

| Packing list item             | Quantity    | Notes                                                                        |
| ----------------------------- | ----------- | ---------------------------------------------------------------------------- |
| WT102 device                  | 1           | Stepping motor, LED display, power button, +/- buttons, NFC area, USB-C port |
| Theft-deterring kit           | 1           | Collar fixing the base plate                                                 |
| Quick guide and warranty card | 1 each      | —                                                                            |
| USB-C NTC sensor              | 1, optional | Only in listings that include it; the guide calls it optional                |

**Three things in that list deserve a second look.** There are no batteries, so the commissioning plan starts with a USB-C charge. The USB-C NTC sensor is marked **optional**: a site that needs the probe must order it explicitly. And the theft-deterring collar is in the box, screwed to the base plate before the head goes on.

| Property        | WT101                               | WT102                                                        |
| --------------- | ----------------------------------- | ------------------------------------------------------------ |
| Power           | 2 × 1.5 V AA (Li-FeS2 recommended)  | Thermal energy harvesting, USB-C emergency charge            |
| Work mode       | Class A, fixed                      | Class A or Class B; fixed Class A outside the heating period |
| Multicast       | Not documented                      | Up to four multicast groups, Class B required                |
| External sensor | Downlink-delivered temperature only | USB-C NTC probe plus downlink-delivered temperature          |
| Local records   | Not documented                      | 1,000 entries with retransmission                            |
| Bands           | IN865, RU864, EU868                 | IN865, RU864, EU868, US915, AU915, KR920, AS923-1/2/3/4      |

### Hardware: buttons, the LED display and the USB-C port

The WT102 is a longer, squarer head than the WT101, with a flat aluminium-faced panel. Around it:

| Element            | Documented behaviour                                                                                                                                       |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Display            | LED display with white light; normally off, woken by any button; shows ambient temperature, target temperature or valve opening plus the child-lock symbol |
| Power/reset button | Hold more than 3 s to switch on or off; hold more than 10 s to reset to factory defaults                                                                   |
| + / − buttons      | Adjust target temperature (0.5 or 1 °C per press by the resolution setting) or target valve opening (5 % steps in valve-opening mode)                      |
| NFC area           | Contact point for the Milesight ToolBox app, labelled on the top face                                                                                      |
| USB Type-C port    | Power supply, charging and the optional USB-C NTC sensor; under a dust cap                                                                                 |
| Vent holes         | Let room air reach the internal NTC so the ambient reading is timely and accurate                                                                          |
| Valve base plate   | Fits M30 × 1.5 mm directly; other valves use the metal adapters                                                                                            |
| Motor              | Stepping motor driving the valve pin; stroke learned by calibration and reported in raw counts                                                             |
| Temperature sensor | Internal NTC, −20 to +60 °C, ±0.5 °C from 0 to 50 °C, 0.1 °C resolution                                                                                    |
| Body               | 50 × 60 × 101.9 mm, PC and aluminium, white and silver; IP30                                                                                               |

**The button behaviour is not the WT101 knob's.** A short press on power only wakes the normally dark display; holding power more than 3 s switches the device on or off and more than 10 s resets it. The LED is the only local diagnostic without a phone: a circle while calibration runs, static for three seconds on success, two blinks on failure.

**The valve interface is the part that fails first in the field.** The base plate fits any M30 × 1.5 mm thread; everything else needs an adapter — Danfoss RA, RAVL or RAV, Giacomini, and the M28 group (Comap, Herz, TA, Markaryd) — with a direction arrow that lines up with the display. An adapter seated off the pin thread is the classic "motor runs but the radiator stays cold" report: calibration "succeeded" against the adapter's own play, and the pin never moved.

**The USB-C port does four jobs.** It supplies 5 V for bench work, charges the energy store, connects the optional NTC probe, and is the emergency path when the store has gone flat in summer. The probe's measuring component — marked blue on the drawing — goes as far from the radiator as possible so it reads room air, and the ambient temperature source must then be switched to "USB-C NTC Sensor" in ToolBox or by downlink: the device does not auto-detect it. Because a cable can be unplugged, the source has an offline timeout (1–1440 minutes, default 30) and an offline mode — keep status, close the valve, or switch back to the internal NTC (the default).

### Power: thermal harvesting, USB-C emergency charge and the energy-level ladder

The WT102's energy model is the most novel thing on this page, and the guide gives three separate tables for it. The harvesting rate depends on the temperature difference between the room and the water in the radiator:

| Ambient temperature | Radiator temperature | Difference | Charge level |
| ------------------- | -------------------- | ---------- | ------------ |
| 20 °C               | 40 °C                | 20 °C      | 3 % per day  |
| 20 °C               | 45 °C                | 25 °C      | 7 % per day  |
| 20 °C               | 60 °C                | 40 °C      | 12 % per day |

USB-C emergency charging gives 20 % in 30 minutes and 100 % in 6 hours 30 minutes. The energy-level ladder the firmware acts on is:

| Status                                                          | Energy level                                    |
| --------------------------------------------------------------- | ----------------------------------------------- |
| Fully charged                                                   | 100 %                                           |
| Low-energy alarm reported                                       | Below 15 %                                      |
| Power off automatically                                         | 0 %                                             |
| Power up after charging                                         | 17 %                                            |
| Force heating start, if enabled                                 | Below 10 %                                      |
| Force heating stop by adjusting the temperature control targets | Above 20 %                                      |
| Force heating stop automatically                                | Above 27 % — or immediately when powered by USB |

**Read the harvesting table as an energy budget, not a promise.** Three per cent per day at a 20 °C difference means an empty store needs a month of continuous heating to reach full, and the 12 % per day row assumes 60 °C water: a heat-pump installation at 35–40 °C flow sits near the bottom row. The guide's advice is to check the energy level in ToolBox and charge when it is low — a WT102 that spent the summer off a radiator reads low in September.

**Force heating answers a flat store.** Below 10 %, with force heating enabled, the device sends a force-heating start packet and opens the valve to at least 50 % so hot water runs through the radiator and the temperature difference appears. The guide is explicit that during force heating **temperature collection, temperature control and uplink/downlink all stop working** — the radiator is a charger, not a thermostat. It ends once the level passes 20 %, or automatically above 27 % or on USB power. Prerequisites: temperature control enabled and stroke calibration succeeded.

**The low-energy alarm has a quirk.** The guide says it is reported once per minute below 15 %, for a total of three reports — frames such as `08 0d` for 14 %, then silence. Do not build an alert that expects it to repeat while the level stays low; the energy level is in every periodic and historical record, so it is never invisible.

### Uplink payloads: basic information, the `0e` periodic records and the `ed` history frame

Every WT102 message is a sequence of command bytes and data on FPort 85, multi-byte parameters little-endian, exactly as the WT101's are — with one difference in scale: the WT102 reports temperatures as INT16 ÷ 100 (hundredths of a degree) in its data records, while its alarm frames use INT16 ÷ 10. A decoder written for the WT101's ÷10 records will read 24.03 °C as 2.403 °C.

**Basic information packet.** Sent after the device joins as "four reports" rather than one, and includes a device-request record reported only after a reset.

| Command | Item           | Bytes | Value                                                       |
| ------- | -------------- | ----- | ----------------------------------------------------------- |
| `df`    | TSL version    | 1 + 2 | e.g. `01 00` = V1.0                                         |
| `ee`    | Device request | 1     | Report only after reset                                     |
| `db`    | Serial number  | 1 + 8 | 16 digits                                                   |
| `da`    | Device version | 1 + 8 | Hardware (2 B) + software (2 B) + `00000000`                |
| `d9`    | OEM ID         | 1 + 2 | 4 digits                                                    |
| `c8`    | Device status  | 1 + 1 | `00` off, `01` on                                           |
| `cf00`  | Work mode      | 2 + 1 | `00` Class A, `01` Class B, `02` Class C, `03` Class C to B |

Milesight's example, `df0100 ee db6527f41809380000 da0100010100000000 d90000 c801 cf0001`, decodes as TSL V1.0, a reset-request record, serial `6527f41809380000`, hardware V1.0, software V1.1, OEM `0000`, device on, and work mode `01` = **Class B**. The work-mode byte is the one to check after commissioning: it is the device's own statement of the class it is operating in, and it reads `00` during a non-heating period even when the configured mode is Class B.

**Periodic data packets.** Four record shapes, chosen by the active control mode. The command word is two bytes (`0e` plus a sub-type) and the payload follows immediately.

| Record                        | Command | Bytes | Fields in order                                                                                                  |
| ----------------------------- | ------- | ----- | ---------------------------------------------------------------------------------------------------------------- |
| Non-heating report            | `0e00`  | 2 + 2 | Target valve opening (UINT8, %), energy level (UINT8, %)                                                         |
| Automatic temperature control | `0e01`  | 2 + 6 | Ambient temperature (INT16 ÷ 100), current valve opening (%), target temperature (INT16 ÷ 100), energy level (%) |
| Valve opening control         | `0e02`  | 2 + 5 | Ambient temperature, current opening (%), target opening (%), energy level (%)                                   |
| Integrated control            | `0e03`  | 2 + 7 | Ambient temperature, current opening (%), target temperature, target opening (%), energy level (%)               |

**Worked examples.** `0e006464` is the non-heating report: target opening `64` = 100 %, energy `64` = 100 %. `0e016309006c0764` is automatic control: ambient `63 09` = 0x0963 = 2403 → 24.03 °C, current opening `00` = 0 %, target `6c 07` = 0x076c = 1900 → 19.00 °C, energy `64` = 100 %. `0e026309003264` is valve opening control: 24.03 °C, 0 % current, `32` = 50 % target opening, 100 % energy. `0e036309006c073264` is integrated control: 24.03 °C, 0 % current, 19.00 °C target, 50 % target opening, 100 % energy.

**Three details that break bad decoders.** The temperature is INT16 ÷ 100, so `63 09` is 24.03 °C. The record is positional, so branch on the `0e` sub-type rather than searching for command bytes. And the opening fields are percentages: raw stroke and position counts live only in the calibration packet.

**Historical periodic data.** When retransmission fires, the device sends `ed 01` + a 4-byte Unix timestamp (seconds) + the same data items the periodic record carries, each with its own command byte: `00` energy level (%), `01` ambient temperature (INT16 ÷ 100; `8000` disabled, `8001` collection failure, `8002` over-range, `8003` under-range), `04` current valve opening (%), `06` target temperature (INT16 ÷ 100), `07` target valve opening (%). The guide's example, `ed01fd605b69019b0a04000064063a07`, is timestamp `695b60fd` = 1767596285 s, ambient `9b 0a` = 0x0a9b = 2715 → 27.15 °C, opening 0 %, energy `64` = 100 %, target `3a 07` = 0x073a = 1850 → 18.5 °C.

**Alarm and calibration packets.**

| Record                   | Command | Content                                                                                                                                                                    |
| ------------------------ | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Low energy alarm         | `08`    | Energy level %; example `080d` = 14 %                                                                                                                                      |
| Temperature alarm        | `09`    | `10` below dismiss, `11` below threshold, `12` above dismiss, `13` above threshold; ambient temperature INT16 ÷ 10; example `09139e0a` = above threshold at 27.18 °C       |
| Freeze protection alarm  | `0a`    | `20` release, `21` alarm; ambient temperature INT16 ÷ 10; current valve opening                                                                                            |
| Force heating alarm      | `0b`    | `20` exit, `21` start; ambient temperature INT16 ÷ 10; current valve opening; energy level %; example `0b209b0a0064`                                                       |
| Open window alarm        | `0d`    | `20` release, `21` alarm; `00` window close, `01` window open; ambient temperature INT16 ÷ 10                                                                              |
| Motor stroke calibration | `05`    | `00` not calibrated, `01` success, `02` over-range, `03` temperature control disabled, `04` uninstall; then `02` total motor stroke (UINT16), `03` motor position (UINT16) |

The calibration examples are what a successful installation reports: `0501024009` is result `01` success and total motor stroke `40 09` = 0x0940 = 2368; `0502` is result `02` over-range — the valve's travel is outside what the motor can learn, which in practice means the adapter is wrong or the pin is stuck. The valve-opening percentage and the raw stroke counts are different numbers in different packets, and only `05` carries the counts.

### Downlink commands: general setting, temperature control, calibration, threshold and schedule frames

Downlinks use the same command grammar on FPort 85. A command that needs confirmation is answered with **`ef` + one result/length byte + the echoed command**, where the high nibble is the result code — `0` success, `5` parameter error, `7` execute error, `10` association error — and the low nibble is the command length.

**General setting.**

| Item                                             | Command                          | Content                                                                                                                                                                                                                                   |
| ------------------------------------------------ | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Temperature unit                                 | `60`                             | `00` °C, `01` °F                                                                                                                                                                                                                          |
| Ambient temperature source                       | `6100` / `6101` / `6102`         | `6100` internal NTC; `6101` USB-C NTC; `6102` LoRa downlink. The two external sources add an offline timeout (UINT16 minutes, 1–1440, default 30) and an offline mode: `00` keep, `01` close valve, `02` switch to internal NTC (default) |
| Ambient temperature                              | `5b`                             | INT16 ÷ 100, −20 to 60 °C; valid only when the source is "LoRa downlink"                                                                                                                                                                  |
| Ambient temperature display                      | `62`                             | `00` disable, `01` enable                                                                                                                                                                                                                 |
| Heating date                                     | `6300`                           | Start month, start day, end month, end day                                                                                                                                                                                                |
| Heating-period interval                          | `6301`                           | Byte 1 `01`; UINT16 minutes, 5–1440, default 10                                                                                                                                                                                           |
| Non-heating-period interval                      | `6302`                           | Byte 1 `01`; UINT16 minutes, 5–1440, default 1440                                                                                                                                                                                         |
| Non-heating valve status                         | `6303`                           | `00` fully close, `01` fully open                                                                                                                                                                                                         |
| Child lock                                       | `6a`                             | Byte 1 `00`/`01`; byte 2 `01` system on/off, `02` temperature +/-, `03` all                                                                                                                                                               |
| Time zone                                        | `c7`                             | INT16 ÷ 60, hours                                                                                                                                                                                                                         |
| Daylight saving time                             | `c6`                             | Enable; bias in minutes; start and end as month, week/day byte, minutes                                                                                                                                                                   |
| Data storage, retransmission, query interval     | `c5`                             | Byte 1 `00` storage, `01` retransmission (byte 2 `00` disable, `01` enable), `02` retransmission interval (UINT16 s, 30–1200, default 600), `03` query report interval (UINT16 s, 30–1200, default 60)                                    |
| Reboot / enquire / sync / rejoin / clear history | `be` / `b9` / `b8` / `b6` / `bd` | No payload                                                                                                                                                                                                                                |

**Worked general commands.** USB-C NTC with a 20-minute timeout and "keep current status" is `6101140000` (`14 00` = 20 minutes, then `00`); reboot is `be`; a 20-minute heating interval is `6301011400`; UTC−4 is `c710ff` (0xff10 = −240; −240 ÷ 60 = −4); and a European DST rule — last Sunday of March to last Sunday of October, 01:00, bias 60 minutes — is `c6013c03573c000a573c00`, where `3c` is the bias, `03` March, `57` week 5 weekday 7, `3c 00` 60 minutes.

**Temperature control.**

| Item                          | Command  | Content                                                                                                              |
| ----------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------- |
| Temperature control           | `6500`   | `00` disable, `01` enable                                                                                            |
| Target temperature resolution | `6501`   | `00` 0.5 °C, `01` 1 °C                                                                                               |
| Minimum target range          | `6504`   | INT16 ÷ 100 °C, 5–35                                                                                                 |
| Maximum target range          | `6505`   | INT16 ÷ 100 °C, 5–35                                                                                                 |
| Automatic temperature control | `650600` | Target INT16 ÷ 100 °C; `650600d007` = 20 °C                                                                          |
| Valve opening control         | `650601` | Target opening UINT8 %                                                                                               |
| Integrated control            | `650602` | Target temperature INT16 ÷ 100 °C                                                                                    |
| Target temperature            | `5a`     | INT16 ÷ 100 °C; automatic or integrated mode; `5ad007` = 20 °C                                                       |
| Valve opening                 | `59`     | UINT8 %; valve-opening or integrated mode                                                                            |
| Target change report          | `6f`     | `00` disable, `01` enable                                                                                            |
| Open-window detection         | `66`     | Enable; cooling rate INT16 ÷ 100 (2–10); valve status `00` unchanged / `01` close; stop time UINT16 minutes (1–1440) |
| Open-window alarm             | `5d`     | `00` release, `01` trigger                                                                                           |
| Freeze protection             | `68`     | Enable; threshold INT16 ÷ 100 °C (1–5)                                                                               |
| Force heating                 | `69`     | `00` disable, `01` enable                                                                                            |

**Calibration, threshold and schedule.**

| Item                     | Command                       | Content                                                                                                                                                                      |
| ------------------------ | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Motor stroke calibration | `58`                          | —                                                                                                                                                                            |
| Query motor stroke       | `57`                          | —                                                                                                                                                                            |
| Effective stroke         | `6b`                          | UINT8 %                                                                                                                                                                      |
| Temperature calibration  | `6c`                          | Enable; INT16 ÷ 100, −60 to 60 °C; `6c01e2ff` = −0.3 °C                                                                                                                      |
| Temperature threshold    | `6d`                          | Enable; `01` below, `02` above, `04` within; min and max INT16 ÷ 100 (−20 to 60); `6d01020000c409` = above 25 °C                                                             |
| Schedule event           | `6e` + event ID + sub-command | `00` enable; `01` time 0–1439 min; `02` repeat bitmask; `03` mode `00` automatic / `01` valve / `02` integrated; `04` target; `05` valve opening %; `09` interval 5–1440 min |
| Delete schedule event    | `5e`                          | Event ID 0–15; `ff` deletes all                                                                                                                                              |

**Worked calibration and schedule frames.** `58` runs the stroke calibration and the device answers with the `05` packet above; `57` queries it — the guide's reply `024009031605` prints total motor stroke 0x0940 = 2368 and motor position 0x0516 = 1302. A −0.3 °C calibration offset is `6c01e2ff` (`ff e2` = −30). The schedule example `6e0000016e000158026e0002506e0003026e0004d0076e00090500` adds event ID `00`: enabled, start `58 02` = 600 minutes = 10:00, repeat `50`, mode `02` integrated control, target `d0 07` = 20 °C, interval `05 00` = 5 minutes. The repeat bitmask `50` is decoded differently in the two WT10x guides — see the conflict notes.

**Historical data query.** The device returns stored data for a time point (`ba` + 4-byte Unix timestamp) or a range (`bb` + start and end timestamps, 8 bytes; example `bb44605b699c625b69`), and stops on `bc`. The reply is the `ed 01` frame above, a maximum of 300 records per range query, and a time-point query returns the closest record within ± the reporting interval. Two prerequisites: the device clock must be right and data storage must be enabled. The spacing of the reply records is set by `c5` `03`, default 60 s.

### LoRaWAN radio: Class A or Class B, ping slots, multicast and the AppKey rule

| Parameter             | Documented value                                                                                         |
| --------------------- | -------------------------------------------------------------------------------------------------------- |
| Join                  | OTAA or ABP                                                                                              |
| AppEUI                | `24E124C0002A0001`                                                                                       |
| Application port      | 85 (configurable)                                                                                        |
| AppKey (OTAA)         | Device EUI twice since Q4 2025; earlier devices `5572404C696E6B4C6F52613230313823`                       |
| ABP session keys      | NwkSKey and AppSKey `5572404C696E6B4C6F52613230313823`; DevAddr = 5th to 12th digit of the serial number |
| LoRaWAN version       | 1.0.2 or 1.0.3                                                                                           |
| Work mode             | Class A or Class B; fixed Class A during the non-heating period                                          |
| Ping slot periodicity | Default 32; smaller values cost more power                                                               |
| Multicast             | Up to four groups; Class B is a prerequisite                                                             |
| TX power              | 16 dBm at 868 MHz, 22 dBm at 915 MHz; sensitivity −137 dBm                                               |
| ADR                   | On by default; if disabled the device transmits at the chosen spread factor                              |
| Rejoin mode           | OTAA; the configured detection signals plus one are sent                                                 |
| Confirmed mode        | Off; the device resends once if no ACK arrives                                                           |

**Class B is the reason to choose a WT102 over a WT101 in a block of flats.** A Class A thermostat hears a command only after its next uplink, so on a ten-minute interval a setpoint change can sit for ten minutes. A Class B device opens a scheduled ping slot — "Ping Slot Periodicity", default 32 — and receives there without waiting for an uplink. It costs power, the work mode drops to Class A outside the heating period, and the network server must be configured for Class B or the device simply behaves like Class A.

**Multicast is a Class B feature here.** The device supports up to four groups, each with an 8-digit multicast address, an McNetSKey, an McAppSKey, a ping slot periodicity, a data rate and a frequency; the default keys are the shared string with the last byte stepping from `23` to `24`, `25` and `26` for groups 1 to 4. Prerequisites: Class B work mode, the same application port on every device in the group, the group configured in ToolBox over NFC, and the same group added on the network server (on a Milesight gateway: Network Server → Multicast Groups → Add). One downlink is heard by every grouped device — how a hundred flats get a schedule change in one frame, and how a mistyped group address changes a hundred setpoints at once.

**The AppKey is the first thing to get wrong.** As on every Milesight model in this batch, the default since Q4 2025 is the Device EUI written twice, and older units — and older guide revisions — expect the shared string. Read the Device EUI in ToolBox and try the EUI-derived key first; Milesight also supplies device EUI lists and random AppKeys before purchase, the cleanest route for a fleet.

**Time is a payload in its own right.** The WT102 accepts a time zone (`c7`), a daylight-saving rule (`c6`) and a "sync time from the LNS" command (`b8`), and on LoRaWAN 1.0.3 it can ask the network server for the time. Set the zone explicitly — a count of minutes around UTC, so UTC−4 is `c710ff` — then verify the rule at the changeover, because the `ba` and `bb` time queries are only as good as the device clock.

### Settings, thresholds and the 16-event heat schedule

The settings live in two places: ToolBox over NFC, and downlink commands for everything the schedule needs to change remotely. They group as general settings (unit, ambient source, display, heating date, intervals, non-heating valve status, child lock, time zone, DST, storage and retransmission), temperature control, calibration, threshold and schedule.

**The heating date is one period, not per-day programming.** A single start and end (month and day) defines the heating season. Inside it the heating-period interval defaults to 10 minutes; outside it the non-heating interval is 1440 minutes (once a day) and the non-heating valve status decides whether the valve is fully closed or fully open. That pairing — long interval, closed valve, fixed Class A — is a winter-only installation's normal state for seven months of the year.

**The 16 events.** Each is a row with an enabled flag, a start time in minutes after midnight, a repeat-day bitmask, a control mode, a target temperature, a target opening and its own reporting interval. The control mode is one of three — automatic temperature control, valve opening control, or integrated control — which is the difference from the WT101's simpler automatic-or-opening choice.

| Mode                          | What the device controls                                                              | What the uplink reports                                              |
| ----------------------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Automatic temperature control | Ambient temperature against a target; the valve opens and closes as the error demands | `0e01`: ambient, opening, target, energy                             |
| Valve opening control         | A fixed valve opening percentage, regardless of temperature                           | `0e02`: ambient, opening, target opening, energy                     |
| Integrated control            | Target temperature and a target valve opening together — the opening caps the valve   | `0e03`: ambient, opening, target temperature, target opening, energy |

**The temperature threshold is its own alarm.** Command `6d` sets an enabled condition (`01` below, `02` above, `04` within) and a minimum and maximum threshold in hundredths of a degree, −20 to 60 °C; `6d01020000c409` enables an alarm above 25 °C. The alarm is the `09` record, and its levels are hysteretic: `11` and `13` are the alarm states, `10` and `12` the dismiss states as the temperature returns. It suits a plant room or a cold store; it is not a thermostat setpoint.

**Open-window detection** is a cooling-rate detector: when the room temperature falls faster than the configured rate (2–10), the device can close the valve for a stop time (1–1440 minutes) and reports `0d`. **Freeze protection** (`68`) opens the valve below a 1–5 °C threshold and reports `0a`. **Child lock** (`6a`) locks the power button, the temperature buttons, or both.

### Commissioning: NFC ToolBox, stroke calibration and the verification pass

The WT102 has no display menus and no knob: everything is configured with the **Milesight ToolBox app over NFC**, phone against the NFC area on the top face, or by downlink. The default ToolBox password is `123456`; change it at commissioning and record the new one.

1. **Charge it first.** If the energy level is low, connect USB-C: 30 minutes gets about 20 %, 6 hours 30 minutes 100 %, and the device will not power up after charging until it passes 17 %. A bench session that begins with a flat store ends with a flat device.
2. **Read the device over NFC and configure the join.** Set the join type (OTAA or ABP) and the supported frequency, which must match the gateway. For OTAA the AppKey follows the rule above; for ABP set the network session key, application session key and DevAddr.
3. **Set the work mode and the LoRaWAN parameters.** Class A or Class B, ping slot periodicity (default 32), confirmed mode, ADR, spread factor, RX2 data rate and frequency. If Class B and multicast are required, enable the multicast groups now.
4. **Set the general parameters.** Temperature unit, ambient temperature source (internal NTC by default; USB-C NTC with its timeout and mode if the probe is fitted; or LoRa downlink), display, heating date, heating and non-heating intervals, non-heating valve status, child lock, time zone, DST, data storage and retransmission.
5. **Set the temperature control parameters** — resolution (0.5 or 1 °C), minimum and maximum target range, control mode, target, change report, open-window detection, freeze protection, force heating.
6. **Set the 16 schedule events**, write and read back. Export the configuration as a template and import it to the next device of the same model and band: that is the bulk commissioning path.
7. **Calibrate the motor stroke** — the documented prerequisite for temperature control. Calibration runs on installation and can be triggered from ToolBox (`58`) or the device; the LED flashes in a circle then holds static for three seconds on success, or blinks twice on failure. Check the `05` packet: result `01` success, and the stroke and position counts.
8. **Verify.** Confirm the join and the basic-information packet (including work mode `cf00`), confirm one periodic record decodes as the worked examples, move the target with the +/- buttons and confirm the change is reported, send one downlink and confirm the reply (`ef`), remove and refit the head and confirm the uninstall and recalibration records, then confirm the schedule executes at the next boundary.

**The order matters for one reason: control is refused until the stroke is calibrated.** The calibration packet says why when it fails: not calibrated, success, over-range, temperature control disabled, uninstall. Over-range is the classic adapter or pin problem; uninstall is the tamper switch saying the head is not on the valve.

### Installation, the USB-C NTC sensor and anti-theft

1. **Check the valve thread.** M30 × 1.5 mm goes straight on; anything else gets its adapter (Danfoss RA/RAV/RAVL, Giacomini, M28 for Comap, Herz, TA, Markaryd), base-plate arrow aligned to the display direction.
2. **Screw the base plate to the valve** and check the pin moves freely before the head goes on. A pin stuck open is not a thermostat problem, and a pin stuck shut will look like a failed calibration.
3. **Fit the theft-deterring collar** to the base plate with its screw and nut before the head is seated. It is the only thing that stops a casual removal in a corridor or on a shared landing.
4. **Rotate the head onto the plate** until it seats; the calibration and tamper button is pressed by fitting and released by removal, and the device reports both.
5. **Fit the optional USB-C NTC sensor** with its measuring element as far from the radiator as possible, keep the dust cap on the port when it is not in use, and switch the ambient temperature source to USB-C NTC with its timeout and mode. The vent holes must stay clear: they are how the internal NTC sees room air.
6. **Choose the mounting orientation** so the digits read upright — the display is direction-adjustable — and mount the head where the room air is, not behind a curtain or in the radiator's rising plume.
7. **Commission**, then record: valve type and adapter, room, schedule template file name, calibration offset, effective-stroke limit, ambient source and timeout, energy level at handover, Device EUI, band, work mode and the ToolBox password owner.

**The tamper switch is the removal detector.** Removing the head releases the calibration and tamper button; the device reports the uninstall state — `05` result `04` — and clears the learned stroke. That is both an anti-theft alarm and a note that the calibration no longer applies.

### Maintenance, firmware and reset

* **Energy is the new maintenance item.** The guide's own advice is to check the energy level regularly in ToolBox and charge the device when it is low. In practice: a USB-C charge before each heating season, and a look at the energy field in the last periodic record for any device that has stopped reporting.
* **Stroke calibration** — run on installation and after any valve or adapter work, from ToolBox (`58`) or the device; check the result packet every time.
* **Firmware** — FUOTA is supported, and the guide also covers the ToolBox path. Treat a firmware change as a project: one device first, payload, calibration and work mode re-verified.
* **Reset** — hold the power button more than 10 s to reset to factory defaults. The LED blinks slowly for the reset and the device reports the device-request record (`ee`) afterwards.
* **Local history** — 1,000 entries; retransmission interval default 600 s (30–1200 s); clear history with `bd`. A device that stores records needs its clock right, or the records are useless when queried by time.
* **Seasonal check** — at the start of the heating season check the offset, the clock, the DST rule, the heating date, the first schedule event and the energy level; at the end confirm that the device has switched to its non-heating state.

### Frequently asked questions

**Does the WT102 need a battery?** No. It harvests thermal energy from the temperature difference between the radiator and the room, and USB-C is the emergency source. There is nothing to replace.

**WT101 or WT102?** WT102 for no batteries, Class B downlinks, multicast, a USB-C NTC probe or a 915 MHz band. WT101 for the cheaper device and a simpler, fixed Class A radio.

**Is it Class A, B or C?** Selectable Class A or Class B. Outside the heating period it is fixed to Class A. It is never Class C.

**Why does the valve open to 50 % when the energy is low?** That is force heating: below 10 % the valve opens to at least 50 % to create a temperature difference for charging. Collection, control and uplink/downlink are suspended meanwhile; it ends by adjusting targets after 20 %, and automatically above 27 % or on USB power.

**Can it cool?** No. Heating only — the schedule is a heating schedule, freeze protection opens the valve on cold and open-window detection stops heating.

**Why does a payload show 24.03 °C rather than 24.0?** The WT102 reports ambient and target temperature as INT16 ÷ 100, while alarm frames use INT16 ÷ 10. Read the command byte before dividing.

**What does `0502` mean?** Motor stroke calibration failed as over-range: the valve travel is outside what the motor can learn. Check the adapter and the pin.

**Does it report if someone takes it off the radiator?** Yes: the calibration packet reports result `04` (uninstall) and the stroke is cleared.

### LoRaWAN heating and cooling control: architecture, authority and the data model

**The WT102 is the self-powered end of the radiator line.** There is no cell: a thermoelectric generator converts the temperature difference between the radiator water and the room air into electrical energy, an internal store buffers it, and USB Type-C exists for emergency charging and the optional NTC probe. The datasheet's harvesting table is a per-day budget at a given radiator temperature, and a radiator that is never hot charges nothing.

**A thermostat is a controller with a clock, not a thermometer that happens to have a relay.** A room sensor measures and reports; a thermostat measures, decides and then drives something — a motorised valve, a fan relay, a compressor contactor or an auxiliary heater. The decision comes from a control loop, and the loop needs three things the sensor never needs: a setpoint, a schedule and an authority rule that says who is allowed to change the setpoint right now. Everything a benchmark asks of a heating installation — comfort, energy, frost safety, auditable setpoints — is a property of that loop, not of the radio.

This is why a thermostat page has to be read as three separate documents in one: the **wiring** that decides whether the actuator can move, the **control logic** that decides when it should, and the **payload** that lets a platform see what happened. A project can get all three right and still fail if the install puts the unit on a surface warmer than the room air, or if the schedule runs on a clock that has drifted an hour at the change of season.

**Its schedule model is the WT101's** — one heating date period with up to 16 heating events, each with a start time, a repeat-day bitmask and a target — but the payload is not: periodic and historical records report temperature as INT16 ÷ 100 while the alarm packets use INT16 ÷ 10, so a decoder has to switch scale by record type. 1,000 local records add history that the WT101 does not keep.

| Layer                | What to verify                                                                                     | Why it changes the result                                                                                                                                                      |
| -------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Sensor and placement | Internal sensor type, accuracy, the 1.2–1.5 m mounting height, drafts and sun                      | A thermostat on a warm wall reads high and closes the valve early; the calibration offset exists for a reason and is not a substitute for siting                               |
| Control loop         | On/off deadband, proportional band and integral time, or a fixed valve opening                     | On/off with a 1 °C deadband is not the same equipment behaviour as a 0–10 V proportional loop; the same setpoint gives different average temperatures and different valve wear |
| Schedule and clock   | Periods per day, weekday/Saturday/Sunday split, date period, time zone and DST                     | A sixteen-event schedule is only right if the time base is right; a DST setting left behind is a one-hour offset for half the year                                             |
| Authority            | Which party can change the setpoint — local buttons, schedule, downlink, remote control permission | Two authorities writing the same setpoint produce a device that appears to ignore commands; the status packet names which one is active                                        |
| Actuator             | Valve stroke calibration, valve opening percentage, motor position, freeze protection              | Control is refused or wrong until the motor stroke has been calibrated on a TRV; a partially open valve is a silent under-heat                                                 |
| Radio and payload    | Class of operation, FPort 85, the record grammar, the byte order                                   | Class A reaches a thermostat only after an uplink; a decoder that reads the wrong byte order reports a plausible but wrong temperature                                         |

**The authority is split four ways and the energy level is a fifth.** The schedule owns the target while a period runs, the keys own it outside the schedule, a downlink can write targets and events, and the energy ladder overrides them all: the store will not power up below 17 %, raises a low-energy alarm below 15 % and switches off at 0 %, which is when a USB-C charge is the only way back.

**Two payload grammars run through this batch.** The WT30x fan-coil family wraps every record in a frame — start byte `55`, an ID byte, a two-byte length, the command or data block and a single checksum byte that is the sum of all preceding bytes modulo 256 — so a reader can validate a frame before trusting it. The WT10x radiator thermostats and the WT2x1 room thermostat use bare channel/type pairs: a channel byte, a type byte and then N data bytes, with multi-byte integers in little-endian order. In both families the periodic report repeats the same pairs every interval, the event packets (open window, freeze protection, tamper, calibration) arrive on their own pairs and on their own timing, and the downlinks reuse the same type codes as the uplinks they mirror. A decoder must therefore be written per model: a type code that means "motor position" on one radiator thermostat can be a fan record on another, and the same channel `03` carries temperature in one family and something else entirely in the next.

**Decode defensively and keep the raw frame.** Preserve the original hex string beside the decoded fields, decode only the pairs that the document for that exact model and firmware defines, and mark anything absent as missing rather than zero. A temperature of `0.0 °C` from a reset record and a temperature of `0.0 °C` from an actually frozen room are the same two bytes; the only thing that separates them is the record type and the context. Unit-test the decoder against the worked examples on this page — the periodic packet, the alarm packet and the calibration packet — before it meets a live device, and record the firmware version the test was run against. When a value is scaled (÷10 for a temperature, ÷2 for a humidity, ÷100 for a concentration) state the scaling next to the field in the code, because the most common production defect in a thermostat integration is not a missing field but a field divided by the wrong number.

### LoRaWAN identity, join, class of operation and downlink delivery

**Class A or Class B is the WT102's distinguishing radio feature.** Both are selectable in ToolBox, Class B is required for multicast, and the mode is fixed to Class A outside the heating date period — so a multicast deployment only listens on ping slots inside the heating season it was given. Class B shortens the downlink wait from the next uplink to the next ping slot and costs energy the harvesting store has to have.

| Parameter         | Documented value and behaviour                                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Join mode         | OTAA (default) or ABP; both are offered in ToolBox                                                                             |
| AppEUI (join EUI) | `24E124C0002A0001` for every model in this batch                                                                               |
| Application port  | `85` for both uplinks and downlinks                                                                                            |
| AppKey rule       | Since Q4 2025 the default OTAA AppKey is the Device EUI written twice; earlier devices used `5572404C696E6B4C6F52613230313823` |
| ABP credentials   | NwkSKey and AppSKey default to `5572404C696E6B4C6F52613230313823`; DevAddr is the 5th to 12th digit of the serial number       |
| LoRaWAN version   | 1.0.2 and 1.0.3 selectable on the WT10x and WT2x1; 1.0.3 on the WT30x                                                          |
| TX power          | 16 dBm at 868 MHz, 19 dBm at 470 MHz, 22 dBm at 915 MHz; sensitivity −137 dBm                                                  |
| Confirmed mode    | Off by default — if enabled, the device resends once when no ACK arrives                                                       |
| ADR               | On by default; if disabled the device transmits at the chosen spread factor                                                    |

**The AppKey rule is the single most common commissioning failure in this batch.** A device manufactured or shipped after Q4 2025 expects an AppKey equal to its own Device EUI concatenated with itself, so the key on the label is not the historic Milesight string. Older units in the same carton, and units documented in older revisions of the same guide, expect `5572404C696E6B4C6F52613230313823`. Read the Device EUI in ToolBox, try the EUI-derived key first for a recently supplied unit, and if the join is refused fall back to the old value before concluding the device is faulty. Milesight's guides also state that a list of device EUIs can be supplied and that random AppKeys can be requested before purchase — which is the cleanest option for a fleet, because it removes the shared default entirely.

**The class of operation decides when a downlink can arrive.** A Class A thermostat opens its receive windows only after an uplink, so a command sent at an arbitrary moment waits until the next report — which on a default interval can be ten minutes or more. A Class B thermostat listens on scheduled ping slots and negotiates the period, which shortens the wait without mains power. A Class C device keeps its receive window open almost continuously, which is why the mains-powered families can be commanded at any instant but also why they consume power continuously. The WT30x is fixed Class C, the WT101 is fixed Class A, the WT102 can be Class A or Class B with multicast requiring Class B, and the WT2x1 is fixed Class C. If a test downlink appears to do nothing, check the class and the reporting interval before rewriting the payload.

**Time is a payload in its own right.** The radiator thermostats hold a schedule that only executes when the clock is right; they accept a time zone and a daylight-saving rule, and on LoRaWAN 1.0.3 they can ask the network server for the time. The WT2x1 keeps its real-time clock for 72 hours without power. Set the time zone explicitly during commissioning — the register is a count of quarter-hours around UTC and a default of `12` means UTC+0 on the WT30x — then set the DST rule once and verify it at the changeover instead of re-issuing setpoints by hand.

**Everything else follows the family rule**: AppEUI `24E124C0002A0001`, FPort 85, OTAA or ABP, LoRaWAN 1.0.2 or 1.0.3, AppKey equal to the Device EUI written twice since Q4 2025 and `5572404C696E6B4C6F52613230313823` before that. The WT102 datasheet covers more bands than the WT101 — including the 915 MHz plans — which is another reason to check the order code rather than the family page.

### Commissioning: ToolBox, the first join, calibration and the verification pass

**Charge it, then configure it.** The store ships partly charged and will not power up after a charge below 17 %, so a new unit may need a USB-C charge before the first session. Configuration is NFC through the ToolBox app, exactly as on the WT101: no cable, no port access, the phone against the front of the head.

**Read, change, write, read again.** Every configuration step in this batch follows the same loop in Milesight ToolBox: read the device, change only the fields the site requires, write, then read a second time and compare against the written values. The default ToolBox password is `123456`, and the password used to write the device should be changed as soon as the unit is installed. NFC needs no cable or battery access but needs the phone's antenna in the right place — on a radiator thermostat it is the front face around the display, on the WT30x it is the panel, on the WT2x1 it is the marked area beside the screen. The WT2x1 and the WTS Hub also expose a USB-C port for a console, which is the fallback when NFC is blocked by a metal enclosure or a deep box.

**Calibrate the stroke before control.** The stepping motor must learn the travel of the valve it is on; until then the opening percentage is a guess and temperature control is refused. Calibrate on installation, after power-up, after any refit of the head and after a change of adapter — and the same USB-C port that charges the store is where the optional NTC probe connects when an external temperature source is used.

**Calibration before control.** A radiator thermostat's motor has to learn the stroke of the valve it is fitted to — the distance from fully open to fully closed — and until it has, the percentage it reports is a guess. Each of the WT101 and WT102 guides describes when the stroke is recalibrated: on installation, on power-up or restart, after the valve has been removed and refitted, and whenever the device is told to re-enable temperature control. The calibration result is reported back as its own record, including the failure modes. On a fan-coil thermostat the matching step is the valve type and the deadband or proportional band rather than a stroke: the loop has to be tuned to the actuator (on/off or 0–10 V) and to the coil, and the default is deliberately conservative.

**The verification pass is a scripted sequence, not a look at a dashboard.** Confirm the device joined (network status icon solid, an uplink visible at the server), confirm one periodic report decodes exactly as the worked example on this page, send one read-back command and confirm the reply, change one setpoint and confirm that the change is reported and visible on the display, exercise the local button or knob and confirm the change is reported, then confirm the schedule executes at the next boundary. Record the Device EUI, the firmware version, the AppKey source, the reporting interval and a screenshot of the settings. A unit that has passed that sequence is commissioned; a unit that has only appeared in a dashboard is not.

### Acceptance, maintenance, security and field support

**Acceptance is the WT101 script plus an energy check.** Confirm the join, decode one periodic report against the worked example, read back the event table, change a target from the network and watch it report, confirm the energy level and the harvesting state are reported, force an open-window event, let a schedule boundary pass, and record the Device EUI, firmware version, AppKey source, adapter and calibration result.

**Maintenance follows the season, not the calendar.** Before the heating season starts, check every thermostat in the building for the year's drifts: the calibration offset set last year, the DST rule, the reporting interval, the schedule that the tenant edited, and — on a radiator thermostat — whether the valve pin is free and whether the battery or energy-harvesting source still holds the charge it should. Mid-season, investigate reports of "the radiator is cold" in this order: is the valve actually being driven (motor position and valve opening percentage), is the setpoint the one you think it is, is the window sensor or the open-window detector holding the valve shut, is the room card or the occupancy input reporting away, and only then is it a mechanical fault in the valve body. After the season ends and heating is stopped, confirm the device's non-heating behaviour is what the document says and that the schedule does not keep calling for heat.

**Maintenance follows the radiator, not a battery.** Once a season confirm the head is tight on the adapter, the valve pin is free, the calibration still succeeds, the energy level rises while the radiator is hot, and the schedule and time zone are right after the clocks change. Clear the dust from the housing; the device is IP30 and indoor only.

**Security and data protection.** Change the default ToolBox password on every unit and keep the new password in the site record. Treat AppKeys, NwkSKeys, AppSKeys, multicast keys and template files as credentials: the default AppKey rule and the default ABP session keys in this batch are printed in every public guide, so a device left on defaults is a device anyone nearby can understand. Rotate keys through a documented step, revoke a retired device on the network server, and remove its template from shared phones. In an occupied building the room data is people data — occupancy, room-card state, whether a room is heated and therefore occupied — so keep project dashboards behind authenticated accounts and export only the fields the building needs. Physical security matters too: the anti-theft collar and lock ring on a radiator thermostat and the wall screws on a room thermostat are the only things preventing a casual removal, and the tamper record is the evidence trail when it happens.

**Escalate with evidence, not adjectives.** A support request that states the model, order code, firmware version, Device EUI, gateway and network server, the exact uplink or downlink hex, the observed and the expected result, and the configuration screenshot is resolved in one exchange. Check the simple causes first — join state, band and channel plan, application port 85, the AppKey rule, the class of operation and reporting interval, the authority setting that decides who may change the setpoint, valve calibration and the motor, and DST. Record what was already tried. Milesight lists a technical support mailbox, an online support portal and a download centre at the end of each user guide, and the SensorDecoders repository carries the official decoder and encoder examples for the payloads reproduced on this page.

**Handover.** Record the room, the valve body and adapter, the order code and band, the Device EUI and firmware, the network server, whether Class B or multicast is enabled, the heating date and event table, the open-window and freeze limits, and whether the USB-C NTC probe is fitted and where it is attached.

**A handover record for the asset register.** Record the site, the room and the heating or cooling system the device serves; the model and order code; the Device EUI, serial number and firmware version; the radio band, channel plan, network server and application; the join mode and where the AppKey came from; the class of operation and reporting interval; the time zone and DST rule; the schedule and who is allowed to edit it; the setpoint range and any calibration offset; the valve type, adapter or relay rating; the room-card or occupancy input if fitted; the mounting position and height; the installation and commissioning dates; who owns the ToolBox password; and the last verified payload. That record is what makes a heating installation reproducible when the installer has moved on and the next batch of identical units arrives.

![Milesight WT102 self-powered radiator thermostat with energy harvesting](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/wt102.png)

_The WT102 head has no battery: a thermoelectric generator sits against the valve connection, and the only connector is a USB Type-C port for emergency charging and the optional NTC probe. Image: Milesight._ ![Milesight WT102 thermal energy harvesting from the radiator heating water](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/effort/wt102-features-self-powered.png)

_The generator turns the radiator-to-room temperature difference into electrical energy and stores it; the datasheet's day-by-day table assumes a hot radiator, which is the assumption to check before ordering. Image: Milesight._ ![Milesight WT102 LoRaWAN Class B support for faster downlink response](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/effort/wt102-features-lorawan-class-b.png)

_Class B is selectable on the WT102 and is required for multicast; outside the heating date period the work mode falls back to Class A. Image: Milesight._ ![Milesight WT102 metal housing construction](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/effort/wt102-features-metal-housing.png)

_The WT102 is built round a metal body rather than the WT101's plastic shell, because the thermoelectric path has to conduct heat from the valve connection. Image: Milesight._ ![Milesight WT10x smart radiator thermostat family banner](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/wt10x-smart-radiator-thermostat-banner.png)

_WT101 and WT102 share one datasheet and one user guide, one set of valve adapters and one LoRaWAN payload grammar; the power supply and the work-mode options are what differ. Image: Milesight._ ![Milesight WT10x weekly heating schedule and time period planning](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/effort/wt10x-features-plans.png)

_The WT102 holds one heating date period with up to 16 heating events, each with a start time, a repeat-day bitmask and a target temperature. Image: Milesight._ ![Milesight WT10x open-window detection feature](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/effort/wt10x-features-window-detection.png)

_Open-window detection watches the measured cooling rate and closes the valve for a set time; on a harvesting unit the energy saved is also energy the device keeps. Image: Milesight._ ![Milesight WT10x freeze protection feature](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/effort/wt10x-features-freeze-protection.png)

_Freeze protection opens the valve below the configured room temperature regardless of schedule, which on a self-powered head also means the valve has to be able to move when the energy store is low. Image: Milesight._ ![Milesight WT10x radiator thermostat system topology with gateway and platform](https://www.milesight.com/static/pc/en/iot/product/lorawan-sensor/wt10x/ecosystem/wt10x-solution-topology.png)

_The WT102 joins the same gateway and network server as the WT101; Class B ping slots and multicast groups are negotiated by the server, not by the phone. Image: Milesight._

### Official downloads and reference conflicts

| Official source                         | Link                                                                          |
| --------------------------------------- | ----------------------------------------------------------------------------- |
| WT10x product page (WT101/WT102 family) | https://www.milesight.com/iot/product/lorawan-sensor/wt10x                    |
| WT102 datasheet                         | https://resource.milesight.com/milesight/iot/document/wt102-datasheet-en.pdf  |
| WT102 user guide                        | https://resource.milesight.com/milesight/iot/document/wt102-user-guide-en.pdf |
| Milesight document centre               | https://www.milesight.com/products/docs/en/                                   |
| Milesight SensorDecoders                | https://github.com/Milesight-IoT/SensorDecoders                               |

**Documented conflicts and gaps.**

1. **Temperature scale changes inside the same document.** Periodic and historical records report ambient and target temperature as INT16 ÷ 100 (24.03 °C), while the alarm packets report ambient temperature as INT16 ÷ 10 (`09 13 9e 0a` = 27.18 °C). A decoder that applies one scale to every temperature field will be wrong by ten times on one of them.
2. **The repeat-day bitmask reads differently on WT101 and WT102.** The WT102 guide decodes `0x50` as "Thursday and Saturday"; the WT101 guide states bit 0 is Monday, under which `0x50` would be Friday and Sunday. Confirm against a live device before trusting a copied decoder.
3. **The worked schedule example names "event 1" but sends event ID `00`.** The field is documented 0–15 and the example heading is one-based. Read the byte, not the heading.
4. **The datasheet footnote and the harvesting table disagree about when the device charges.** The footnote under "Self-powered by temperature difference" says "when the water temperature exceeds 45 °C, the device is powered via the thermoelectric effect", while the guide's table is built around an ambient 20 °C / radiator 40 °C case at 3 % per day. Design the budget on the guide's lower row.
5. **Class B is documented as selectable, but the non-heating period is fixed Class A** and multicast requires Class B. A multicast deployment therefore only listens between its heating date's start and end.
6. **The WT10x product page covers WT101, WT102 and WT103 in one place**, and its headline claims (fixed Class A, AA batteries, EU-only bands) are written for the WT101. The WT102's Class A/B option, 915 MHz bands and harvesting appear only in the WT102's own datasheet and guide.
7. **The packing list marks the USB-C NTC sensor "optional"** while the feature list presents external NTC support as a headline feature. Confirm with the supplier whether a listing includes the probe; the ambient-source feature is unusable without it.
8. **The open-window "cooling rate" field is documented as "2–10 °C/min" in one place and as INT16 ÷ 100 in another.** The range statement and the scaling do not reconcile; treat the field as documented and confirm on a device.
9. **The workbook row is a snapshot.** SKU `MIL-WT102-868` at €139.11 on 18 December 2026 is a retail snapshot, not a quotation; the listing does not state whether the USB-C NTC sensor is included or which adapter kit ships.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WT101 smart radiator thermostat](milesight-wt101-smart-radiator-thermostat.md) · [WT30x fan coil thermostat](milesight-wt30x-thermostat.md) · [WT201 smart thermostat](milesight-wt201-smart-thermostat.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
