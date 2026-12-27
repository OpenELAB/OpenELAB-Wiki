---
description: >-
  Milesight WS156 LoRaWAN smart scene panel guide (and discontinued WS136):
  e-ink screen, button payloads, D2D, NFC setup, downlinks, commissioning and
  official sources.
keywords:
  - Milesight WS156
  - WS156
  - Milesight WS136
  - WS136
  - LoRaWAN scene panel
  - smart scene panel
  - e-ink scene panel
  - WS156 payload
  - WS156 decoder
  - WS156 datasheet
  - WS156 user guide
  - Milesight D2D
  - NFC configuration
  - 6-button scene panel
  - Milesight LoRaWAN
---

# Milesight WS156 LoRaWAN Smart Scene Panel with E-Ink Display (and the Discontinued WS136): Buttons,

{% hint style="info" %}
**The Milesight WS156 is a battery-powered, six-button LoRaWAN scene panel with a 2.9-inch black-and-white e-ink screen that can be labelled with text or custom pictures. It runs on two CR2450 coin cells, reports button events on `ff 34` with a button number, an active mode and a trigger event, and can also send 2-byte D2D commands without a gateway. Milesight's user guide revision V1.4 (29 June 2026) marks the older WS136 as discontinued, and the WS136 product page now returns 404. The decisive checks are the 1.5-second press timing, the e-ink temperature limit of 0–50 °C, the `ff 16` serial channel, and the conflict between a 128×270 custom-image recommendation and a 128×296 panel.**
{% endhint %}

### What the WS156 is — and what the discontinued WS136 was

The **Milesight WS156** is a wall or desktop control panel for scene selection. It has six scene buttons under a 2.9-inch, 128×296 pixel black-and-white e-ink screen, one internal reset button, one LED indicator and a blue button light. It carries no wiring: the buttons send a LoRaWAN uplink (or a Milesight D2D command) and the e-ink screen shows whatever labels or images the installer writes to it. The panel is 86 × 86 × 14 mm, weighs 90 g with batteries, and is designed for desktop placement, 3M tape or an 86 box.

The **WS136** is the earlier Smart Scene Panel in the same product line, also known as the six-button "WS1x6" family member. It appears in the OpenELAB purchasing workbook as row 108 (`MIL-WS136`, €49.86 snapshot). The combined user guide that covers both models now records, in revision V1.4 dated 29 June 2026: **"WS136 is discontinued."** The official Milesight WS136 product page returned HTTP 404 when reviewed on 27 December 2026, and the current combined datasheet documents only the WS156. This page therefore does not invent WS136-only specifications: if a site still runs WS136 units, treat them as legacy, confirm remaining stock and spares with Milesight, and keep any existing WS136 configuration notes. Everything below describes the WS156 unless stated otherwise.

**What it is not.**

* **Not a mains switch.** Each button sends a radio event; the load is switched by a receiving device or automation.
* **Not a status display.** E-ink is a slow, bistable display for static labels and scenes. The guide says the panel performs a full-screen refresh once a week to remove ghosting; do not expect live values or fast updates.
* **Not a local-history recorder.** No storage/retransmission or history-query section is documented.
* **Not an outdoor or wet-area device.** IP30, ≤90 % RH non-condensing, operating −10 to +50 °C, with the e-ink screen limited to 0–50 °C.
* **Not a replacement for a wired emergency or life-safety panel.** No such certification is listed.
* **Not an instant remote-configuration device.** It is Class A: downlinks arrive only after the panel uploads a battery report or a button message.

### Order codes, box contents and the purchasing snapshot

| Item                   | Official or workbook detail                                                                                 |
| ---------------------- | ----------------------------------------------------------------------------------------------------------- |
| Current model          | **WS156** Smart Scene Panel with e-ink display                                                              |
| Discontinued model     | **WS136** — listed in the combined guide as discontinued (V1.4, 29 June 2026); product page 404 at review   |
| Radio bands            | CN470 / RU864 / IN865 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4, as ordered                           |
| Workbook rows          | 108 (WS136, legacy) and 109 (WS156) in the OpenELAB Milesight comparison workbook captured 18 December 2026 |
| Workbook SKUs          | `MIL-WS136` (€49.86 snapshot) and `MIL-WS156` (€96.27 snapshot); dated retail snapshots, not quotations     |
| Packing list (WS156)   | 1 × WS156 device, 2 × mounting screws, 1 × 3M tape, 1 × quick guide, 1 × warranty card                      |
| Batteries              | Two 590 mAh CR2450 lithium coin cells, fitted behind the back cover with an insulating sheet                |
| Configuration          | Milesight ToolBox over NFC, or LoRaWAN downlink on FPort 85                                                 |
| Screen                 | 2.9-inch black-and-white e-ink, 128 × 296 pixels; content programmed in ToolBox                             |
| Manufacturer resources | WS156 product page, combined WS136 & WS156 user guide, combined datasheet                                   |

The workbook lists a single `MIL-WS156` SKU without a band suffix, so confirm the exact band, the included batteries and the up-to-date stock status of any WS136 lines in the quotation. A WS136 line in a price list is not evidence that the model is still in production.

### Specifications that drive the design

| Parameter             | Documented value                                                      | Practical consequence                                                        |
| --------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Wireless technology   | LoRaWAN and Milesight D2D                                             | D2D commands do not pass through the network server                          |
| Antenna               | Internal                                                              | Enclosure, 86 box and metal back-box all affect the link                     |
| Frequency             | CN470 / RU864 / IN865 / EU868 / US915 / AU915 / KR920 / AS923-1/2/3/4 | Ordered variant; match the gateway band and channel plan                     |
| Tx power              | 16 dBm @868 MHz, 22 dBm @915 MHz, 19 dBm @470 MHz                     | Regional duty-cycle and dwell limits still apply                             |
| Sensitivity           | −137 dBm                                                              | Link-budget input; confirm RSSI/SNR on site                                  |
| Mode                  | OTAA / ABP, Class A                                                   | Downlinks only after an uplink                                               |
| LoRaWAN versions      | 1.0.2 and 1.0.3                                                       | WS156 does not list 1.1 (WS101 does)                                         |
| Channel mode          | Standard-Channel or Single-Channel                                    | Single-Channel restricts uplinks to one channel — a lab or dense-site option |
| Application port      | 85 by default                                                         | Keep uplinks and downlinks on the same port                                  |
| Display               | 2.9-inch B\&W e-ink, 128 × 296 px                                     | Static scene labels and custom pictures; slow refresh, weekly full refresh   |
| Scene buttons         | 6                                                                     | Each button maps to a scene, a press mode and optionally a D2D command       |
| Button light          | Blue, lit while the button is held                                    | Press feedback; status LED shows join/ACK                                    |
| Press timing          | Short ≤1.5 s; double within 1.5 s; long >1.5 s                        | Faster than WS101's 3 s thresholds                                           |
| Indicators            | 1 × internal reset button + 1 × LED indicator                         | LED shows join, success and ACK                                              |
| Power supply          | 2 × 590 mAh CR2450 coin cells                                         | Replace both cells together; observe polarity                                |
| Battery life (lab)    | Over 3 years                                                          | At a 1080-minute interval, 20 presses/day, 25 °C; guideline only             |
| Operating temperature | −10 to +50 °C, **e-ink screen 0 to 50 °C**                            | A cold lobby or unheated corridor can exceed the screen's range              |
| Relative humidity     | ≤90 % non-condensing                                                  | Condensation is not covered                                                  |
| Ingress protection    | IP30                                                                  | Indoor, dry                                                                  |
| Colour / material     | White, PC + ABS flame-retardant                                       | Wall plate appearance                                                        |
| Dimensions / weight   | 86 × 86 × 14 mm; 90 g with batteries                                  | Fits a standard 86 box; verify depth behind the plate                        |
| Installation          | Desktop, 3M tape, 86 box (two M4 screws)                              | No wiring required                                                           |
| Approvals             | CE, FCC, LoRaWAN Certified, RoHS                                      | No hazardous-area or life-safety certification is shown                      |

The **e-ink temperature limit** is easy to miss. The device is rated from −10 °C, but the screen itself is rated from 0 °C. A panel at an entrance door in a European winter, or in a chilled room, may be inside the electronics' range while the display is out of specification. Verify the location's lowest temperature before mounting.

### Button actions, active modes and LED behaviour

The WS156 has a richer button model than a simple button: each press is described by **which button**, the **active mode** configured for that button, and the **trigger event** that occurred. The timing is defined in General Settings:

| Action       | Definition                                      |
| ------------ | ----------------------------------------------- |
| Short press  | Press once (≤1.5 seconds)                       |
| Double press | Press twice (press interval within 1.5 seconds) |
| Long press   | Press once (>1.5 seconds)                       |

The **active mode** selects which patterns are enabled for the buttons:

| Active mode byte | Meaning                               |
| ---------------- | ------------------------------------- |
| `00`             | Short press                           |
| `01`             | Short press, double press             |
| `02`             | Short press, long press               |
| `03`             | Short press, long press, double press |

The **trigger event** byte says which pattern actually fired:

| Trigger event byte | Meaning      |
| ------------------ | ------------ |
| `00`               | Short press  |
| `01`               | Double press |
| `02`               | Long press   |

Note the ordering: on WS156 the trigger codes are `00` short, `01` double, `02` long — **not** the WS101 order (`01` short, `02` long, `03` double). A decoder shared between the two families will mislabel every press.

**LED behaviour.** The blue button light stays on until the button is released. The status indicator blinks while join requests are being sent, blinks twice when the device joins the network, and blinks once when an ACK is received from the network server.

**Rapid presses.** The guide notes that if one button is pressed more than 6 times in a row, the 7th and subsequent messages are delayed. Do not design an interaction that depends on seven rapid presses.

**User experience rule.** Six buttons with three press patterns each is more choice than a visitor will remember. Keep the documented mapping short: pick one active mode per button, write the scene name on the e-ink screen, and leave unused buttons blank or labelled "reserved".

### Installing and mounting the WS156

Three methods are documented: **desktop** placement, **3M tape** on a flat surface, and **86 box** mounting with two M4 screws into the back cover after it is removed. The guide warns to note the screen direction when installing — the panel has a fixed orientation and an upside-down mount will show the scene labels wrong.

* **Position.** Mount at eye or chest height beside the door or in the meeting room, where a person can read the e-ink labels and reach the buttons.
* **Environment.** Indoor, dry, IP30. Check the location's minimum temperature against the screen's 0–50 °C limit and its maximum against the device's +50 °C limit. Avoid direct sunlight, which heats dark surfaces, and condensation-prone walls.
* **RF.** Metal 86 boxes, metal partition walls, lift lobbies and mirrors reduce the link. Test a join and a press at the final position.
* **86 box.** Confirm the box depth and that the two M4 screws and the back cover align; check that the 86 box is not a metal enclosure.
* **Fixings.** Clean and dry the wall before applying 3M tape. On a gypsum wall, prefer the 86 box or the supplied screws over tape.
* **Screen protection.** Do not press hard on the e-ink surface with a tool; use a finger.
* **Labelling.** Record the device identity and the scene map on an asset register entry so a later change does not rely on the handwritten legend.

### Power-on, NFC configuration and join behaviour

1. **Power on.** Pull out the battery insulating sheet.
2. **Install the app.** Milesight ToolBox from the official store on an NFC-capable phone.
3. **Read.** Enable NFC, launch ToolBox in NFC mode, hold the phone's NFC area to the device and read. Remove a thick phone case; if a read fails, move the phone away and retry. The default password is `123456`; change it at first configuration.
4. **Network settings.** Choose OTAA or ABP, select the band that matches the gateway and, for US915/AU915 with default Milesight gateways, set the channel index 8–15. Choose Standard-Channel or Single-Channel mode. OTAA is required for Milesight IoT Cloud.
5. **Write and read back.** Apply the changes, write over NFC and re-read. Save a template only after the readback agrees, and only for the same model and band.
6. **Join.** Confirm the join request in the gateway log (indicator blinking as requests are sent) and the join accept on the server (blinks twice). Then confirm the first basic-information frame decodes to the label's serial number.
7. **Program the screen.** In ToolBox, set the six button labels or import pictures, click Preview, then Write over NFC, then Save as a template. See the screen section below.

Other documented settings are **confirmed mode** (resend once without ACK), **rejoin mode** (LinkCheckReq packets every report interval, or every double interval when the interval is ≤35 min, with a rejoin if no reply — OTAA only), **ADR mode**, **spreading factor**, **Tx power**, **RX2 data rate** and **RX2 frequency**. Rejoin mode sends "set number + 1" packets per the guide's note.

**Reporting interval.** The battery-level report interval defaults to **1080 minutes**. The downlink for the same setting is documented in seconds.

**Maintenance.** Firmware upgrade is performed in ToolBox and is supported **only in the Android version**; ToolBox operations are not available during the upgrade. Backup and restore are allowed only for the same model and frequency band. A factory reset is done by holding the internal reset button for more than 10 seconds until the indicator blinks quickly, or from ToolBox; it clears the site configuration.

### LoRaWAN identity, AppKey and payload framing

WS156 supports **LoRaWAN 1.0.2 and 1.0.3**, OTAA or ABP, Class A, default application port **85**, with default AppEUI `24E124C0002A0001`. On units produced since **Q4 2025** the default OTAA AppKey is the DevEUI repeated twice (for example `24e1241234567890` twice); earlier devices use `5572404C696E6B4C6F52613230313823`. Request a random AppKey if your policy requires one. ABP defaults use the legacy key for NwkSKey and AppSKey and the 5th–12th digits of the serial number as DevAddr; replace them before production.

The payload uses the little-endian channel/type/value structure:

> `Channel (1 byte) + Type (1 byte) + Data (N bytes)` repeated across the frame.

**Basic information** is sent at every join.

| Item             | Channel/type | Bytes | Value               |
| ---------------- | ------------ | ----- | ------------------- |
| Power on         | `ff 0b`      | 1     | `ff`                |
| Protocol version | `ff 01`      | 1     | `01` = V1           |
| Hardware version | `ff 09`      | 2     | e.g. `03 10` = V3.1 |
| Software version | `ff 0a`      | 2     | e.g. `03 01` = V3.1 |
| Serial number    | `ff 16`      | 8     | 16 digits           |

**Button message** is reported when a button is pressed.

| Channel/type | Bytes | Meaning                                                                                                                  |
| ------------ | ----- | ------------------------------------------------------------------------------------------------------------------------ |
| `ff 34`      | 3     | Byte 1: button number (1–6); Byte 2: active mode (`00`–`03`); Byte 3: trigger event (`00` short, `01` double, `02` long) |

**Battery level** is reported at the configured interval; at 1 % the device uploads one battery packet as a warning.

| Channel/type | Bytes | Meaning                             |
| ------------ | ----- | ----------------------------------- |
| `01 75`      | 1     | UINT8 percentage, e.g. `64` = 100 % |

The serial channel is **`ff 16` with 8 bytes / 16 digits**, the same as the CT10x and CT3xx families — and different from WS101's `ff 08` with 6 bytes.

### Worked payload decodes

**Basic information example from the guide:** `ff 0b ff ff 01 01 ff 16 65 92 b3 28 51 01 00 13 ff 09 01 00 ff 0a 01 02`.

* `ff 0b ff` — power on.
* `ff 01 01` — protocol version V1.
* `ff 16 65 92 b3 28 51 01 00 13` — serial number `6592b32851010013` (8 bytes, 16 digits).
* `ff 09 01 00` — hardware version V1.0.
* `ff 0a 01 02` — software version V1.2.

**Button message example from the guide.** Active mode is set to "Short Press, Double Press"; button 4 is short-pressed once: `ff 34 04 01 00`.

* `ff 34` — button message.
* `04` — button 4.
* `01` — active mode: short press and double press enabled.
* `00` — trigger event: short press.

**A second pattern, constructed from the documented tables** (not a guide example): `ff 34 01 03 02` would mean button 1, active mode `03` (short, long and double enabled), trigger event `02` = long press. Use it as a regression vector only after confirming the byte order against a real frame.

**Battery report.** `01 75 64` → 100 %. A single `01 75 01` is the 1 % warning.

**Length discipline.** A button frame is 5 bytes in total (`ff 34` plus 3 data bytes). Reject anything shorter rather than dropping a byte. There is no timestamp in the frame: the server receive time is all you have, so tag it with the gateway and the configured time zone.

### Downlink commands and remote configuration

Downlinks arrive on FPort 85 and — because the device is Class A — are delivered only when the device uploads a battery report or a button message. The guide states this explicitly. That means a remote change may take until the next scheduled report, or until somebody presses a button, before it is applied.

| Channel/type | Bytes       | Description                                                                                                    |
| ------------ | ----------- | -------------------------------------------------------------------------------------------------------------- |
| `ff 10`      | 1           | Reboot; data byte `ff` (`ff 10 ff`)                                                                            |
| `ff 03`      | 2           | Report interval, UINT16, unit seconds                                                                          |
| `ff c6`      | 2           | Confirmed mode: byte 1 `00` disable / `01` enable; byte 2 ACK times (1–5). Takes effect after reboot or rejoin |
| `ff 35`      | 8           | D2D key: the first 16 hex digits of the key; last 16 digits fixed as zero                                      |
| `ff 36`      | 3 per table | D2D spreading factor (byte 1) and frequency in Hz (bytes 2–3)                                                  |

Examples from the guide:

* **Reboot:** `ff 10 ff`.
* **Report interval 20 minutes:** `ff 03 b0 04`, because `04b0` = 1200 s = 20 minutes.
* **D2D key `12345678123456780000000000000000`:** `ff 35 12 34 56 78 12 34 56 78`.
* **D2D spreading factor DR5 (SF7) and frequency 505.7 MHz:** the guide prints `ff 36 05 a0 5e 24 1e` and decodes `1e 24 5e a0` = 505,700,000 Hz.

**Conflict to resolve before production.** The `ff 36` table says the command carries three bytes after the header (byte 1 spreading factor, bytes 2–3 frequency), but the worked example carries five bytes after the header and uses four bytes for the frequency. Confirm the exact encoding on the installed firmware, capture the response, and do not paste the example into an encoder without testing. The confirmed-mode command's "takes effect after reboot or rejoin" note is another reason to sequence remote changes carefully: write, reboot, wait for a fresh uplink, then read back.

### The e-ink screen: labels, pictures and refresh behaviour

The screen is programmed from ToolBox over NFC:

1. By default, each of the six buttons shows its number (1–6). Numbers can be replaced with any characters.
2. Choose **Custom** to import pictures. The guide recommends **128 × 270** pixels.
3. Click **Preview** to check the layout on the simulated screen.
4. Click **Write**, then hold the phone to the device to finish programming.
5. Click **Save** to store the display as a template, and **Import Template** to apply it to another panel.

Three behaviours matter operationally:

* **Fixed icons.** The e-ink screen shows fixed icons for the battery level, "device joins the network" and "device fails to join the network". You cannot remove them, so leave space for them in a custom layout.
* **Weekly refresh.** The panel performs a full-screen refresh once a week to remove ghosting. Expect a brief visible flash; it is normal.
* **Static content only.** E-ink is bistable: the image stays legible without power, which is why a battery panel can show labels for years. That same technology is slow to change, so treat the screen as printed signage, not a dashboard.

**Conflict to resolve.** The user guide recommends importing pictures at **128 × 270** pixels, while the datasheet states the screen is **128 × 296**. Use the guide's 128 × 270 for imports and verify the result in Preview; do not assume the datasheet figure is the import canvas.

**Temperature.** The datasheet limits the e-ink screen to **0–50 °C** although the device operates from −10 °C. In a cold entrance lobby the display may be sluggish or blank while the radio still works. Check winter temperatures at the mounting location.

### Milesight D2D control without a gateway

Each WS156 button can also send a **2-byte D2D command** directly to a Milesight D2D agent device.

1. Configure the **RX2 data rate** and **RX2 frequency** (the guide suggests changing defaults when many LoRaWAN devices are nearby).
2. Enable Milesight D2D and set a **unique D2D key** shared with the agent devices. The default key is `5572404C696E6B4C6F52613230313823`.
3. Enable the button(s) and enter the 2-byte hexadecimal command expected by the agent. The guide's example sends the command printed as `121` when scene button 1 is short-pressed.
4. Optionally enable **LoRa Uplink**: only then does a LoRaWAN uplink containing the corresponding alarm status follow the D2D command; otherwise nothing reaches the gateway.

**D2D is not a LoRaWAN uplink.** No network-server record and no gateway log entry are produced by a D2D-only press. If the platform must show the press, enable LoRa Uplink and test that path. Because RX2 is shared, any D2D change to RX2 frequency or data rate must be matched against the network server's RX2 settings.

### Reporting schedule, battery life and history limits

Battery level is reported on the configured interval (default 1080 minutes) and once when it drops to 1 %. Button presses are event-driven. Milesight quotes **over 3 years** on two CR2450 cells at a 1080-minute interval, 20 presses per day and 25 °C — a laboratory guideline, not a warranty. Cold temperatures, confirmed-mode retries, rejoin mode, D2D use and heavy pressing all shorten it. Replace both coin cells together and check the polarity.

There is **no documented local history** for WS156: no storage setting, no history channel, no history query. Server-side logs, gateway logs and the application audit trail are the history. Plan retention and time zones at the server.

### Site acceptance checks

1. **Identity:** model (confirm WS156; treat any WS136 as legacy), band, DevEUI, serial number, hardware/firmware revision, ToolBox password and location recorded.
2. **Batteries:** two CR2450 cells, correct polarity, insulating sheet removed, power-on confirmed; battery date logged.
3. **Join:** join requests visible in the gateway log, join accept on the server; AppKey rule, JoinEUI, band and channel mask confirmed.
4. **Basic information:** serial `ff 16` decodes to the label's 16-digit number; hardware and software versions stored.
5. **Button map:** every installed button produces the expected button number, active mode and trigger event for short, double and long press; a decoder regression vector exists.
6. **Screen:** labels legible from the user's standing position, orientation correct, fixed icons not obscured, custom images render as intended.
7. **Temperature:** location stays within 0–50 °C for the screen and −10 to +50 °C for the device.
8. **Downlink:** one harmless setting changed and read back after an uplink; reboot tested; confirmed-mode change sequenced with a reboot/rejoin.
9. **D2D (if used):** matching key, RX2 settings and 2-byte command; D2D-only and LoRa-Uplink modes tested separately.
10. **Evidence:** configuration export, screen template, button map, test results and firmware/decoder versions stored; end user shown the battery replacement.

### Troubleshooting

| Symptom                                      | Likely cause                                                                    | What to check                                                                                                    |
| -------------------------------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Screen blank after unpacking                 | Battery insulating sheet still in place; cells reversed or flat                 | Pull the sheet, check polarity, fit two new CR2450 cells                                                         |
| Screen looks faint or shows ghosting         | Normal e-ink behaviour; weekly full refresh pending; cold location              | Wait for the weekly refresh; check the temperature range; confirm the image in ToolBox                           |
| Labels upside down                           | Panel mounted in the wrong orientation                                          | Re-mount, noting the screen direction as the guide advises                                                       |
| Join requests seen at the gateway, no accept | AppKey/JoinEUI mismatch, wrong LoRaWAN version, replay state                    | Confirm the Q4-2025 DevEUI+DevEUI rule versus the legacy key, JoinEUI `24E124C0002A0001`, and the server profile |
| No join requests at the gateway              | Wrong band, channel mask, coverage, metal 86 box                                | Check the label band, set US915/AU915 channels 8–15 on Milesight gateways, test outside the box                  |
| Button press produces no uplink              | Not joined; button disabled in the active mode; D2D enabled without LoRa Uplink | Read over NFC; check the button's active mode and the D2D "LoRa Uplink" switch                                   |
| A double press is reported as a short press  | Active mode lacks double press, or the two presses were more than 1.5 s apart   | Set active mode `01` or `03`; press faster                                                                       |
| A long press is reported as a short press    | Active mode lacks long press                                                    | Set active mode `02` or `03`                                                                                     |
| Rapid presses are delayed                    | More than 6 presses in a row on one button                                      | Slow down; the guide says the 7th and later messages are delayed                                                 |
| Downlink appears to be ignored               | No uplink has occurred yet (Class A); confirmed-mode change not yet rebooted    | Queue the downlink, then press a button or wait for the report; reboot after `ff c6`                             |
| Battery shows 1 % soon after fitting         | Old or mixed cells                                                              | Fit two new CR2450 cells together                                                                                |
| NFC write fails mid-screen programming       | Phone moved during the write                                                    | Retry, keep the phone still, re-read to confirm                                                                  |
| After a reset the panel is silent            | Factory reset cleared keys and settings                                         | Re-commission over NFC                                                                                           |

### Frequently asked questions

**Is the WS136 still available?** Milesight's combined user guide revision V1.4 (29 June 2026) states that the WS136 is discontinued, and the WS136 product page returned 404 when reviewed. Confirm availability and spares with Milesight; do not order a WS136 line from a price list without written stock confirmation.

**What is the difference between WS156 and WS101?** WS156 is an 86 mm six-button scene panel with a 2.9-inch e-ink display; WS101 is a single-button trigger in a 50 mm square housing. WS156 uses 1.5-second press thresholds and `ff 34` button messages; WS101 uses 3-second thresholds and `ff 2e`. WS156's serial channel is `ff 16`; WS101's is `ff 08`.

**Why does the datasheet say 128 × 296 but the guide recommends 128 × 270 for pictures?** The two official sources disagree. Use the guide's 128 × 270 for image imports and check the result in Preview.

**How long do the batteries last?** Milesight quotes over 3 years at a 1080-minute report interval, 20 presses per day and 25 °C. Treat it as a guideline and plan an earlier check in cold or heavily used locations.

**Can the screen show live sensor values?** No. It is a static e-ink label programmed over NFC, with a weekly full-screen refresh and fixed battery/join icons.

**Is the panel rated for an unheated entrance?** The device is rated −10 to +50 °C but the e-ink screen only 0–50 °C. A location that drops below 0 °C is outside the screen's specification.

**Does the WS156 store button history?** No local history is documented. Use server logs and the application audit trail.

**Can I change the report interval by downlink?** Yes: `ff 03` with a UINT16 value in seconds; `ff 03 b0 04` sets 20 minutes.

**Does the WS156 need a gateway?** For LoRaWAN, yes. For D2D, no — but then nothing reaches the network server unless "LoRa Uplink" is enabled.

**Can I use Single-Channel mode?** Yes, the guide lists a Standard-Channel or Single-Channel mode. Single-Channel restricts uplinks to one channel and is best reserved for a controlled lab or a site with a single-channel gateway.

**Can I upgrade the firmware from an iPhone?** No — only the Android version of ToolBox supports the upgrade feature.

**Can I copy a screen template to another panel?** Yes, Save and Import Template in ToolBox; the configuration backup/restore rule is the same model and frequency band.

![Milesight WS156 smart scene panel](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws156/ws1x6-smart-scene-panel-small.png)

_The WS156 six-button LoRaWAN smart scene panel with its 2.9-inch black-and-white e-ink screen. Image: Milesight._ ![WS156 six-button front view](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws156/ws1x6-smart-scene-panel-6.png)

_Front view: six scene buttons under the e-ink screen, each mapped to a scene, a press mode and optionally a D2D command. Image: Milesight._ ![WS156 NFC configuration step](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws156/ws1x6-smart-scene-panel-nfc-configuration-1.png)

_NFC configuration in Milesight ToolBox: the phone is held near the NFC area to read and write the panel. Image: Milesight._ ![WS156 wall-plate mounting](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws156/ws1x6-smart-scene-pane-installation-2.png)

_Line drawing of the WS156 mounted on its wall plate. Image: Milesight._ ![WS156 mounting on an 86 back box](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws156/ws1x6-smart-scene-panel-installation-1.png)

_Mounting on a standard 86 back box: the panel is held by screws through the plate. Image: Milesight._ ![WS156 desktop and 3M tape placement](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/ws156/ws1x6-smart-scene-panel-installation-3.png)

_Desktop and 3M-tape placement: the panel can stand on a desk or be adhered to a flat surface. Image: Milesight._

### Official downloads and reference conflicts

| Official source             | Link                                                                                  |
| --------------------------- | ------------------------------------------------------------------------------------- |
| WS156 product page          | https://www.milesight.com/iot/product/lorawan-sensor/ws156                            |
| WS136 & WS156 user guide    | https://resource.milesight.com/milesight/iot/document/ws136%26ws156-user-guide-en.pdf |
| WS136 & WS156 datasheet     | https://resource.milesight.com/milesight/iot/document/ws136%26ws156-datasheet-en.pdf  |
| Milesight decoder reference | https://github.com/Milesight-IoT/SensorDecoders                                       |
| Milesight download centre   | https://www.milesight.com/iot/resources/download-center/                              |
| Milesight support portal    | https://support.milesight-iot.com                                                     |

**Documented conflicts and gaps.**

1. **WS136 discontinued.** User guide V1.4 (29 June 2026) records "WS136 is discontinued"; the WS136 product page returns 404; the current datasheet covers the WS156 only. No WS136-only specification is published here.
2. **Custom-image resolution.** The guide recommends 128 × 270 pixels for imported pictures; the datasheet gives the screen as 128 × 296. Use the guide value and check Preview.
3. **D2D spreading factor / frequency command length.** The `ff 36` table says three bytes; the worked example carries five. Confirm the encoding on the firmware.
4. **e-ink temperature.** Device −10 to +50 °C, screen 0 to 50 °C — the lower limit differs.
5. **Reporting-interval units.** ToolBox shows minutes (default 1080); the `ff 03` downlink is UINT16 seconds (`b004` = 1200 s = 20 min).
6. **Trigger-code order.** WS156 uses `00` short, `01` double, `02` long — different from WS101's `01/02/03`.
7. **Confirmed-mode timing.** `ff c6` only takes effect after a reboot or rejoin.
8. **No local history section** is documented for WS156 or WS136.
9. **No LoRaWAN 1.1 listing** for WS156 (unlike WS101, which lists 1.1).

### LoRaWAN identity, keys and network-server profile

WS156 is a **Class A LoRaWAN application endpoint** on **FPort 85**. The radio sleeps between uplinks; a downlink is delivered only in a receive window that follows an uplink. That single fact changes how a remote configuration change should be scheduled: queue it before a periodic battery/current report or press the button, then read the result back. Do not treat a command as applied simply because the network server accepted it into a downlink queue.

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

### Installation, access, safety and human factors

WS156 is an **indoor Class A wireless control/trigger device** with an internal antenna, an IP30 enclosure and a press-button interface. It is not a mains switch, a certified emergency call system, a fire alarm, a door-release safety circuit or a substitute for a wired life-safety device. Place it where a person can see and reach it comfortably, away from standing water, steam, dust-producing processes, direct sun and strong metal shielding. Test the radio link at the intended mounting position rather than on a desk in the same room as the gateway.

WS156 has six scene buttons and uses **1.5-second** press thresholds: short press ≤1.5 s, double press within 1.5 s and long press >1.5 s. Each event is reported as button number, active mode and trigger event, where the trigger code is `00` short, `01` double and `02` long — the reverse of the WS101 convention. The blue button light stays on while a button is held and the status LED blinks on join and ACK. Keep the mapping short: one active mode per button, the scene name on the e-ink screen, and unused buttons left blank.

Agree a simple physical legend with the end user: what each press pattern does, what feedback they should see or hear and what to do if the network is down. Avoid assigning a safety-critical operation to a double press unless the user can reliably perform it. Label the device, record the installation location, and keep the written operating instruction with the site's asset register.

WS156 runs on two **CR2450** coin cells (590 mAh each), not the single ER14335 used by WS101. Replace both cells together and observe the polarity; mixed or partly depleted cells cause early low-battery reports. The e-ink screen is specified for **0–50 °C** — a cold store, outdoor porch or sunny window can freeze or fade the display even while the radio still works. Milesight quotes over 3 years at a 1080-minute interval, 20 presses a day and 25 °C; treat that as a laboratory baseline.

Use only the specified battery chemistry and size, insert it with the polarity shown in the guide, and dispose of cells under local rules. Do not fit an alkaline substitute. A low-battery report at 1% is a warning to plan replacement, not permission to ignore the device until it goes silent. For a battery-powered wall device, check screw/tape/lanyard security, battery access and the case latch after every battery change.

NFC configuration is convenient but is not a security boundary on its own. Change the default ToolBox password, keep the phone case thin enough for a stable NFC read, write the settings, then **read them back**. Back up a template only for the same model and frequency band. Configuration backups can contain keys; store the JSON file as sensitive material and delete temporary exports from personal phones. Firmware upgrade is supported only in the Android version of Milesight ToolBox; plan an Android device for maintenance even if the site uses iOS for day-to-day reads.

**D2D and the shared RX2 window.** WS156 ships with the documented default D2D key (`5572404C696E6B4C6F52613230313823`) — change it for production and share the same key, spreading factor, frequency and 2-byte command with the agent device. D2D uses the same RX2 window as LoRaWAN, so any D2D change to RX2 frequency or data rate must match the network server's RX2 settings. As with WS101, D2D alone sends nothing to the network server; enable "LoRa Uplink" if the platform must record the press.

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

**Related OpenELAB guides:** [Milesight hub](./) · [WS101](milesight-ws101-smart-button.md) · [CT3xx](milesight-ct3xx-smart-current-transformer.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
