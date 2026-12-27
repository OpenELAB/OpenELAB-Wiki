---
description: >-
  Milesight WS101 LoRaWAN smart button guide (Scene and SOS variants): press
  payloads, D2D, NFC setup, battery, downlinks, troubleshooting and official
  sources.
keywords:
  - Milesight WS101
  - WS101
  - LoRaWAN smart button
  - WS101 SOS button
  - WS101 Scene button
  - wireless call button
  - WS101 payload
  - WS101 decoder
  - WS101 datasheet
  - WS101 user guide
  - Milesight D2D
  - NFC configuration
  - button press payload
  - Milesight LoRaWAN
  - smart scene button
---

# Milesight WS101 LoRaWAN Smart Button: Scene and SOS Variants, Press Modes, Payload, D2D and Commissi

{% hint style="info" %}
**The Milesight WS101 is a battery-powered LoRaWAN smart button that sends a short, long or double press to a network server, or a 2-byte command to another Milesight device through D2D. It exists in two order codes — a white Scene button and a red SOS button — and it is the only device in this batch that lists LoRaWAN 1.1 as well as 1.0.2 and 1.0.3. The decisive checks are the SOS safety disclaimer, the 3-second press timing, the ER14335 Li-SOCl₂ cell, the 6-byte serial channel `ff 08`, and the fact that D2D control is not the same thing as a LoRaWAN uplink.**
{% endhint %}

### What the WS101 is — and what it is not

The **Milesight WS101** is a small indoor LoRaWAN button: one external press button, one internal reset button, a status LED, a buzzer and an internal antenna in a 50 × 50 × 18 mm polycarbonate housing. It can be stuck to a wall, screwed to a wall or hung on a lanyard, and it is configured over NFC with the Milesight ToolBox app or remotely by LoRaWAN downlink. Each press is reported as a one-byte event on FPort 85: short press, long press or double press. It also reports battery percentage and can act as a **Milesight D2D controller**, sending a 2-byte command straight to a nearby Milesight agent without a gateway.

The device is sold in two documented order codes. The **Scene** version has a white button and is meant for scene or device control. The **SOS** version has a red button and is described by Milesight as being primarily used to send SOS alarms. The user guide documents one firmware behaviour for both colours — there is no separate SOS payload, channel or downlink in the uplink table — so treat the colour as a hardware variant and define the meaning of a press in your own automation. If the site needs a different SOS-only behaviour, ask Milesight to confirm whether any firmware preset differs before assuming it.

**The SOS disclaimer matters more than the button colour.** Milesight's datasheet footnote and safety instruction state that the product is intended to provide a convenient call or control function but **should not be used as the sole emergency response tool**, and that in an emergency you should take appropriate measures to ensure your own safety. The full statement is in the official _Disclaimer and Important Information_ document. An SOS button on a LoRaWAN network is a convenience call point: it depends on battery, radio coverage, a gateway, a network server, an integration and a person responding. Unless an independent, tested and monitored workflow exists, nobody is guaranteed to receive the alert, and it must not be presented to staff or residents as an emergency service.

**What it is not.**

* **Not a mains switch or a wired relay.** It sends a radio message; any switching happens in a receiving device or automation.
* **Not a certified emergency call point, fire alarm or lone-worker device.** See the SOS disclaimer above.
* **Not a local-history recorder.** No storage/retransmission or history-query section is documented for WS101. The network server log is the history.
* **Not an outdoor or wet-area device.** Ingress protection is IP30, the operating range is −20 to +60 °C and relative humidity is ≤90 % non-condensing. Keep it out of bathrooms, kitchens, cold rooms outside the range and direct sun.
* **Not a long-range remote control by default.** The datasheet quotes 15 km in a line-of-sight scene; that is an ideal link-budget figure, not an indoor guarantee. Test the actual wall.
* **Not a device you can power with an alkaline cell.** Section 7 of the guide is explicit: only an ER14335 Li-SOCl₂ battery, not alkaline batteries.

### Order codes, box contents and the purchasing snapshot

| Item                    | Official or workbook detail                                                                                                 |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Order codes             | **WS101 Scene** (white button) and **WS101 SOS** (red button)                                                               |
| Radio bands             | CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4, as ordered                                           |
| Workbook rows           | 106 (Scene) and 107 (SOS) in the OpenELAB Milesight comparison workbook captured 18 December 2026                           |
| Workbook SKUs           | `MIL-WS101-868-SCENE` and `MIL-WS101-868-SOS`                                                                               |
| Workbook price snapshot | €52.24 each incl. VAT; a dated retail snapshot, not a quotation                                                             |
| Packing list            | 1 × WS101 device, 2 × wall mounting kits, 1 × quick guide, 1 × warranty card                                                |
| Battery                 | One 1650 mAh ER14335 Li-SOCl₂ cell, fitted behind the back cover with an insulating sheet                                   |
| Configuration           | Milesight ToolBox over NFC, or LoRaWAN downlink on FPort 85                                                                 |
| Accessories             | 3M tape and screws for wall fixing, or a lanyard through the edge aperture; neither is listed as a separate line in the box |
| Manufacturer resources  | WS101 product page, WS101 user guide, WS101 datasheet, WS101 disclaimer                                                     |

The workbook suffix `868M` indicates an EU868 unit in the retailer's listing. Band is a factory variant on the official side, so confirm the band, the button colour (Scene or SOS) and the exact order code in the quotation. A white Scene unit cannot be converted into a red SOS unit by a setting.

### Specifications that drive the design

| Parameter             | Documented value                                                      | Practical consequence                                                           |
| --------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Wireless technology   | LoRaWAN and Milesight D2D                                             | One radio, two uses; D2D does not pass through the network server               |
| Antenna               | Internal                                                              | No connector to check; enclosure and metal still matter for the link            |
| Frequency             | CN470 / IN865 / RU864 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4 | Ordered variant; match the gateway band and channel plan                        |
| Tx power              | 16 dBm @868 MHz, 22 dBm @915 MHz, 19 dBm @470 MHz                     | Regional limits still apply                                                     |
| Sensitivity           | −137 dBm @300 bps                                                     | Link-budget input, not a guarantee through walls                                |
| LoRaWAN mode          | OTAA / ABP, Class A                                                   | Receive only after an uplink; no instant downlink                               |
| LoRaWAN versions      | 1.0.2, 1.0.3 and 1.1                                                  | The only family in this batch that lists 1.1; select one and keep it consistent |
| Application port      | 85 by default                                                         | Keep uplinks and downlinks on the same port                                     |
| Press actions         | Short press, long press, double press                                 | Mapped to Mode 1, 2 and 3 in the payload                                        |
| Press timing          | Short ≤3 s; long >3 s; double within 3 s                              | Different from WS156 (1.5 s) — do not share a timing rule                       |
| Indicators            | One status/alarm LED, one buzzer                                      | Both can be disabled locally or by downlink                                     |
| Power supply          | 1 × 1650 mAh ER14335 Li-SOCl₂ battery                                 | Non-rechargeable; never alkaline                                                |
| Battery life (lab)    | ≈9.5 y SF7/EU868, 7.7 y SF10/EU868, 9.3 y SF7/US915, 7.1 y SF10/US915 | At a 1080-minute report interval, 10 presses/day, 25 °C; a guideline only       |
| Operating temperature | −20 to +60 °C                                                         | Outdoor winter or hot plant rooms are outside the range                         |
| Relative humidity     | ≤90 % non-condensing                                                  | Condensation is not covered                                                     |
| Ingress protection    | IP30                                                                  | Indoor, dry, hand-reachable                                                     |
| Housing               | Anti-flaming polycarbonate                                            | White body; white or red button                                                 |
| Dimensions            | 50 × 50 × 18 mm; button Φ20 mm                                        | Allow finger clearance around the button                                        |
| Weight                | 38.8 g with battery                                                   | Light enough for 3M tape or a lanyard                                           |
| Installation          | Flat surface with screws or 3M tape; lanyard                          | Choose the fixing that matches how the button is used                           |
| Approvals             | CE, FCC, LoRaWAN Certified, RoHS                                      | No hazardous-area or life-safety certification is shown                         |

Two numbers deserve emphasis. First, the **press thresholds are 3 seconds**, not 1.5: the guide defines a short press as ≤3 s, a long press as >3 s, and a double press as two presses with an interval within 3 s. Second, the battery-life figures are laboratory results "for guideline purposes only". A button that is pressed 50 times a day, sits in a cold corridor or lives at SF12 will not match the table.

### Button actions, LED and buzzer behaviour

The WS101 has **three press modes**, and the guide maps them to the payload values below.

| Mode   | Action                                         | Payload value on `ff 2e` |
| ------ | ---------------------------------------------- | ------------------------ |
| Mode 1 | Short press (≤3 seconds)                       | `01`                     |
| Mode 2 | Long press (>3 seconds)                        | `02`                     |
| Mode 3 | Double press (press interval within 3 seconds) | `03`                     |

The double press can be disabled in the General Settings page of ToolBox (or by downlink `ff 74 00`). The guide notes that when double press is disabled, the double-press settings under Milesight D2D are also hidden — so a D2D double-press mapping silently disappears when someone switches the feature off. Re-check the D2D page after toggling double press.

**LED behaviour.** The indicator lights green for 3 seconds when the device powers on; a join request blinks red once; a successful join blinks green twice. Pressing and holding the internal reset button for more than 3 seconds reboots the device with a slow blink, and holding it for more than 10 seconds resets it to factory defaults with a quick blink. The LED can be disabled for normal operation, but the guide says the reset indicator cannot be disabled — so a blinking light during reset is not a fault.

**Buzzer behaviour.** The buzzer sounds together with the indicator when the device is registered to the network. It can be disabled in settings or by downlink. In a quiet office a buzzer is useful confirmation; in a bedroom or ward it may be unwelcome, so decide the policy before installation and write it in the handover note.

**User experience rule.** Keep the mapping simple: one press pattern per intent, and a visible or audible acknowledgement. Avoid assigning a safety-relevant action to a double press, and do not assume that a press was received just because the LED blinked — the blink confirms the local action, not delivery to an application.

### Installing and mounting the WS101

The guide documents three fixing methods: **3M tape** on a flat surface, **screws** through the back cover after removing it (wall plugs are used in the guide's illustration), and a **lanyard** passed through the aperture near the edge. Choose the method that matches the duty of the button.

* **Reach and sight.** Mount at a height a standing or seated user can press without stretching, close to the door or scene being controlled, and clear of furniture that hides it.
* **RF environment.** Metal back-boxes, metal door frames, mirrors and dense shelving all reduce the link. Test the join and a press at the final position, not on a desk beside the gateway.
* **Environment.** IP30 and ≤90 % RH non-condensing: avoid splash zones, steam, condensation-prone cold walls and direct sunlight.
* **Fixings.** Clean and dry the surface before applying 3M tape; allow the tape to settle before loading it. If the button is in a public area, prefer screws or a tamper-resistant location.
* **Reachability for maintenance.** Leave enough clearance to remove the back cover for a battery change without pulling the device off the wall.
* **Labelling.** Record the device identity and the task of each press pattern on a label or asset register entry.

For the SOS variant, add one more rule: a red button sets an expectation of an emergency response. The installer must confirm who receives the event, how quickly, and what happens out of hours; if that chain does not exist, the button should not be described as an emergency call point.

### Power-on, NFC configuration and join behaviour

1. **Power on.** Pull out the battery insulating sheet. The indicator lights green for 3 seconds.
2. **Install the app.** Milesight ToolBox for Android or iOS from the official store; the phone must support NFC.
3. **Read.** Enable NFC, launch ToolBox in NFC mode, hold the phone's NFC area over the device and read. Remove a thick case, and if the read fails, move the phone away and try again. The default device password is `123456`; change it at first configuration.
4. **Network settings.** Choose OTAA or ABP, then the frequency band that matches the gateway. For US915 or AU915 with default Milesight gateways, set the channel index to 8–15. OTAA is required for Milesight IoT Cloud or the Milesight Development Platform.
5. **Write and read back.** Apply the changes, write over NFC and re-read to confirm. Save a named template only after the readback agrees, and only for the same model and band.
6. **Join.** Confirm the join request in the gateway log and the join accept on the network server. Then confirm the first basic-information packet decodes to the label's serial number.

Other documented LoRaWAN settings are **confirmed mode** (resend once if no ACK is received), **rejoin mode** (LinkCheckReq packets every report interval, or every double interval when the reporting interval is ≤35 minutes, followed by a rejoin if there is no response — only supported in OTAA), **ADR mode**, **spreading factor**, **Tx power**, **RX2 data rate** and **RX2 frequency**. Rejoin mode sends "set number + 1" packets, per the guide's note.

**Reporting interval.** The General Settings page sets the battery-level reporting interval: default **1080 minutes**, range **1–1080 minutes**. The downlink command for the same setting is documented in seconds (see below) — a unit mismatch worth writing down in the commissioning sheet.

**Maintenance.** Firmware upgrade is done from ToolBox and is supported **only in the Android version**; operations in ToolBox are not supported during the upgrade. Backup/restore is allowed only for the same model and frequency band. A factory reset is available by holding the reset button for more than 10 seconds or from ToolBox; it clears the site configuration, so record the settings first.

### LoRaWAN identity, AppKey and payload framing

WS101 supports **LoRaWAN 1.0.2, 1.0.3 and 1.1**, OTAA or ABP, Class A, default application port **85**. The default AppEUI is `24E124C0002A0001`. On units produced since **Q4 2025** the default OTAA AppKey is the DevEUI repeated twice (for example `24e1241234567890` twice); earlier devices used `5572404C696E6B4C6F52613230313823`. Ask for a random AppKey if the site requires one. ABP defaults use the legacy key for both NwkSKey and AppSKey, and the 5th–12th digits of the serial number as DevAddr; replace those defaults before production.

Uplink and downlink payloads use the standard little-endian channel/type/value structure:

> `Channel (1 byte) + Type (1 byte) + Data (N bytes)` repeated across the frame.

**Basic information** is sent whenever the device joins. It carries power-on, protocol version, hardware version, software version, device type and the serial number.

| Item             | Channel/type | Bytes | Value                                          |
| ---------------- | ------------ | ----- | ---------------------------------------------- |
| Power on         | `ff 0b`      | 1     | `ff` = device is on                            |
| Protocol version | `ff 01`      | 1     | `01` = V1                                      |
| Hardware version | `ff 09`      | 2     | e.g. `03 10` = V3.1                            |
| Software version | `ff 0a`      | 2     | e.g. `03 01` = V3.1                            |
| Device type      | `ff 0f`      | 1     | `00` = Class A, `01` = Class B, `02` = Class C |
| Serial number    | `ff 08`      | 6     | 12 digits                                      |

**Button message** is sent when the button is pressed.

| Channel/type | Bytes | Meaning                                                                               |
| ------------ | ----- | ------------------------------------------------------------------------------------- |
| `ff 2e`      | 1     | `01` = short press (Mode 1); `02` = long press (Mode 2); `03` = double press (Mode 3) |

**Battery level** is reported at the configured interval; when the battery drops to 1 % the device uploads one battery packet as a warning.

| Channel/type | Bytes | Meaning                             |
| ------------ | ----- | ----------------------------------- |
| `01 75`      | 1     | UINT8 percentage, e.g. `64` = 100 % |

Note the serial channel: WS101 uses **`ff 08` with 6 bytes / 12 digits**, whereas the CT10x, CT3xx and WS156 use `ff 16` with 8 bytes / 16 digits. A shared Milesight decoder that only handles `ff 16` will silently drop the WS101 identity packet.

### Worked payload decodes

**Basic information example from the guide:** `ff 0b ff ff 01 01 ff 08 65 38 b2 23 21 31 ff 09 01 00 ff 0a 01 02 ff 0f 00`.

* `ff 0b ff` — power on.
* `ff 01 01` — protocol version V1.
* `ff 08 65 38 b2 23 21 31` — serial number `6538b2232131` (6 bytes, 12 digits).
* `ff 09 01 00` — hardware version V1.0.
* `ff 0a 01 02` — software version V1.2.
* `ff 0f 00` — device type Class A.

**Button messages.**

* `ff 2e 01` → short press (Mode 1).
* `ff 2e 02` → long press (Mode 2).
* `ff 2e 03` → double press (Mode 3).

There is no timestamp and no button number: WS101 has a single button, so the button is implied. A dashboard should show "WS101 pressed (short)" and the server receive time, not a fabricated device time.

**Battery report.** `01 75 64` → `0x64` = 100 %. A frame containing only `01 75 01` means 1 %: raise a battery-replacement task rather than averaging it away.

**Length discipline.** Button frames are 3 bytes and battery frames are 3 bytes; the basic-information frame is variable because it concatenates channel/type/value groups. Reject a truncated frame instead of guessing the missing bytes, and log the raw hex with FPort, RSSI/SNR and gateway.

### Downlink commands and remote configuration

WS101 supports downlink configuration on FPort 85. Because the device is Class A, a command is delivered only in a receive window that follows an uplink — a battery report or a button press. Queue the downlink, then ask someone to press the button once, and confirm the change by reading it back.

| Channel/type | Bytes | Description                                  |
| ------------ | ----- | -------------------------------------------- |
| `ff 10`      | 1     | Reboot; the data byte is `ff` (`ff 10 ff`)   |
| `ff 03`      | 2     | Report interval, UINT16, unit **seconds**    |
| `ff 2f`      | 1     | LED indicator: `00` disable, `01` enable     |
| `ff 74`      | 1     | Double press mode: `00` disable, `01` enable |
| `ff 3e`      | 1     | Buzzer: `00` disable, `01` enable            |

Examples from the guide:

* **Reboot:** `ff 10 ff`.
* **Set the report interval to 20 minutes:** `ff 03 b0 04`, because `04b0` = 1200 s = 20 minutes.
* **Disable double press:** `ff 74 00`.

Two cautions. First, the app's Reporting Interval field is labelled in **minutes** (1–1080 min) while the downlink is documented in **seconds**; convert deliberately and verify on readback. Second, disabling the LED removes a useful field diagnostic — decide whether that is acceptable before switching it off permanently.

### Milesight D2D control without a gateway

Milesight D2D is a direct device-to-device link: WS101 acts as a **D2D controller** and sends a 2-byte command to a Milesight D2D agent device, with no gateway involved. The documented setup is:

1. Configure the **RX2 data rate** and **RX2 frequency**. Milesight suggests changing the defaults if many LoRaWAN devices operate nearby, because the same RX2 window is used for LoRaWAN downlinks.
2. Enable Milesight D2D and set a **unique D2D key** that matches the agent devices. The default D2D key is `5572404C696E6B4C6F52613230313823`.
3. Enable one of the WS101 button modes and enter the **2-byte hexadecimal command** expected by the agent; for example short press sends `0001`.
4. Optionally enable **LoRa Uplink**. Only if this is enabled does the WS101 send a LoRaWAN uplink containing the corresponding alarm status after the D2D command; otherwise nothing reaches the gateway.

**D2D is not a LoRaWAN uplink.** A D2D press produces no network-server record, no gateway log entry and no payload in the platform. If the site needs evidence of a press in the LoRaWAN history, enable LoRa Uplink and test that path explicitly. If both D2D and LoRaWAN are used, confirm the RX2 settings against the network server's RX2 parameters, because both functions share them.

### Reporting schedule, battery life and history limits

The battery-level report interval defaults to **1080 minutes** and can be set from 1 to 1080 minutes in the app. Presses are event-driven and not limited by that interval. When the battery drops to 1 % the device sends one battery packet as an early warning — the V1.1 revision note explicitly removed the older low-power alarm interval in favour of that single report.

Battery-life estimates are laboratory figures at a 1080-minute report interval, 10 presses per day and 25 °C: about **9.5 years at SF7/EU868**, **7.7 years at SF10/EU868**, **9.3 years at SF7/US915** and **7.1 years at SF10/US915**. They are planning baselines; duty cycle, confirmed-mode retries, rejoin mode, D2D use, temperature and link quality all consume energy. A cold room or a much-pressed button should be given a shorter replacement cycle.

There is **no documented local history** for WS101: no storage setting, no history-record channel and no history query. Server-side event logs, gateway logs and the application audit trail are the history. Plan retention, time zones and export at the server. A gateway outage means the press is lost unless the gateway or server buffers it.

### Site acceptance checks

1. **Identity:** model and button colour (Scene or SOS), band, DevEUI, serial number, hardware/firmware revision, ToolBox password and asset location recorded.
2. **Battery:** correct ER14335 Li-SOCl₂ cell, correct polarity, insulating sheet removed, green power-on for 3 seconds; battery date logged.
3. **Join:** gateway shows the join request (red once), server shows the accept (green twice); AppKey rule, JoinEUI, band and channel mask confirmed.
4. **Basic information:** serial number matches the label; hardware and software versions stored; device type reads Class A.
5. **Press mapping:** short, long and double press each produce the documented `ff 2e` value and the correct application action; the double press behaves as intended.
6. **Feedback:** LED and buzzer states match the agreed policy; if disabled, the written handover says so.
7. **D2D (if used):** same key, RX2 data rate and frequency on both ends, 2-byte command verified, D2D-only and LoRa-Uplink modes tested separately.
8. **Downlink:** one harmless setting changed by downlink, confirmed by readback after a real uplink; reboot command tested.
9. **Recovery:** gateway-offline behaviour tested; battery-replacement procedure shown to the end user; factory reset known but not used casually.
10. **Evidence:** final configuration export, press map, test results, firmware and decoder versions stored; for an SOS button, the escalation path is written down and tested.

### Troubleshooting

| Symptom                                      | Likely cause                                                                                       | What to check                                                                                                           |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| No light when the battery is fitted          | Insulating sheet not pulled, battery reversed, cell flat, cover not fully closed                   | Re-open the back cover, check polarity, fit a new ER14335 (never alkaline), confirm green for 3 seconds                 |
| Join request seen at the gateway, no accept  | AppKey or JoinEUI mismatch, wrong LoRaWAN version, replay counters                                 | Confirm the Q4-2025 DevEUI+DevEUI rule versus the legacy key, JoinEUI `24E124C0002A0001`, and the server profile        |
| No join request at the gateway               | Wrong band, channel mask, coverage, gateway offline                                                | Compare band with the unit label, set US915/AU915 channels 8–15 on Milesight gateways, re-test at the mounting position |
| Press produces no uplink                     | Device not joined; D2D enabled without LoRa Uplink; LED/buzzer off and assumed to be the only sign | Read the device over NFC, check join state, enable "LoRa Uplink" in the D2D page if required, check the server log      |
| Double press is reported as a short press    | Double press disabled (or D2D double-press setting hidden); interval longer than 3 s               | Enable double press (`ff 74 01`), re-test with a faster double press                                                    |
| Buzzer silent                                | Buzzer disabled in settings or by `ff 3e 00`; device not registered                                | Re-enable buzzer; confirm the device is joined                                                                          |
| LED not indicating                           | LED disabled in settings or by `ff 2f 00`                                                          | Re-enable the LED; note the reset blink cannot be disabled                                                              |
| NFC read or write fails                      | Phone case, antenna position, movement during write                                                | Remove the case, hold still, move away and retry; re-read to confirm the write                                          |
| Downlink appears to be ignored               | Class A device has had no uplink; wrong command length; wrong port                                 | Queue the downlink, press the button, then read back over NFC or the next report                                        |
| Battery report shows 1 %                     | Cell near end of life                                                                              | Replace with a new ER14335 and confirm a normal percentage                                                              |
| Device no longer communicates after a reset  | Factory reset cleared keys and settings                                                            | Re-commission over NFC; the device must be re-joined                                                                    |
| Device works on the desk but not on the wall | Metal back-box, dense structure, distance, interference                                            | Move the unit, test at the final position, consider a gateway closer to the room                                        |

### Frequently asked questions

**What is the difference between the Scene and SOS WS101?** The datasheet's ordering information lists WS101 Scene with a white button and WS101 SOS with a red button. The user guide documents one firmware behaviour for both: the same `ff 2e` press codes. The operational difference is the meaning your automation gives the press and the expectation it sets with users. See the official SOS disclaimer before deploying one as an emergency call point.

**Can I use an alkaline battery?** No. The guide says the device can only be powered by an ER14335 Li-SOCl₂ battery, not alkaline batteries. Fit the newest cell available and observe polarity; remove the battery if the device will not be used for a long period.

**How long does one battery last?** Milesight quotes laboratory figures of about 9.5 years at SF7/EU868 and 7.7 years at SF10/EU868 (9.3 and 7.1 years at US915) for a 1080-minute report interval, 10 presses per day and 25 °C. Treat these as guidance and plan a replacement check well before the estimate.

**Is the press timing the same as the WS156 scene panel?** No. WS101 uses 3-second thresholds (short ≤3 s, long >3 s, double within 3 s). WS156 uses 1.5-second thresholds. Keep separate user instructions for the two devices.

**What is the difference between WS101 and WS156?** WS101 is a single-button trigger in a small square housing; WS156 is an 86 mm scene panel with six buttons and a 2.9-inch e-ink screen. They also use different uplink channels (WS101 `ff 2e`, WS156 `ff 34`) and different basic-information serial channels (WS101 `ff 08`, WS156 `ff 16`).

**Does D2D need a gateway?** No. D2D is a direct radio link between Milesight devices. But then it produces no LoRaWAN uplink unless "LoRa Uplink" is enabled, so there is no network-server log of the press.

**Can I change the report interval by downlink?** Yes: `ff 03` plus a UINT16 value in seconds; `ff 03 b0 04` sets 20 minutes. The app labels the same setting in minutes, so convert and verify.

**Does the WS101 store press history?** No local history is documented. Use server-side logs, gateway logs and the application audit trail.

**Can I upgrade the firmware from an iPhone?** No. Milesight's guides state that only the Android version of ToolBox supports the upgrade feature. Plan an Android device for firmware maintenance.

**Can I disable the LED and buzzer?** Yes, locally in ToolBox or by downlink (`ff 2f 00`, `ff 3e 00`). The reset indication cannot be disabled.

**Does the WS101 support LoRaWAN 1.1?** Yes — the guide lists V1.0.2, V1.0.3 and V1.1. Select the version the server and installed firmware both support and keep it consistent across the site.

![Milesight WS101 white Scene button](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws101/ws101-smart-button-white-small.png)

_The WS101 in its white Scene version, intended for ordinary scene or call-button use. Image: Milesight._ ![Milesight WS101 red SOS button](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws101/ws101-smart-button-sos-small.png)

_The red SOS version is visually distinct; it is a convenience call point, not a certified emergency system. Image: Milesight._ ![WS101 care and nursing-home application](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws101/ws101-smart-button-safe-guard.png)

_A care or nursing-home scene: a red SOS button gives a resident a simple call point, backed by a tested escalation path. Image: Milesight._ ![WS101 Milesight D2D control diagram](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws101/ws101-smart-button-milesight-d2d.png)

_Milesight D2D: a press sends a 2-byte command directly to a nearby Milesight gateway or controller, which then drives the target device. Image: Milesight._ ![WS101 NFC configuration](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws101/ws101-smart-button-nfc-1.png)

_NFC configuration with Milesight ToolBox: read the device, change settings, write, then read back to confirm. Image: Milesight._ ![WS101 lanyard and mounting detail](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws101/ws101-smart-button-installation-1.png)

_Line drawing of the WS101 showing the edge aperture used for the lanyard or mounting point. Image: Milesight._

### Official downloads and reference conflicts

| Official source                            | Link                                                                                                    |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| WS101 product page                         | https://www.milesight.com/iot/product/lorawan-sensor/ws101                                              |
| WS101 datasheet                            | https://resource.milesight.com/milesight/iot/document/ws101-datasheet-en.pdf                            |
| WS101 user guide                           | https://resource.milesight.com/milesight/iot/document/ws101-user-guide-en.pdf                           |
| WS101 disclaimer and important information | https://resource.milesight.com/milesight/iot/document/ws101-disclaimer-and-important-information-en.pdf |
| Milesight decoder reference                | https://github.com/Milesight-IoT/SensorDecoders                                                         |
| Milesight download centre                  | https://www.milesight.com/iot/resources/download-center/                                                |
| Milesight support portal                   | https://support.milesight-iot.com                                                                       |

**Documented conflicts and gaps.**

1. **Reporting-interval units.** The ToolBox General Settings page states the interval in minutes (default 1080, range 1–1080), while the `ff 03` downlink is a UINT16 in seconds (example `b004` = 1200 s = 20 minutes). Convert explicitly and read back.
2. **Serial channel differs across the family.** WS101 uses `ff 08` (6 bytes / 12 digits); CT10x, CT3xx and WS156 use `ff 16` (8 bytes / 16 digits). A shared decoder must branch on the channel.
3. **Double press hides D2D settings.** Disabling double press also hides the double-press D2D mapping — a configuration surprise, not a fault.
4. **Device type byte lists three classes.** `ff 0f` documents `00` Class A, `01` Class B and `02` Class C, although the work mode is fixed as Class A. Expect `00`.
5. **Scene versus SOS is a colour/order-code difference.** No separate SOS uplink, channel or command is documented; confirm any firmware preset with Milesight.
6. **Battery life is a laboratory estimate** at a stated interval, press rate and temperature — not a warranty.
7. **No local history section.** No storage, retransmission or history query is documented for WS101.
8. **No downlink for confirmed mode.** Confirmed mode is a ToolBox setting on WS101; only WS156 documents a `ff c6` downlink for it.

### LoRaWAN identity, keys and network-server profile

WS101 is a **Class A LoRaWAN application endpoint** on **FPort 85**. The radio sleeps between uplinks; a downlink is delivered only in a receive window that follows an uplink. That single fact changes how a remote configuration change should be scheduled: queue it before a periodic battery/current report or press the button, then read the result back. Do not treat a command as applied simply because the network server accepted it into a downlink queue.

| Setting                | Documented value                                                              | What to verify                                                                                                                          |
| ---------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN version        | 1.0.2, 1.0.3 and 1.1                                                          | Match the installed firmware and network-server profile; do not mix regional assumptions inside one gateway                             |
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

### Installation, access, safety and human factors

WS101 is an **indoor Class A wireless control/trigger device** with an internal antenna, an IP30 enclosure and a press-button interface. It is not a mains switch, a certified emergency call system, a fire alarm, a door-release safety circuit or a substitute for a wired life-safety device. Place it where a person can see and reach it comfortably, away from standing water, steam, dust-producing processes, direct sun and strong metal shielding. Test the radio link at the intended mounting position rather than on a desk in the same room as the gateway.

WS101 has one external button with three documented press patterns — short press (≤3 s), long press (>3 s) and double press (two presses within 3 s) — plus an LED and a buzzer that can each be disabled locally or by downlink. Double press is off unless enabled (`ff 74 01`), and disabling it also hides the double-press D2D mapping, so re-check the D2D page after toggling it. Remember that the WS101 timing (3 s) differs from the WS156 panel (1.5 s): do not hand one instruction sheet to users of both.

Agree a simple physical legend with the end user: what each press pattern does, what feedback they should see or hear and what to do if the network is down. Avoid assigning a safety-critical operation to a double press unless the user can reliably perform it. Label the device, record the installation location, and keep the written operating instruction with the site's asset register.

WS101 is powered by a single **ER14335** Li-SOCl₂ cell (1650 mAh) — not an alkaline cell and not the two CR2450 coin cells used by WS156. Fit the cell with the polarity shown, pull the insulating strip and expect the documented green power-on indication for about 3 seconds. Keep the contact clean and unstrained; a bent or corroded spring contact is a common cause of intermittent resets. The quoted life figures (about 9.5 years at SF7/EU868 with a 1080-minute report interval, 10 presses a day and 25 °C) are laboratory baselines, not a warranty.

Use only the specified battery chemistry and size, insert it with the polarity shown in the guide, and dispose of cells under local rules. Do not fit an alkaline substitute. A low-battery report at 1% is a warning to plan replacement, not permission to ignore the device until it goes silent. For a battery-powered wall device, check screw/tape/lanyard security, battery access and the case latch after every battery change.

NFC configuration is convenient but is not a security boundary on its own. Change the default ToolBox password, keep the phone case thin enough for a stable NFC read, write the settings, then **read them back**. Back up a template only for the same model and frequency band. Configuration backups can contain keys; store the JSON file as sensitive material and delete temporary exports from personal phones. Firmware upgrade is supported only in the Android version of Milesight ToolBox; plan an Android device for maintenance even if the site uses iOS for day-to-day reads.

**D2D is not a LoRaWAN uplink.** A D2D press sends a 2-byte command straight to a nearby Milesight agent and produces no network-server record and no gateway log entry. If the platform must also see the press, enable "LoRa Uplink" in the D2D page and test that path separately. A D2D-only test proves the local link, not the LoRaWAN one.

For LoRaWAN, remember that Class A reception is tied to an uplink. Queue a downlink only when the next battery report or button event is expected, and do not describe a remote setting change as instantaneous. Keep a local recovery route: press the button to generate an uplink, use NFC on site, or perform the documented reset/reboot only after recording the existing configuration. A reset erases site settings and can remove the device from its intended network.

### Commissioning a button or scene panel without guesswork

1. **Record the physical identity first.** Photograph the label and log model/order code, DevEUI, serial number, hardware and firmware revision, frequency band and NFC password policy. For WS101, record whether the unit is the white Scene version or red SOS version. For WS156, record the supplied e-ink screen image and button legend.
2. **Prepare the network before touching the device.** Create the OTAA profile, FPort 85, correct regional plan and decoder. Put the AppKey rule and join state in the commissioning sheet. Confirm the gateway is online and that its channel mask matches the ordered band.
3. **Power up and observe the feedback.** Pull the battery insulator or fit the specified cells. Note the LED or button-light pattern. A join request that never reaches the gateway is most often band, antenna proximity, gateway coverage or a channel-plan issue; a join request that reaches the gateway without an accept points to JoinEUI, AppKey or replay state.
4. **Use NFC ToolBox for local settings.** Read the device, change the default password, set OTAA, JoinEUI, band/channel mode, reporting interval, button modes and LED/buzzer/D2D settings. Write, then close and re-open the read page to verify. Save a named template only after the readback agrees.
5. **Configure the user interaction before the pilot.** Write the button pattern table, the LED/buzzer meaning and the D2D or network-server action. If D2D is enabled, confirm that the controller and agent share the same unique D2D key, RX2 data rate/frequency and 2-byte command. If a LoRaWAN uplink is required as well, enable it explicitly; D2D alone does not prove the network-server path.
6. **Exercise every press pattern.** Send at least one short, long and double action where supported, and confirm the decoded Button Message matches the configured active mode. Check one battery uplink, one network-server downlink or queued readback and one gateway-loss/recovery test.
7. **Check the user experience at the mounting position.** Stand where the user will stand, press naturally and confirm the device remains reachable and the feedback is visible/audible. Inspect tape, screws, lanyard, 86-box fit and e-ink orientation where relevant.
8. **Hand over evidence.** Record the final settings, button map, battery date, installed firmware, decoder version and test results. Show the end user how to replace the battery and how to report a non-joining unit without opening or resetting it first.

### Decoder checklist specific to button, battery and D2D records

Button devices have small payloads, but the risk of misinterpretation is high because a one-byte event can represent a human action or an SOS.

* **Use the correct basic-information serial channel.** WS101 reports a 6-byte / 12-digit serial as `ff 08`; CT10x, CT3xx and WS156 use `ff 16` with 8 bytes / 16 digits. A generic "ff16 only" parser will silently drop the WS101 identity packet.
* **Keep the button action mapping explicit.** WS101 uses `ff 2e` with `01` short, `02` long and `03` double. WS156 uses `ff 34` with three bytes: button number, active mode and trigger event. Do not present a WS156 event as a three-value sensor reading.
* **Encode/decode saved active modes, not just the trigger.** WS156's active mode byte describes which patterns are enabled (short, short+double, short+long, all three) and the trigger byte says which pattern fired. A double-press event only becomes possible in an active mode that includes double press.
* **Treat battery percentage as a coarse diagnostic.** `01 75` is a UINT8 percentage. A single low-battery packet at 1% is a replacement warning; do not average it with a normal 100% reading and suppress the alarm.
* **Do not expect local history.** No historical-data storage or history-query section is documented for WS101 or WS156. Server-side event logs, gateway logs and application audit trails are the history. Plan retention and time zones at the server, not on the device.
* **Separate D2D from LoRaWAN.** A D2D command is a direct local radio control, not an uplink to the network server. If the site wants evidence of a press in the LoRaWAN platform, "LoRa Uplink" must be enabled and the network path tested; do not infer one from the other.
* **Record button and scene semantics in the decoder registry.** Button 1 short-press and button 1 double-press can call different automations. Store the scene map, the device identity, the active mode and the decoder version so a future dashboard does not label an event with last year's function.
* **Keep alerting and emergency claims narrow.** The SOS button is a convenience call point, not a monitored emergency-response service. A page or dashboard that labels the event "SOS" must also state that no alarm is guaranteed to reach Emergency Services unless an independent, tested workflow exists.
* **Preserve exact hex and event time.** Store the raw frame, FPort, RSSI/SNR, gateway, receive time and configured time zone. The event is human-initiated and may be seconds old by the time the network server receives it; do not silently relabel receive time as press time.

### Battery, firmware, lifecycle and access control

The battery-life figures are laboratory estimates, not warranties. Report interval, button presses per day, spreading factor, confirmed-mode retries, rejoin mode, D2D use, temperature and radio link quality all change consumption. WS101 uses one 1650 mAh ER14335 Li-SOCl₂ cell, with approximate lab figures of 9.5 years at SF7/EU868 and 7.7 years at SF10/EU868 (9.3 / 7.1 years at US915) for a 1080-minute report interval, 10 presses/day and 25 °C. WS156 uses two 590 mAh CR2450 cells and is rated over three years at a 1080-minute interval, 20 presses/day and 25 °C. Treat these as planning baselines and add margin for a cold room or a busy reception desk.

Upgrade firmware only through the documented ToolBox path, with the device powered and the phone close to the NFC area. Do not run an upgrade during a shift where the button is needed for access or safety. After upgrade, re-check the frequency, join keys, active button mode, D2D key, screen image and one real event. Keep the installed firmware, ToolBox version, guide revision and configuration template in the register. On disposal or redeployment, reset the device, delete local templates that contain site keys, remove it from the network server and retain the evidence the site requires.

The strongest operational control is not a longer battery life claim: it is a tested escalation path. If a button press is meant to call a person, confirm who receives the alert, how quickly, what happens if the gateway is offline and how the response is recorded. No hardware was tested for this page; every claim here is documentary and belongs in the site's acceptance plan.

### Downloads, revisions and validation trail

Use the official sources below as primary evidence. Confirm the revision printed on the first page, the model/order code on the label and the installed firmware before treating a command, threshold or measurement limit as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a packet and price to investigate, not the legal frequency band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the product page keeps both statements visible in its conflict notes. No hardware was tested here; every numerical result is documentary and should be repeated during bench and site acceptance.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [WS156](milesight-ws156-ws136-smart-scene-panel.md) · [CT10x](milesight-ct10x-smart-current-transformer.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
