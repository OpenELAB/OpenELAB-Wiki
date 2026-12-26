---
description: >-
  Dragino LDS02 guide: two-part magnetic door sensor, LDS02-XXX band codes, 2x
  AAA LR03 battery life 16,000-70,000 uplinks, LDWS v2.4 hardware variant,
  magnet installation and 10 mm gap, OTAA joining on
keywords:
  - Dragino LDS02
  - LDS02 LoRaWAN door sensor
  - LDS02 payload decoder
  - LDS02 FPort 10
  - LDS02 open count
  - Dragino door sensor
  - LDS02 downlink commands
  - LDS02 AT commands
  - LDS02 battery life
  - LDS02 EDC mode
  - LDS02 timeout alarm
  - LDS02 manual
  - LDS02 setup guide
  - LDS02 troubleshooting
  - LoRaWAN door contact sensor
  - LDS02 vs LDS01
---

# Dragino LDS02 LoRaWAN Door Sensor: FPort 10 Payload, Open-Count Decoding and Downlinks

{% hint style="info" %}
**The Dragino LDS02 is a two-part magnetic door sensor — sensor body plus a separate magnet — that reports door state, total open count and last-open duration in one 10-byte FPort 10 uplink.** It runs on two AAA LR03 cells for "approximately 16,000 to 70,000 uplink packets", is LoRaWAN 1.0.3 Class A, and sends one keep-alive a day (default TDC 24 h) plus one frame per open/close event. **The LDS02 has no water-leak sensing: the `water_leak_status` bit and the alarm byte in the frame layout belong to the LWL02 leak sensor that shares the same payload.**
{% endhint %}

### What the Dragino LDS02 is — and what it is not

The **Dragino LDS02** is a LoRaWAN door sensor: "designed to detect door open/close status and send data to a LoRaWAN Network Server". Users "can view the door status, open time, and open counts in an IoT platform" — the counting and timing happen on board, so the platform only displays the numbers.

**The hardware.** A slim white enclosure (**69.2 × 29.2 × 14.8 mm**) and a smaller matching magnet are the two halves of the sensor. The body goes on the door frame, the magnet on the door panel; when the door closes, the arrows moulded into the housings line up and the sensor reports "closed". Two **AAA LR03** cells power it, quoted for "approximately 16,000 to 70,000 uplink packets".

**What one 10-byte frame on FPort 10 carries:** the **door state** (one bit), the **total open events** (24-bit counter), the **last open duration** in minutes (24-bit), the **battery voltage** in millivolts, and a **timeout-alarm bit**. A second, shorter frame exists: with **EDC mode** enabled the LDS02 sends a 5-byte report on **FPort 7** every time a chosen number of open (or close) events has accumulated.

**What it is not.**

* **Not a water-leak sensor.** The frame layout and the official decoder carry a `water_leak_status` bit and an alarm byte inherited from the **LWL02** leak sensor, which shares the 10-byte frame. The manual's table labels the alarm byte "Only used in LWL02 — Always 0x00".
* **Not a door lock, tamper switch or position sensor.** There is one binary state: open or closed.
* **Not an ambient sensor.** No temperature or humidity is measured; §1.3's figures are the _operating_ range of electronics plus battery.
* **Not over-the-air updatable.** "Firmware upgradable via program port" (§1.2) means a DAPLINK probe and PSoC Programmer — not a LoRaWAN OTA update.
* **Not a guaranteed five-year battery.** Dragino quotes a packet count, not a calendar life.

### Order codes, band variants and packing data

The order code is **`LDS02-XXX`**, where `XXX` is the frequency band. §8 lists nine: **EU433, EU868, KR920, CN470, AS923, AU915, US915, IN865, CN779**. §1.2's feature list names only eight — it omits CN779 — so treat the §8 order list as the catalogue. The band lives in firmware: a unit ordered for one band can be re-flashed for another with the matching image (§7.2).

**What one box contains.** §9: "Package Includes: LDS02 x 1". The magnet is one half of the two-part sensor of §3 — without it there is no detection — but the packing list does not itemise it. If it is lost, the retailer workbook has a replacement row: IoT-Shop **DG-Magnet-LDS02**, "Replacement Magnet for DG-LDS02-868", **€5.83 including VAT** (row 121, 18 December 2026), a single listing flagged "Single listing / match not confirmed".

**Dimensions.** §9 gives "Device Size: 69.2 x 29.2 x 14.8 mm" and prints "Weight: g" with no value. Nothing else is published: no enclosure material, no IP or IK rating, no screw or tape part numbers, no magnet part number on the Dragino page.

### Official specifications

The table gathers what §1.2, §1.3, §4.3, §4.6 and §5 state.

| Item                  | Specification                                                                      |
| --------------------- | ---------------------------------------------------------------------------------- |
| LoRaWAN               | 1.0.3, Class A                                                                     |
| Bands                 | EU433, EU868, KR920, CN470, AS923, AU915, US915, IN865, CN779 (§8)                 |
| Activation            | OTAA; DevEUI, AppEUI (JoinEUI), AppKey on a sticker in the box                     |
| Sensing               | Door open / closed, magnet-actuated two-part sensor + magnet                       |
| Detection gap         | "\~ 10 mm" minimum gap between sensor and magnet at which the state changes        |
| Counting              | Total open events (24-bit) and last-open duration in minutes (24-bit)              |
| Uplink payload        | FPort 10: 10 bytes; FPort 7: 5 bytes in EDC mode                                   |
| Default interval      | TDC 24 hours — "the default TDC is 24 hours"                                       |
| Event uplinks         | One per open and per close while `AT+DISALARM=0` (the default)                     |
| Timeout alarm         | `AT+TTRIG=1,<s>` / downlink `0xA9` — sets bit 0 of byte 9 of FPort 10              |
| EDC mode              | Firmware v1.8.2+; `AT+EDC=aa,bb` / downlink `0x02`                                 |
| Battery               | 2 × AAA LR03, replaceable                                                          |
| Battery life          | "approximately 16,000 to 70,000 uplink packets"                                    |
| Low battery           | vendor text: replace when the platform shows about 2.1 V                           |
| Operating temperature | −10…50 °C with a standard AAA; −40…60 °C with a special cell such as Energizer L92 |
| Dimensions            | 69.2 × 29.2 × 14.8 mm                                                              |
| Configuration         | AT commands on the UART (115200 baud, password 123456) or LoRaWAN downlink         |
| Firmware update       | SWD via DAPLINK + PSoC Programmer 3.27.1; shared with the LDS01                    |
| LED                   | one tri-colour LED — behaviour table in the hardware-variant section               |
| Reset                 | RESET button: inside the case (old version) or through a pin hole (LDWS v2.4)      |

**Not published:** weight (§9 field blank), ingress protection (no IP number anywhere), current consumption (no sleep, join or transmit figures), radio power or sensitivity, antenna type, enclosure material, and whether the sensing element is a reed switch or a Hall sensor. Nor is there any debounce or minimum-pulse-width figure.

### Retailer listings versus the official documentation

The 18 December 2026 Dragino retailer workbook carries **two LDS02 rows**: the sensor (row 251) at three retailers and a replacement magnet (row 121) at IoT-Shop only.

| Retailer             | SKU               | Price as listed | VAT   |
| -------------------- | ----------------- | --------------- | ----- |
| EXP-Tech             | `LDS02-EU868`     | €15.75          | excl. |
| IoT-Shop             | `DG-LDS02-868`    | €18.92          | incl. |
| Antratek             | `LDS02-EU868`     | €19.95          | excl. |
| Antratek             | `LDS02-EU868`     | €23.74          | incl. |
| IoT-Shop (accessory) | `DG-Magnet-LDS02` | €5.83           | incl. |

**Reading the numbers.** EXP-Tech's €15.75 excl. is the lowest ex-VAT figure. IoT-Shop's €18.92 incl. is about €15.90 net at the German 19 % rate — within cents of EXP-Tech. Antratek's €19.95 excl. (€23.74 incl.) is the most expensive by roughly a quarter. All three list EU868; none of the other eight band codes appears, so other bands come from a distributor.

**SKU provenance.** The row 251 note reads "Normalized SKU; IoT-Shop SKU URL-derived": `DG-LDS02-868` is reconstructed from the IoT-Shop URL, not printed by Dragino. The order code is `LDS02-EU868`, as Antratek and EXP-Tech list it. Match basis: "Model / shared family".

| Retailer wording                           | What the documentation says                                                         |
| ------------------------------------------ | ----------------------------------------------------------------------------------- |
| "LoRaWAN Door Sensor"                      | matches §1.1                                                                        |
| "Door / Window sensor" (IoT-Shop URL slug) | reasonable — the two-part sensor works on a window; the manual speaks only of doors |
| "868" in `DG-LDS02-868`                    | EU868, i.e. `LDS02-EU868`                                                           |
| "2 × AAA, 16,000–70,000 uplinks"           | matches §1.1; a packet count, not a warranty                                        |
| "up to X years" (if a listing claims it)   | not a Dragino statement for the LDS02; §5.2 defers to a separate battery guide      |

**The workbook's manufacturer link is a family page.** The "Manufacturer official webpage" cell for row 251 points to `…/item/181-lds02n-lds02.html`, a page titled for the **LDS02N/LDS02** pair — the LDS02N is the NB-IoT variant in the same enclosure. Check which section you are reading. The documentation link is unambiguous: the LDS02 wiki page used as the source for this guide.

### Hardware variants: the LDWS v2.4 PCB and what changed

§1.7: "Starting from the LDWS v2.4 motherboard, we made adjustments to the button and LED light of LDS02, and the corresponding adjustments were also made to the shell at the same time." Two units bought a year apart can look different. Three visual checks:

| Feature           | Old version                                | New version (LDWS v2.4)                                 |
| ----------------- | ------------------------------------------ | ------------------------------------------------------- |
| RESET button hole | smaller hole, at the original LED position | larger hole, in line with the RESET button on the board |
| LED               | small hole directly above the shell        | thinner circular area below the RESET hole              |
| Arrow marking     | fully recessed arrow                       | edge-embossed arrow                                     |

![Dragino LDS02 old and new hardware versions side by side with LED and RESET hole annotated](https://wiki.dragino.com/assets/images/image-20250507161458-4-fd2d5e6ef9ed47305c45b45c30dd137d.jpeg)

_§1.7.1 "Actual appearance comparison": the old version (left) has the LED above a small hole; the LDWS v2.4 version (right) has a larger RESET hole with the light pipe below it and an embossed arrow._

On the old version the RESET button is inside the enclosure and "the housing has to be opened for access"; on the new one it "can simply be pressed with a thin pin without opening the case" (§1.7.2). A maintenance procedure should say which version is on site — the difference is "take the lid off" versus "poke a paperclip in".

**The LED.** One LED, three colours (§1.7.2):

| Action              | LED behaviour                          |
| ------------------- | -------------------------------------- |
| Power on            | GREEN 1 s, then RED 1 s, then BLUE 1 s |
| Joined successfully | GREEN for 5 s                          |
| Uplink sent         | GREEN blinks once                      |
| Downlink received   | BLUE blinks once                       |

![Dragino LDS02 reset hole and LED being pressed with a pin](https://wiki.dragino.com/assets/images/image-20250507172832-6-6ead21b278abc0aaecd13d803bc301bc.png)

_§1.7.2: a pin in the RESET hole of the LDWS v2.4 enclosure, the LED just below it glowing blue — what a downlink looks like from outside._

Read it from outside: the three-blink sequence says the cell is in and the board booted; the 5-second green says the join was accepted; a single green blink is every uplink; a blue blink is a downlink. Counting green blinks on a working door is the cheapest liveness check there is.

### Installation: the magnet, the arrows and the 10 mm gap

§3: "The LDS02 has two parts: sensor and the magnet. These parts can be attached to a surface using either screws or double-sided tapes." The manual's example: sensor part on the door frame, magnet on the door panel.

**Method one — screws.** Detach the bottom lid of each part; "you will notice two holes on each bottom lid for inserting screws". Fix the lids to the surface "ensuring a minimal gap between them", then snap the tops back on — "you will hear a clicking sound once they are securely fitted together".

![Dragino LDS02 and magnet bottom lids with screw holes, exploded view](https://wiki.dragino.com/assets/images/image-20231222111730-1-305f47c87acfb89cb4d22fea47a56440.jpeg)

_§3 method one: both bottom lids detached and screwed down, the sensor body and magnet shell ready to click back on._

**Method two — adhesive pads.** "The double-sided adhesive pad included with the LDS01 has a pre-cut section that can be attached to the bottom of the magnet enclosure (first remove the protective backing of one side only)." The remaining section goes on the sensor bottom lid; then press both onto the surface "ensuring a minimal gap between them". (The sentence says "LDS01" — a copy from the sibling page; the photograph is an LDS02.)

![Dragino LDS02 and magnet with double-sided adhesive pads applied to the bottom lids](https://wiki.dragino.com/assets/images/image-20231222111834-2-2dc370ba70be3a3346c705169fa5399a.jpeg)

_§3 method two: the pre-cut adhesive pads on the magnet and sensor lids, protective backing shown._

**Aligning the two halves.** "When installing the LDS02, make sure to install it as shown below so that the marks align closely when the door is closed." The marks are the arrows.

![Dragino LDS02 arrows aligned when the door is closed, with the open-close gap annotated](https://wiki.dragino.com/assets/images/1654680716522-793-c5bf91d86b35dc271afabf9029342511.png)

_§3: the arrows on sensor and magnet must sit opposite each other with the door closed — "two arrows close to each other: door close; two arrows far away: door open"._

**The switching threshold.** "Open/Close threshold range (the minimum gap between sensor enclosure and the magnet enclosure): \~ 10 mm." That is the number to quote when a fitter asks how square the mounting must be, and the first thing to measure when the state sticks.

**Not covered:** how far off-centre the magnet may sit, mounting on steel doors or frames, proximity to other magnets or a door closer. The manual shows two flat wooden surfaces. On steel, test the indication before committing the adhesive.

### Power on, LED diagnostics and the first join

**Powering up.** "When receive the LDS02, open the enclosure and insert two AAA batteries to power it. The LED will blink when the device is powered on" — green 1 s, red 1 s, blue 1 s.

**If it does not join.** "If the device does not join the network within a reasonable period, please either remove the battery to conserve power." A factory-fresh sensor with no gateway nearby will keep retrying and keep drawing current: take the cells out and finish the network configuration first.

**OTAA by default.** "The LDS02 is configured as a LoRaWAN Class A device by default. It contains a DevEUI, AppEUI, and AppKey, which allow it to join a LoRaWAN network using OTAA." The values are printed on a sticker in the box.

![Dragino LDS02 OTAA registration sticker with DevEUI, AppEUI, AppKey and serial number](https://wiki.dragino.com/assets/images/image-20230426084924-1-2d08515ad171ffeaa78fda6161717b08.png)

_§4.1 the OTAA key sticker — DevEUI, AppEUI and AppKey for this unit, a serial number and a QR code. The photograph is partly masked._

**The order that works.**

1. **Note the three keys** from the sticker (or scan the QR code).
2. **Register the device on the server first** — §4.1: "you need to configure these keys and identifiers with the LoRaWAN network server first, and then power on the LDS02".
3. **Insert two AAA cells**: green-red-blue, then the join request.
4. **Watch for the 5-second green** — "Joined successful".
5. **Open and close the door once**: two uplinks, one green blink each.

**If the server's keys must be used instead.** "If you cannot set the device registration information… in the network server, you must use the information generated by the network server, which differs from the information already stored on the device. In this case, you can use AT Commands to write the new information" — a USB-TTL adapter on the internal UART.

**Class A means downlinks follow uplinks.** The LDS02 is not Class C: a queued downlink is delivered in the receive window after the next uplink — the daily keep-alive, or the next door event. That is the answer to most "I sent the downlink and nothing happened" reports.

### Registering the LDS02 in The Things Stack (v3)

§4.2 walks through a The Things Stack join; the drawing is Dragino's standard end-node topology.

![Dragino LDS02 to The Things Stack to ThingsEye network diagram](https://wiki.dragino.com/assets/images/LDS02-tts-26261cc589d8e0c589dd4819c64c5553.jpg)

_§4.2 network diagram: uplinks from the LDS02 reach a gateway (an LPS8N in the drawing) and The Things Stack; ThingsEye subscribes for dashboards and can send downlinks back through the stack._

**Prerequisites (§4.2.1):** the sensor installed (magnet on the door, body on the frame) and coverage from The Things Stack community network or a private deployment.

**Device Repository route.**

1. Sign in to The Things Stack (the manual uses the free **Sandbox**), create an application, then **End devices → + Register end device**.
2. **Input method**: "Select the end device in the LoRaWAN Device Repository". Then **brand** "Dragino Technology Co., Limited", **model** "LDS02 - Door Sensor", **hardware ver** "Unknown", **firmware ver** "1.6".
3. Choose the **profile (region)** and **frequency plan** that match the unit.
4. Put the **AppEUI** in the **JoinEUI** field and confirm — the console answers "This end device can be registered on the network".
5. Fill in **DevEUI**, **AppKey** and a unique **end device ID**; select **View registered end device** under "After registration"; press **Register end device**.
6. Open **Live data**, power the sensor, and look for the **Join-request** / **Join-accept** pair followed by FPort 10 uplinks.

**Manual route.** Where the repository entry is not offered, register by hand with the same keys: LoRaWAN 1.0.3, the RP002 regional parameters for your region, OTAA, Class A.

**The repository lags the firmware.** The screenshot's Device Repository entry is **firmware 1.6**, while §7.7 tells users with rejoin problems to update to **v1.8 or above**, and EDC mode / SETCNT arrived in **v1.8.2** (§4.7–§4.8). The FPort 10 payload is the same in all three; what you lose on v1.6 is the FPort 7 frame and the count-preset commands.

**What to look for.** Join-request, Join-accept, then a **10-byte FPort 10 uplink** decoding to the fields in the next section. Join attempts with no accept point at the frequency plan or the sub-band before they point at hardware.

### Uplink FPort 10: the ten-byte door-status payload

§4.3.1 defines the sensor-value frame: ten bytes on **FPort 10**, sent "in the following cases":

* **TDC** — "the default TDC is 24 hours, so this data is automatically sent every 24 hours".
* **Door events** — "this data is sent each time the door is opened or closed, AT+DISALARM=0 (default)".

| Bytes | Size | Field                   | Encoding                                                                                                   |
| ----- | ---- | ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| 0–1   | 2    | Door State & BAT        | bit 15 (`0x8000`) = door open; bit 14 (`0x4000`) = `water_leak_status`, LWL02 only; bits 13–0 = battery mV |
| 2     | 1    | MOD                     | working mode — 1 for the LDS02 (decoder also knows 2 = leak, 3 = empty, both LWL02)                        |
| 3–5   | 3    | Total open door events  | 24-bit big-endian count                                                                                    |
| 6–8   | 3    | Last door open duration | 24-bit big-endian, **minutes**                                                                             |
| 9     | 1    | Alarm                   | bit 0 = timeout alarm; the manual's label says "Only used in LWL02 · Always:0x00"                          |

**The first two bytes carry two things at once** — which is why the manual's formula masks:

```
battery_mV = ((bytes[0] << 8) | bytes[1]) & 0x3FFF
door_open  = (bytes[0] & 0x80) ? 1 : 0
```

`0x3FFF` keeps the low fourteen bits and discards bit 15 (door) and bit 14 (LWL02 leak).

**Byte 2 — MOD.** "If the payload is: 01, the MOD is 1." Fixed at 1 on the LDS02; a decoder reporting 2 for an LDS02 is reading an LWL02 frame.

**Bytes 3–5 — total open events.** A 24-bit counter: "If payload is: 00 00 93, the total is 147 events." It counts opens, not closes, and the daily keep-alive does not reset it.

**Bytes 6–8 — last open duration.** "If the payload is: 00 00 25, the last door open duration is 37 minutes." The _last_ open only — no history is kept.

**Byte 9 — the alarm bit.** §4.3.1 calls the byte "Always:0x00", but §4.6 says the timeout alarm sets "the lowest bit of the 10th byte". Both sentences are in the manual; §4.6 is the LDS02 behaviour.

**What a decoder returns.** `LDS02_Decoder_1.8.2.txt` gives `BatV`, `door_open_status`, `water_leak_status` (meaningless here), `mod`, `alarm`, `open_times`, `open_duration` and `Node_type: "LDS02"`.

### Worked decoding examples for FPort 10

The manual gives each field a tiny example. Assembling them into full frames makes the arithmetic checkable.

**Frame A — open door, 147 opens so far, last open lasted 37 minutes.**

```
D1 52 01 00 00 93 00 00 25 00
```

| Step               | Arithmetic                          | Result                |
| ------------------ | ----------------------------------- | --------------------- |
| Battery            | `0xD152 & 0x3FFF` = `0x1152` = 4434 | **4434 mV** (4.434 V) |
| Door state         | `0xD1 & 0x80` = `0x80` ≠ 0          | **open**              |
| MOD                | byte 2 = `0x01`                     | working mode 1        |
| Open events        | `0x000093` = 147                    | **147 events**        |
| Last open duration | `0x000025` = 37                     | **37 minutes**        |
| Alarm              | byte 9 = `0x00`                     | no timeout alarm      |

Note the mask: raw `0xD152` is 53,586; only after `& 0x3FFF` is it the 4434 mV the manual quotes. A decoder that forgets the mask reports 53.586 V.

**Frame B — freshly powered, never opened.**

```
0B 88 01 00 00 00 00 00 00 00
```

→ `0x0B88 & 0x3FFF` = **2952 mV** (the manual's "Example 1"); `0x0B & 0x80` = 0 → **closed**; MOD 1; **0** events; **0** minutes; alarm `0x00`.

**Frame C — one open event of one minute.** Put `01` in the counter and `01` in the duration:

```
0B 88 01 00 00 01 00 00 01 00
```

→ 2952 mV, closed, MOD 1, **1 event**, **duration 1 minute** (the manual's "00 00 01 → 1 minute").

**What "last open duration" is not.** Not an average, not a running total; it is overwritten on every open and reported in whole minutes.

### EDC mode on FPort 7: one uplink every N events

§4.7 describes **EDC mode**, added in **firmware v1.8.2**: "when the cumulative number of opening/closing reaches the set count value, LDS02 will send the packet." It batches event uplinks — a door opened two hundred times a day sends a handful of frames instead of four hundred.

| Command        | Function                                                    | Response             |
| -------------- | ----------------------------------------------------------- | -------------------- |
| `AT+EDC?`      | show the setting                                            | `0,0` (default) `OK` |
| `AT+EDC=aa,bb` | `aa`: 0 = count **close** events, 1 = count **open** events | `OK`                 |
| `AT+EDC=aa,bb` | `bb`: cumulative count at which a packet is sent            | `OK`                 |

**Downlink** — Type Code **`0x02`** plus four bytes:

* `02 01 00 00 0A` = `AT+EDC=1,10` → "a packet for every 10 increases in the open\_count".
* `02 00 00 00 14` = `AT+EDC=0,20` → "a packet for every 20 increases in the close\_count".

So the frame is `02` + `aa` + `00 00` + `bb`.

**The prerequisite that is easy to miss.** §4.7: "To use the EDC mode, you need to set AT+DISALARM=1 (downlink payload: A701), so that LDS02 will send packets only when the TDC time and cumulative count reach the set value." With `DISALARM=0` you still get the FPort 10 event frames and the FPort 7 report on top.

**The FPort 7 frame — 5 bytes.**

| Bytes | Size | Field          | Encoding                                                                           |
| ----- | ---- | -------------- | ---------------------------------------------------------------------------------- |
| 0–1   | 2    | EDC\_MOD & BAT | bit 15: 1 = counting **OPEN** events, 0 = **CLOSE** events; bits 13–0 = battery mV |
| 2–4   | 3    | Times          | number of open or close events accumulated                                         |

(The manual heads those columns "byte 2 | 3" — a typo; the fields are 2 bytes and 3 bytes.)

**Decoding the manual's examples.**

* `8C 60 00 00 0A` → `0x8C60 & 0x3FFF` = `0x0C60` = **3168 mV**; `0x8C & 0x80` ≠ 0 → **OPEN**; `0x00000A` = **10** events. This is `AT+EDC=1,10`.
* `0C 60 00 00 14` → `0x0C60` = **3168 mV**; `0x0C & 0x80` = 0 → **CLOSE**; `0x000014` = **20** events. This is `AT+EDC=0,20`.

**Where the modes overlap.** With EDC active, FPort 7 frames arrive on the count threshold and FPort 10 frames on the TDC timer. A rule that reads only FPort 10 still gets the live door state daily. Decode **both ports**: the 1.8.2 decoder returns `edc_mod` and `times` for FPort 7.

### Downlink command reference

§4.4 lists the control downlinks. All are raw hex; the first byte is the Type Code.

| Code   | Function                  | Size  | Example           | Meaning                                                   |
| ------ | ------------------------- | ----- | ----------------- | --------------------------------------------------------- |
| `0x01` | TDC — keep-alive interval | 4     | `01 00 00 3C`     | keep-alive = `0x3C` = 60 s                                |
| `0x02` | EDC mode                  | 5     | `02 01 00 00 0A`  | `AT+EDC=1,10`                                             |
| `0x04` | RESET                     | 2     | `04 FF`           | reset the LDS02                                           |
| `0x05` | Confirmed / unconfirmed   | 2     | `05 00` / `05 01` | 00 unconfirmed, 01 confirmed                              |
| `0x21` | RPL                       | 2     | `21 03`           | §7.7: equals `AT+RPL=3`                                   |
| `0xA6` | Clear counting            | 2     | `A6 01`           | resets the count **and** the time                         |
| `0xA7` | Alarm on / off            | 2     | `A7 01` / `A7 00` | `AT+DISALARM=1` / `=0`                                    |
| `0xA8` | ADR / data rate           | 3     | `A8 00 01`        | `aa` 1 enable ADR, 0 disable; `bb` DR (valid after ADR=0) |
| `0xA9` | Alarm timeout             | 4     | `A9 01 00 1E`     | `AT+TTRIG=1,30`                                           |
| `0xAA` | Set count                 | 4 / 5 | `AA 00 00 00`     | initialise the open count to 0                            |

**Sending one from The Things Stack.** §4.4's screenshot shows the console's downlink form: choose **FPort**, type the hex **Payload**, press **Schedule downlink**.

![The Things Stack Schedule downlink screen with FPort 1 and payload 01 00 00 3C](https://wiki.dragino.com/assets/images/1654673412319-976-62e359b8d66dd23c8077c6c96ef492f3.png)

_§4.4 the console's downlink form: FPort "1" and payload `01 00 00 3C` — the TDC command that sets the keep-alive to 60 seconds._

**A note on the port.** The screenshot enters **FPort 1**. The manual's text does not tie these control commands to a port — the parser reads the first payload byte. Use the port the console shows and keep it consistent across the fleet.

**Class A timing.** A downlink is transmitted after an uplink. Schedule it, then open the door once (or wait for the keep-alive) so the sensor transmits and the command is delivered.

**What each does.** `04 FF` restarts the sensor; `A6 01` zeroes both counters; `A7 01` stops per-event uplinks, leaving the TDC frame and any EDC reports; `A8 00 01` disables ADR and pins DR1; `05 01` makes every uplink confirmed (each then expects an acknowledgement).

### Timeout alarm: "door left open" with AT+TTRIG and 0xA9

§4.6 adds a second reason to transmit: the door has been open too long. "The LDS02 can monitor the timeout for a status change. This feature can be used to monitor events such as a fridge being left open for too long."

**By AT command.**

* `AT+TTRIG=1,30` — "when the status changes from closed to open, and the device remains in the open status for more than 30 seconds, the LDS02 will send an uplink packet. The Alarm bit (the lowest bit of the 10th byte of the payload) in this uplink packet is set to 1."
* `AT+TTRIG=0,0` — "Default value, disables the timeout alarm."

**By downlink** — `0xA9 aa bb cc`: `aa` = "status to be monitored" (`01` = open, as in the example); `bb cc` = timeout in **seconds**, big-endian. `A9 01 00 1E` = `AT+TTRIG=1,30`; `A9 00 00 00` = disabled.

| Timeout | Seconds | `bb cc` | Typical use       |
| ------- | ------- | ------- | ----------------- |
| 30 s    | 30      | `00 1E` | manual's example  |
| 2 min   | 120     | `00 78` | cold-room door    |
| 5 min   | 300     | `01 2C` | warehouse shutter |
| 15 min  | 900     | `03 84` | walk-in freezer   |
| 1 h     | 3600    | `0E 10` | plant-room door   |

**What arrives.** An FPort 10 frame whose **byte 9** has bit 0 set (`… 00 00 01`), with the usual state, battery, count and duration. The manual describes no separate "alarm cleared" message; treat the bit in the next frame as the current state.

**A server rule that behaves.** Notify on "byte 9 bit 0 = 1 and the door still open", not on every frame, or the daily keep-alive will re-notify while the alarm persists. And because a Class A downlink lands only after an uplink, a sensor configured with `DISALARM=1` hears the new timeout at its next scheduled transmission — set TTRIG over AT, or right after an event uplink.

**The conflict to remember.** §4.3.1 labels the alarm byte "Only used in LWL02 · Always:0x00" while §4.6 describes it working. §4.6 is specific ("the lowest bit of the 10th byte"), so implement that.

### Counters: clearing, presetting and the 0xAA / AT+SETCNT commands

Two counters live in the LDS02: total open events (bytes 3–5) and last-open duration (bytes 6–8). Both are cleared by `0xA6`; only the count can be preset.

**Clear both — `0xA6 01`.** "For the LDS02: Resets both the count number and time." One downlink, no parameters; the next FPort 10 frame reports `00 00 00` in both fields.

**Preset — `AT+SETCNT` (firmware v1.8.2+).** §4.8: `AT+SETCNT=100` "Initialize the count value to 100", reply `OK`.

**Preset — downlink `0xAA`.**

| Mode   | Frame                  | Example          | Effect                            |
| ------ | ---------------------- | ---------------- | --------------------------------- |
| Normal | `AA xx xx xx` (4 B)    | `AA 00 00 00`    | `AT+SETCNT=0` — open count to 0   |
| EDC    | `AA aa xx xx xx` (5 B) | `AA 01 00 00 0A` | `AT+SETCNT=10` — open count to 10 |
| EDC    | `AA aa xx xx xx` (5 B) | `AA 00 00 00 14` | close count to 20 (`0x14`)        |

In EDC mode the extra `aa` byte selects the counter: `0x01` = open, `0x00` = close. The manual's second example is captioned "Set the door close count to 10" but the payload ends `14` = 20 — read the bytes, not the caption.

**When you need these.**

* **Replacing a failed unit.** Read the last FPort 10 frame, then `AA 01 xx xx xx` with the same value on the replacement, so the maintenance interval keeps its baseline.
* **After commissioning tests.** Nineteen test opens will sit in the count for the life of the device; `A6 01` gives a clean sheet.
* **After a re-flash.** The manual does not say whether the counters survive; verify on a bench unit if the count is an audit figure.

**Wrap.** A 24-bit counter reaches 16,777,215 — at 50 opens a day, more than 900 years. An unexpected jump is a decoder reading the wrong bytes, not a rollover.

**Who has these.** Both `AT+EDC` and `AT+SETCNT` are marked "Since firmware v1.8.2" (§4.7–§4.8), the same version as the 1.8.2 decoder. A unit on v1.6 — the version the Device Repository profile shows — does not have them.

### The AT command console: wiring, baud rate and the first commands

§6 is the serial console. It needs the enclosure open and a USB-TTL adapter on the internal UART.

![Dragino LDS02 board connected to a USB-TTL adapter with GND TXD RXD labels](https://wiki.dragino.com/assets/images/image-20221226104705-1-d50f3b3f309328cd4e51e74e0b2d89f6.png)

_§6.1 the UART header: device GND → adapter GND, TXD → RXD, RXD → TXD, and a note that the UART hole is 2.0 mm pitch so a 2.54 mm pin-header or DuPont cable will do. The adapter in the photo is a CP2102/CH340 type set to 115200 baud._

**Serial settings.** "On the PC, the user needs to set the serial tool (such as PuTTY or SecureCRT) baud rate to 115200 to access the serial console of the LDS02." No parity or flow control is specified; 8-N-1 is the usual setting.

**The password.** "The AT command access password is 123456" — send it followed by Enter and the console answers `Correct Password`.

**Typing.** "Each AT command needs to have an ENTER key pressed at the end before sending."

**Leaving the node fit for a battery.** "When entering the first command, the RED LED will turn on, and the user can now input AT commands. After entering all the required AT commands, input AT+CLPM=1 to set the device to Low Power mode, and the RED LED will turn off." Closing the terminal without `AT+CLPM=1` leaves it in command mode, draining the cells.

**Commands the LDS02 page refers to.** It does not reprint the AT manual — "More details can be found in the AT Command Manual":

| Command                    | Purpose                                             | §          |
| -------------------------- | --------------------------------------------------- | ---------- |
| `AT+DISALARM=0` / `=1`     | uplink on every event (0, default) or TDC only (1)  | 4.3.1, 7.3 |
| `AT+TTRIG=1,30` / `0,0`    | timeout alarm (seconds) / disable                   | 4.6        |
| `AT+EDC=aa,bb` / `AT+EDC?` | EDC mode: open/close counting, threshold            | 4.7        |
| `AT+SETCNT=100`            | initialise the counter                              | 4.8        |
| `AT+CFREQBANDMASK=0006`    | sub-band channel mask (pre-v1.6 firmware)           | 7.4        |
| `AT+RPL=3`                 | retry/reply setting used against rejoin loops       | 7.7        |
| `AT+FDR`                   | restore factory data after a band-change flash      | 7.1        |
| `AT+CLPM=1`                | return to low-power mode                            | 6.1        |
| `AT+CADR` / `AT+CDATARATE` | ADR and data rate (named in the `0xA8` description) | 4.4        |

**A caution about the §7.4 log.** The example output printed on the page begins `[3369]DRAGINO LWL01 Device` and names a different product — a copy from the LWL01/LWL02 family. The commands are the same family commands, but do not read the banner as LDS02-specific.

### Sub-band, Helium AU915 and the rejoin loop

Three FAQ entries (§7.4, §7.5, §7.7) describe one class of problem — a sensor that never joins, or joins and keeps dropping — and all three are about regional data-rate and sub-band settings rather than hardware.

**Before firmware v1.6.** "LDS02 operates in Subband 2 by default in the AU915/US915 band. If the LoRaWAN server operates on another subband, LDS02 may have trouble joining the server." The fix: press reset, send password `123456`, send the mask command, reset again. The FAQ text says "use 0001 for Subband 1, 0002 for Subband 2, etc." and names `AT+CFREQBANDMASK=0006` in its then-reset example.

**Since firmware v1.6.** "LDS02 works with the channel mask 0x0000, which covers all subbands. Therefore, there is no need to use AT commands to change the subband, and it will work for every subband." On v1.6 and later, leave the mask alone.

**The Helium AU915 change.** §7.5: "This is a sub-band issue… Helium changed the sub-band for AU915 from subband 2 to subband 6, which caused the sensor to stop working." Remedy: the mask command on pre-v1.6 firmware, or update to v1.6+ where the all-subband mask is the default.

**The rejoin loop.** §7.7: "The device keeps rejoining the network and is not working properly." Cause: "the DR of: AU915, AS923, US915". Solution, in the manual's words: "Manually restart the device, then downlink 21 03 (only needs to be set once to be effective)"; or "set AT+RPL=3 (only needs to be set once to be effective)"; and "update the firmware to version v1.8 or above". The manual does not say what the RPL value means — it is presented as a one-time fix at those data rates.

![Dragino LDS02 sub-band change console output showing scan channel mask before and after](https://wiki.dragino.com/assets/images/image-20230103143821-1-ff76d87ec629da8a4caff907ef712909.png)

_§7.4 console capture: the banner shows "scan chn mask 0x0002 → use subband 2" before the `AT+CFREQBANDMASK` command and the mask after the reset. The device name in the banner is from a sibling product._

### Firmware upgrade with DAPLINK and PSoC Programmer, and changing band

The LDS02 has no over-the-air update. §1.2 lists "Firmware upgradable via program port"; §7.1 is the procedure — a DAPLINK probe on SWD and Cypress's PSoC Programmer on a PC. It is the one operation that needs the lid off.

**Step 1 — wire the programmer.**

```
3.3V <-----> VDD
CLK  <-----> CLK
DIO  <-----> DIO (SWD)
GND  <-----> GND
```

![Dragino LDS02 connected to a DAPLINK programmer for firmware upgrade](https://wiki.dragino.com/assets/images/image-20220527084230-4-fd9ad217fbd958a5d4c60ab9debd8e22.png)

_§7.1 the DAPLINK wiring on the LDS02 board: VDD, CLK, SWD/DIO, GND._

**Step 2 — install the right tool version.** "Install PSoC Programmer 3.27.1" — and later, "must use this version: PSoC Programmer 3.27.1".

**Step 3 — download the firmware.** §1.6: "LDS02 uses the same firmware as LDS01", pointing at the LDS02 image files in Dragino's Dropbox folder; §7.1 calls the same download "Downlink Firmware Location (same as LDS01)". Pick the file for your band.

**Step 4 — burn it.** Open PSoC Programmer with the default configuration, click the file icon to select the image, then the download icon. "When PASS appears, it indicates that the burning was successful."

**Step 5 — press RESET.** "It is very important to press the reset button after the upgrade. This sets the device to work in Low Power mode." A unit left un-reset after programming can stay in a high-current state and flatten its cells.

**Step 6 — after a band change, restore factory data.** "If you change to a different LoRa frequency band/region, you need to use the AT+FDR command to restore the factory data after the program is successfully applied." The device then has to join again on the new band.

**Band change is a re-flash.** §7.2: to go from US915 to AS923 "follow the same instructions… When downloading the image, select the required file." No `AT+…` command changes the band; the image is the band.

**When to upgrade.** The sub-band behaviour (v1.6+) and the rejoin fix (v1.8+) both depend on it; from v1.6 to v1.8.2 you also gain EDC mode, `AT+SETCNT` and the FPort 7 decoder.

### Battery, replacement and working temperature

**Battery type.** "The LDS02 is equipped with 2 x AAA LR03 batteries." Replacement guidance: "If the batteries are running low (showing 2.1V on the platform), the user can buy generic AAA batteries and replace them."

**Opening the case.** "The LDS02 doesn't have any screws; you can use a nail to open it from the middle. Make sure the direction is correct when installing the AAA batteries." And: "Ensure you use new AAA LR03 batteries, and that the battery surfaces are not damaged." Do not mix old and new cells.

![Dragino LDS02 AAA LR03 battery dimensions 44.5 mm by 10.4 mm](https://wiki.dragino.com/assets/images/1654675278044-307-3bfcb5fad1e05916e1af991e3aa9942c.png)

_§5.1 the cell the manual specifies: a standard AAA LR03, 44.5 mm long by 10.4 mm across._

**Battery life in packets, not years.** §1.1: "approximately 16,000 to 70,000 uplink packets". Next to the default 24-hour keep-alive the arithmetic is instructive: one frame a day is 365 a year, so 16,000 frames is 43 years and 70,000 nearly 190. The keep-alive alone will never exhaust the cells — the budget is really for **door events**. At 20 events a day (ten open/close pairs), 16,000 frames is about 2.2 years and 70,000 about 9.6 years.

**Where the number comes from.** §5.2 gives no current figures: "Dragino battery-powered products all run in Low Power mode. Users can refer to the guidelines from this link to estimate battery life" — the separate _Dragino Battery Life Guide_. No sleep, join or transmit current is printed on the page.

**Working temperature depends on the cell.** §1.3: "−10 \~ 50 °C or −40 \~ 60 °C (depends on the battery type, see FAQ)", spelled out in §7.6:

| Battery                         | Working range   |
| ------------------------------- | --------------- |
| Standard AAA                    | −10 °C to 50 °C |
| Special AAA, e.g. Energizer L92 | −40 °C to 60 °C |

A cold-store installation needs the L92-class cell (the manual links its data sheet), and the −40 °C figure belongs to that battery — not to the radio, the enclosure or the magnet.

**When the reading looks wrong.** Report volts after masking: `((bytes[0] << 8) | bytes[1]) & 0x3FFF / 1000`. Raw `0xD152` is 53,586 before the mask and 4434 mV after. About 2.1 V means "replace"; a jump from 3.0 V to 4.4 V means the decoder skipped the mask.

### Payload decoder, The Things Stack console and dashboards

**The official decoders.** Dragino publishes JavaScript decoders in the `dragino-end-node-decoder` GitHub repository under the **`LDS02`** folder: `LDS02_Decoder_1.8.2.txt` (current — adds FPort 7), `LDS02_TTN_v1.5.txt`, and the older shared `lds01_02_Decoder_ttn_*.txt` and `lds01_02_Decoder_chirpstack_*.txt` files. Install 1.8.2 if your units run v1.8.2 firmware — it is the only one that understands the EDC frame.

**Installing it in The Things Stack.** Applications → your application → **Payload formatters** → **Uplink** → Formatter type **JavaScript** → paste `LDS02_Decoder_1.8.2.txt` → Save. The next uplink shows the decoded fields in Live data.

![Decoded LDS02 uplink in The Things Stack Live data with battery door state and counters expanded](https://wiki.dragino.com/assets/images/image-20250211113735-1-af88c724a504ad7cdd9971b558375acd.png)

_§4.3.1 the manual's example: a received FPort 10 frame with the official decoder applied, the decoded fields listed on the right._

**ThingsEye (§4.5.1)** is an MQTT integration:

1. The Things Stack → application → **Integrations → MQTT**. Note the auto-generated username, **Generate new API key** and copy it — "the API key works as the password".
2. ThingsEye.io → **Integrations center → Integrations → Add integration**. "ThingsEye.io IoT platform is not open for self-registration at the moment" — ask admin@thingseye.io for an account.
3. Type **The Things Stack Community**; turn on **Enable integration**, **Debug mode** and **Allow creating devices or assets**.
4. **Uplink data converter**: Create new → JavaScript → paste ThingsEye's uplink converter. **Downlink data converter** is optional.
5. **Connection**: the **Region**, the cluster of your stack, the username and the API key.
6. **Events** tab → Event type _Debug_ → time window → the three-dot menu shows the JSON payload; a ThingsEye dashboard can chart the same fields.

**Datacake (§4.5.2)** is a webhook:

1. Datacake → **Account Settings → API Token → Copy**.
2. The Things Stack → **Integrations → Webhooks → Add webhook → Datacake** template: Webhook ID, paste the token, **Create Datacake webhook**.
3. Datacake → **Devices → Add Device → LoRaWAN → New product from template → search `lds02` → "Dragino LDS02 Door Sensor"**.
4. Network server **The Things Stack V3**; **Manual** tab: DevEUI and a name; **Free** device plan; **Add 1 Device**.
5. Open the device — the template dashboard shows battery, door state and the counters.

**Which to choose.** ThingsEye is the route Dragino documents with its own converters and dashboard; Datacake is one webhook plus a template, with a free plan in the walkthrough.

### Commissioning checklist and acceptance testing

A field-ready LDS02 is ten minutes' work if the network side is prepared first. The sequence below is ours, derived from the manual's steps.

**Before you leave the desk.**

1. Record DevEUI, AppEUI, AppKey and the serial number from the sticker in the asset register.
2. Register the device on the server (Device Repository or manual) — §4.1 says do this **before** powering the sensor.
3. Confirm the frequency plan matches the `LDS02-XXX` order code.
4. Install the decoder (1.8.2 for v1.8.2 firmware) in the payload formatter.
5. Decide the policy: keep-alive interval (`0x01`), per-event uplinks on or off (`AT+DISALARM`), EDC or not.

**At the door.**

6. Mount the two bottom lids with the arrows opposite each other, door closed, gap ≤ \~10 mm.
7. Snap the bodies on; confirm the click.
8. Insert two new AAA LR03 cells.
9. Watch the LED: green 1 s → red 1 s → blue 1 s → **green for 5 s** (joined).
10. Open the door: one green blink and an FPort 10 frame with bit 15 set.
11. Close the door: one green blink and a frame with bit 15 clear.

**Acceptance table.**

| Test                    | How                                               | Pass criterion                                  |
| ----------------------- | ------------------------------------------------- | ----------------------------------------------- |
| Join                    | Live data after power-on                          | Join-request/Join-accept visible; LED green 5 s |
| Open report             | Open the door once                                | One FPort 10 frame, 10 bytes, bit 15 = 1        |
| Close report            | Close the door once                               | One FPort 10 frame, bit 15 = 0, count +1        |
| Count integrity         | Five open/close cycles                            | Count advances by 5, no duplicates or misses    |
| Duration                | Leave open 3 minutes, close                       | `open_duration` = 3 (whole minutes)             |
| Battery                 | Decode bytes 0–1 with `& 0x3FFF`                  | A sensible mV value (≈2.8–3.2 V on fresh AAA)   |
| Timeout alarm (if used) | `A9 01 00 1E`, leave open > 30 s                  | Extra FPort 10 frame with byte 9 = 0x01         |
| Downlink (if used)      | Send `01 00 00 3C`, trigger an uplink             | Command accepted; next TDC is 60 s              |
| EDC (if enabled)        | `02 01 00 00 0A` with `DISALARM=1`; open 10 times | One FPort 7 frame, `times` = 10                 |

**Two checks that catch most mistakes.** If the count is wrong but the door state is right, the decoder is reading the wrong bytes (3–5, not 2–4). If the door state never changes, measure the gap at the arrows: the threshold is "\~ 10 mm".

### Troubleshooting

| Symptom                                 | Likely cause                                            | Fix                                                                                 |
| --------------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Never joins; no 5 s green               | Wrong band or plan; wrong sub-band on pre-v1.6 firmware | Check the `LDS02-XXX` suffix and the plan; set the sub-band mask or update to v1.6+ |
| Joins, then keeps rejoining             | The DR problem of §7.7 (AU915, AS923, US915)            | Restart, then downlink `21 03` or `AT+RPL=3` once; firmware v1.8+                   |
| Worked on Helium AU915, stopped         | Helium moved sub-band 2 → 6                             | Mask command (pre-v1.6) or firmware v1.6+ (§7.5)                                    |
| No frame when the door opens            | `AT+DISALARM=1`, or EDC mode active                     | `A7 00` to re-enable event uplinks; or read FPort 7 / the keep-alive                |
| Door state stuck closed                 | Gap above \~10 mm; arrows not aligned; magnet missing   | Re-seat the magnet; check the gap; replacement magnet sold separately               |
| Count looks like the battery value      | Decoder reading bytes 0–1 as a count                    | Count is bytes 3–5; battery is bytes 0–1 masked `0x3FFF`                            |
| Battery reads 53.5 V                    | The `0x3FFF` mask was not applied                       | \`((bytes\[0]<<8)                                                                   |
| Alarm bit never set                     | `TTRIG` not configured, or timeout not elapsed          | `A9 01 BB CC` or `AT+TTRIG=1,<s>`; door must stay open past the timeout             |
| Downlink sent, nothing changed          | Class A: no uplink yet                                  | Trigger an uplink (open the door) or wait for the keep-alive                        |
| EDC commands rejected                   | Firmware older than v1.8.2                              | Flash v1.8.2+ over SWD                                                              |
| Battery drains in a week                | Sensor still in AT command mode                         | Send `AT+CLPM=1` (red LED off)                                                      |
| Battery flat after a flash              | RESET not pressed after programming                     | Press RESET — "sets the device to work in Low Power mode"                           |
| No prompt on the serial console         | Wrong baud, TX/RX not crossed, password not sent        | 115200 8-N-1; swap TX/RX; send `123456` + Enter                                     |
| Nothing works after a band-change flash | Factory data not restored                               | `AT+FDR`, reset, join again                                                         |
| Unit stops below −10 °C                 | Standard AAA cells                                      | Use the special cell (Energizer L92) for −40…60 °C                                  |

### Frequently asked questions

**LDS02 or LDS01?** The LDS02 "uses the same firmware as LDS01" (§1.6) and the same decoder family; the LDS02 is the door sensor described on this page. The manual prints no comparison table — see the LDS01 page for its own enclosure and battery.

**Does it detect water leaks?** No. The `water_leak_status` bit and the alarm byte come from the **LWL02** leak sensor, which shares the layout; §4.3.1 says the alarm field is "only used in LWL02".

**Why does the alarm byte say "always 0x00" when there is a timeout alarm?** That row is inherited from the LWL02; §4.6 describes the LDS02 setting the lowest bit of the tenth byte when the door stays open past the timeout.

**How often does it transmit?** Every 24 hours by default (TDC), plus one frame per open and per close while `AT+DISALARM=0`. Change the interval with the `0x01` downlink: `01 00 00 3C` = 60 s.

**Can it transmit only occasionally?** Yes — `AT+DISALARM=1` (or `A7 01`) stops per-event frames, and EDC mode (`AT+EDC=1,10`) sends a frame every N events instead.

**How many events can it report?** The counter is 24 bits (16,777,215). The practical limit is the battery: "approximately 16,000 to 70,000 uplink packets".

**How do I clear the count?** Downlink `A6 01` resets "both the count number and time". `AT+SETCNT=100` (or `AA 01 …` in EDC mode) presets it.

**Does it need a gateway or a dashboard?** A LoRaWAN gateway and a network server (The Things Stack, ChirpStack…) are enough; ThingsEye and Datacake are optional dashboards.

**Can I update it over the air?** No. Firmware is flashed over SWD with a DAPLINK and PSoC Programmer 3.27.1.

**Which battery for a freezer?** A special AAA such as the Energizer L92, for −40…60 °C; a standard AAA is rated −10…50 °C.

### Downloads and technical documents

| Resource                                        | Link                                                                                                                                          | Purpose                                                              |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Dragino LDS02 documentation page                | https://wiki.dragino.com/docs/LoRaWAN-End-Node/door-water-leak-contact-sensors/lds02/                                                         | the source for this guide: §1–§10                                    |
| LDS02 AT Command Manual (LDS01 download folder) | http://www.dragino.com/downloads/index.php?dir=LoRa\_End\_Node/LDS01/                                                                         | the AT reference §6.1 links to                                       |
| LDS02 firmware images (Dropbox, §1.6)           | https://www.dropbox.com/sh/9j35mnsxnz0y3ye/AACj5gHGOURGEHCpj-E861Mua?dl=0                                                                     | the "LDS02 Image files" folder — same firmware as the LDS01          |
| Dragino end-node decoder repository             | https://github.com/dragino/dragino-end-node-decoder/tree/main/LDS02                                                                           | `LDS02_Decoder_1.8.2.txt`, `LDS02_TTN_v1.5.txt`, ChirpStack variants |
| Dragino Battery Life Guide                      | https://www.dragino.com/downloads/downloads/LoRa\_End\_Node/Battery\_Analyze/DRAGINO\_Battery\_Life\_Guide.pdf                                | the §5.2 reference for estimating life                               |
| Energizer L92 data sheet                        | https://data.energizer.com/pdfs/l92.pdf                                                                                                       | the −40…60 °C AAA cell named in §7.6                                 |
| PSoC Programmer 3.27.1                          | https://www.dragino.com/downloads/index.php?dir=tools/                                                                                        | the programmer version §7.1 requires                                 |
| ThingsEye uplink converter (JS)                 | https://raw.githubusercontent.com/ThingsEye-io/te-platform/refs/heads/main/Data%20Converters/The\_Things\_Network\_MQTT\_Uplink\_Converter.js | the JavaScript §4.5.1.2 asks you to paste                            |
| ThingsEye documentation                         | https://docs.thingseye.io/                                                                                                                    | the §4.5.1.3 reference                                               |
| PuTTY serial client                             | https://www.chiark.greenend.org.uk/\~sgtatham/putty/latest.html                                                                               | the terminal §6.1 names for the AT console                           |

**Not on the page.** No PDF datasheet, no drawing beyond the footprint numbers, no weight, no IP rating, no current-consumption table, no firmware changelog text, no schematic. "Download PDF" is the wiki's own page export.

### References and validation

**Sources read on 26 December 2026:** the Dragino documentation page `https://wiki.dragino.com/docs/LoRaWAN-End-Node/door-water-leak-contact-sensors/lds02/` (all sections) and the official decoders in `github.com/dragino/dragino-end-node-decoder/tree/main/LDS02`. Retail prices: the OpenELAB retailer comparison workbook, rows 121 and 251, as of 18 December 2026.

**What was checked:** every hex string was re-read against §4.3–§4.4 and §4.7–§4.9; the bit arithmetic for battery (`& 0x3FFF`) and door bit (`& 0x80`) was recomputed on the manual's own examples; the EDC frames were checked against `LDS02_Decoder_1.8.2.txt`; the timeout values were converted from seconds to hex.

**Conflicts and gaps in the official manual, flagged for the reader:**

1. **The alarm byte is described two ways** — §4.3.1 "Only used in LWL02 · Always:0x00" versus §4.6 setting "the lowest bit of the 10th byte".
2. **`water_leak_status` is an LWL02 field** that appears in the frame table and the decoder source.
3. **Bands are listed twice, differently** — §1.2 names eight, §8 lists nine (CN779 only in §8).
4. **The §7.4 console capture is from another product** (it begins `[3369]DRAGINO LWL01 Device`) and its mask arithmetic (`0020` command → `scan chn mask 0x0001`) contradicts the text's "0001 for Subband 1, 0002 for Subband 2".
5. **EDC table header** reads "byte 2 | 3" although the fields are 2 bytes and 3 bytes.
6. **§4.8 example 2 caption** says "Set the door close count to 10" against payload `… 00 00 14` (= 20).
7. **Firmware versions disagree across sections** — the Device Repository screenshot shows 1.6; §4.7/§4.8 need v1.8.2; §7.7 asks for v1.8+; §1.6's change log is an empty heading with a link.
8. **"Package Includes: LDS02 x 1"** does not itemise the magnet, though §3 describes a two-part sensor and the magnet is sold separately.
9. **Weight is blank** in §9 ("Weight: g"), and no IP rating is printed anywhere.
10. **The install section says "LDS01"** in the adhesive-pad sentence — a copy from the sibling page.

**Disclaimer.** No hardware testing was performed; values were transcribed from the official documentation and should be confirmed against the current Dragino manual before procurement or deployment.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino LDS01/LDS02 door sensor guide](dragino-lds12-lds25-lds40-lidar-distance-sensor.md) · [Dragino LWL02 water leak sensor](dragino-lwl02-water-leak-sensor.md) · [Dragino WL03A-LB water leak sensor](dragino-wl03a-lb-ls-rope-water-leak-controller.md) · [Dragino MDS magnetic door sensor](dragino-mds120-mds200-mr-microwave-radar-distance-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md) · [OpenELAB Wiki home](../../)
