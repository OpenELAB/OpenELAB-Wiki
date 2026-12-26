---
description: >-
  Dragino BH01-LB/LS BLE to LoRaWAN hub guide: BLE 5.1 tag scanning, DR-TAH02
  and DR-ES01 tags, AT+MODEL scan filter parameters a-h, iBeacon capture, FPort
  2 record decoding and FPort 5 device status, A
keywords:
  - Dragino BH01-LB
  - Dragino BH01-LS
  - BH01 BLE to LoRaWAN
  - BLE to LoRaWAN hub
  - BH01 AT+MODEL
  - BH01 payload decoder
  - BH01 FPort 2
  - BH01 FPort 5
  - DR-TAH02 temperature tag
  - DR-ES01 temperature humidity tag
  - BH01 iBeacon scan
  - BH01 downlink commands
  - BH01 battery life
  - BH01 troubleshooting
  - Dragino BLE gateway node
  - BH01 order code
---

# Dragino BH01-LB/LS BLE to LoRaWAN Hub: BLE Tag Scanning, AT+MODEL Filters and FPort 2 Decode

{% hint style="info" %}
**A Class A LoRaWAN node that scans Bluetooth LE tags and forwards their advertising bytes over LoRaWAN.** The BH01-LB runs on an 8500 mAh Li-SOCl₂ pack, the BH01-LS on a solar panel plus a 3000 mAh Li-ion cell. Neither variant ships with Bluetooth tags — order DR-TAH02, DR-ES01 or use an iBeacon — and **the hub only reads advertising packets, so the scan filters must be configured with `AT+MODEL` before any data appears on FPort 2.**
{% endhint %}

### What the Dragino BH01-LB/LS is — and what it is not

The **Dragino BH01-LB/LS** is a battery-powered edge node that reads Bluetooth Low Energy advertising packets from nearby tags and forwards the selected bytes over LoRaWAN. Dragino calls it a **BLE to LoRaWAN Hub**: the BLE side is a scanner, the LoRaWAN side is a LoRaWAN 1.0.3 Class A end node that joins with OTAA and uplinks on a schedule (20 minutes by default). It exists because Bluetooth tags are cheap and small but have a room-sized range and no IP path to the cloud; a BH01 within BLE range turns them into long-range LoRaWAN data points without changing the tag form factor.

Functionally it is a small radio bridge with a filter. It listens on the three advertising channels for `AT+BLESCANTIME` seconds (7 s by default), matches each packet against the byte-offset filter configured with `AT+MODEL`, extracts the payload bytes that follow, and queues a record of `MAC + sensor type + data length + data + battery + RSSI`. Records leave the node on **FPort 2**. **FPort 5** carries device status (model, firmware, band, sub-band, battery voltage) and is sent on demand with the downlink `0x26 01`.

Two power variants share one manual and one firmware image per band. The **BH01-LB** is the lithium-thionyl-chloride model: an 8500 mAh Li-SOCl₂ pack (the battery section calls it an ER26500 + SPC1520 pack) for multi-year sites with no sun. The **BH01-LS** is the solar model: a 3000 mAh rechargeable Li-ion cell under a solar panel. The LS enclosure shows the solar panel on its front face; the LB front carries the label.

**What it is not.** It is not a LoRaWAN gateway: no IP backhaul, no concentrator, no network-server connection — it is an end device that still needs a gateway (the manual's example is an LPS8v2). It is not a BLE-to-Wi-Fi bridge and it does not open GATT connections: it reads _advertising_ and _scan-response_ packets only, which is why a third-party sensor can be captured only if its reading is visible in the advertising payload as raw bytes. It is not a data logger: §6.7 states that BLE scan records are **not stored in Flash** and retention equals one cycle. It does not ship with tags (§8: tags are purchased separately), and it contains no temperature or humidity sensor of its own even though the §4.2 dashboard bullet says "the BH01 devices are equipped with advanced temperature and humidity sensors" — those readings come from the tags. Finally it is not a BLE range extender or a mesh node: coverage is simply "at least one BH01 hears the tag in a cycle", and a tag heard by two hubs is reported by both.

### Variant and order-code matrix

The order code is **`BH01-LB-XX`** or **`BH01-LS-XX`**, where the middle token is the power configuration and `XX` the factory LoRaWAN band. Dragino sells eight suffixes (§8):

| Order code pattern | Power configuration                        | Band suffix `XX`                                                       | Notes                                                                                                              |
| ------------------ | ------------------------------------------ | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `BH01-LB-XX`       | 8500 mAh Li-SOCl₂ (ER26500 + SPC1520 pack) | `AS923`, `AU915`, `EU433`, `EU868`, `KR920`, `US915`, `IN865`, `CN470` | Non-rechargeable; pick when there is no sun and multi-year life is the goal                                        |
| `BH01-LS-XX`       | Solar panel + 3000 mAh Li-ion              | same eight suffixes                                                    | Rechargeable; a deeply discharged cell enters protection mode and the LEDs stay dark until the panel sees sunlight |

Three rules follow. **The band is firmware, not a switch**: §2.5 says each band uses different firmware and the user must update the firmware to the band used in their country — changing region is an OTA firmware change, not an AT command. **Tags are not in the box**: §8 lists DR-TAH02 and DR-ES01 as separately purchased options, so a hub-only quote delivers something that will scan nothing. **FPort 5 knows more bands than §8 sells**: the status payload documents 14 band codes including KZ865, RU864, AS923-1/2/3 and MA869, which are firmware build identifiers rather than orderable suffixes.

**LB or LS?** Three questions decide it: is there reliable light at the mounting point (the manual's fix for a dead LS is literally "expose the solar panel to direct sunlight"); what temperature does the site see (the common specification quotes −40…85 °C); and how often must the node uplink? The LB pack's self-discharge of below 1 % per year at 25 °C is the number that makes multi-year storage and deployment realistic; the LS trades that for indefinite runtime while the panel is lit.

### Official specifications

The table is what the BH01-LB/LS documentation page states (§1.2, §1.4, §1.6, §2.1, §3.3, §6.4–§6.7, §8). Figures the article does not give are listed separately rather than filled in from another product.

| Item                      | Specification                                                                                                          | Source           |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------- |
| LoRaWAN                   | 1.0.3, Class A, OTAA by default                                                                                        | §1.2, §2.1       |
| Bluetooth                 | v5.1, BLE scan of advertising and scan-response packets                                                                | §1.2, §2.3.2.1.3 |
| Frequency bands           | CN470, EU433, KR920, US915, EU868, AS923, AU915, IN865 — one firmware per band                                         | §1.2, §2.5, §8   |
| RF range / output         | 862–1020 MHz; max +22 dBm; RX sensitivity down to −139 dBm                                                             | §1.4             |
| Supply / temperature      | Built-in battery 2.5–3.6 V; operating −40…85 °C                                                                        | §1.4             |
| Battery, BH01-LB          | 8500 mAh Li-SOCl₂ (non-rechargeable); self-discharge < 1 %/year at 25 °C; max continuous 130 mA; max boost 2 A for 1 s | §1.4, §5         |
| Battery, BH01-LS          | 3000 mAh rechargeable Li-ion with solar panel                                                                          | §1.2, §5         |
| Sleep current             | 5 µA at 3.3 V                                                                                                          | §1.4             |
| Transmit current          | 125 mA at 20 dBm; 82 mA at 14 dBm                                                                                      | §1.4             |
| Default uplink interval   | 20 minutes (1 200 000 ms); minimum settable 2 minutes                                                                  | §2.1, §3.3.1     |
| BLE scan window           | `AT+BLESCANTIME`, default 7 s                                                                                          | §3.3.2           |
| BLE configuration timeout | BLE switches off 60 s after the last activity                                                                          | §1.7             |
| BLE sensors per cycle     | 40 — data beyond 40 sensors is not scanned in that cycle                                                               | §6.4             |
| Record buffering          | Automatic application-layer fragmentation; no record is split; retention = one cycle, not in Flash                     | §6.6, §6.7       |
| Configuration             | AT commands over BLE (recommended), AT over UART, LoRaWAN downlinks                                                    | §3.1             |
| Uplink ports              | FPort 2 — tag records; FPort 5 — device status                                                                         | §2.3.1, §2.3.2   |
| Firmware update           | Wireless OTA (private LoRa protocol) or UART TTL                                                                       | §1.1, §7         |
| Status model code         | `0x44`                                                                                                                 | §2.3.1           |

#### Specifications the manual does not publish

* **No IP rating.** The §1.9 housing has a pressure-balance valve, which is typical of an outdoor enclosure, but the text never states an ingress-protection grade.
* **No weight, and no dimensions in the text.** §9's "Dimension and weight" block is printed with units but no numbers. The drawings carry them: the LB body is 117.50 × 55.60 × 47 mm with a 74 mm hole pitch and 127.80 mm overall over the lugs; the LS solar enclosure is roughly 168 × 108 × 40 mm. Treat these as drawing dimensions.
* **No battery-life estimate for the hub.** Unlike the CO2-LE or LHT65N the BH01 page quotes no years-of-life figure; it links to Dragino's battery-life calculator. BLE scan current is not published either.
* **No BLE sensitivity or range figure for the hub.** The 100 m in §1.3 belongs to the DR-TAH02 and DR-ES01 tags.
* **No current figure at +22 dBm.** §1.4 gives 125 mA at 20 dBm and caps the LB battery at 130 mA continuous; the current at the maximum +22 dBm setting is not printed.

### Retailer claims versus the official manual

The 18 December 2026 workbook has one BH01 row (row 76, "Dragino BH01 BLE to LoRaWAN Converter"): a single IoT-Shop listing at **€54.62 incl. VAT**, no SKU recorded, match basis "single listing / match not confirmed; IoT-Shop SKU unavailable". Three workbook annotations need correcting now that the manual has been read:

* **"Manufacturer catalog only – exact product page not located"** is still true for Dragino's storefront, but the documentation is not missing. The manual is live at `wiki.dragino.com/docs/LoRaWAN-End-Node/smart-home-controls/bh01-lb/`, which is the page used for this guide.
* **"Documentation center only – exact manual not located"** is stale. The document covers both variants, the payload formats, the downlink codes and the tag configuration appendices.
* **The listing name does not say which variant is sold.** "BH01 BLE to LoRaWAN Converter" covers both the 8500 mAh Li-SOCl₂ LB and the solar LS. At €54.62 incl. VAT the listing is most plausibly a plain LB unit without a tag, but the workbook has no SKU, so confirm before ordering: variant (LB or LS), band suffix (EU868 for the EU market), and whether a DR-TAH02 or DR-ES01 tag is inside the box. The manual states plainly that no tag is included.

The workbook also has no row for the DR-TAH02 temperature tag or the DR-ES01 temperature/humidity tag. Those are the only two tags the BH01 manual documents by name (plus iBeacon and a generic byte-filter mode). Budget them as separate items: a BH01 deployment is "hub + N tags", and the price of the hub alone is not the price of a working sensor.

### The official illustrations: what each figure shows

The article is picture-heavy; these are the figures that carry information during commissioning.

![Dragino BH01-LB BLE to LoRaWAN hub: front view with label, antenna and mounting lugs, rear view with cable gland](https://wiki.dragino.com/assets/images/image-20250409163937-1-8575e1b51155c41040d2dfa84c66f24b.png)

_§1 product photograph: the BH01-LB in its grey enclosure with two mounting lugs, the ACT button and LED window on the label, the QR code and printed IMEI/SN block, the SMA antenna on top and the cable gland with pressure-balance valve at the bottom right._

![BH01-LB and BH01-LS enclosure drawings: ACT button, LED, antenna, solar panel and pressure balance valve](https://wiki.dragino.com/assets/images/image-20250408160317-3-b3c9824e8356512944b9f193085713f1.jpeg)

_§1.6 button and LED location drawing. Left: the LB (push button, LED indicator, attachable antenna, pressure balance valve). Right: the LS — same items plus the solar panel covering the front face. The only drawing that says which LED is which before power-up._

![BH01 printed circuit board top view with terminal block pin labels, UART header, RUN switch, ISP header and the LA66 LoRaWAN module](https://wiki.dragino.com/assets/images/image-20250408165256-4-1f909571a44503c1d103839311a71891.jpeg)

_§1.8 pin definitions: the 11-way screw terminal on JP3 (VDD, +5V, PA4, SCL, SDA, PC13, PB9, PB8, PA8, PB15, GND), the UART header (GND, TXD, RXD), the ISP and RUN jumpers and the LA66 LoRaWAN module that carries the radio._

![BH01-LB mechanical drawing: 117.50 mm by 55.60 mm by 47 mm body, 74 mm hole pitch, 127.80 mm overall](https://wiki.dragino.com/assets/images/image-20250408165358-5-885784dc2902b3f6f6aae3e4e72ed5e6.jpeg)

_§1.9.1 dimensions for the LB: 117.50 mm body length (127.80 mm over the lugs), 55.60 mm width, 47 mm depth, 74 mm between the horizontal mounting holes. §9 leaves the weight blank._

![BH01-LS mechanical drawing: solar-panel enclosure, 168 mm by 108 mm, 40 mm deep, with antenna, gland and button](https://wiki.dragino.com/assets/images/image-20250408165429-6-4ab9c495288c0bf5d4d35d7a71578948.jpeg)

_§1.9.2 dimensions for the LS solar variant: 108 mm wide solar front, 168 mm long, 40 mm deep, antenna along the top edge, cable gland and button on the right. The LS footprint is wider than the LB, so plan mounts separately._

![BH01 network structure: BLE tags to BH01 hub, LoRaWAN gateway LPS8v2, network server TTN v3 and dashboard](https://wiki.dragino.com/assets/images/image-20250408174236-10-604fe1648cb3b4f02bc8468166bff0f9.png)

_§2.2 network structure: BLE tags → BH01 hub(s) → LoRaWAN radio → LPS8v2 gateway → TTN v3. Any LoRaWAN 1.0.3-compliant gateway and server is equivalent; nothing in the BH01 is gateway-specific._

![BH01 device label sticker showing DevEUI, AppEUI and AppKey for OTAA registration](https://wiki.dragino.com/assets/images/image-20250220090645-2-e1c90ed6a79b2f8790e973d9af069b21.jpeg)

_§2.2 step 1: the OTAA sticker shipped on every BH01 — DevEUI (printed as an IMEI-like number) plus AppEUI and AppKey. One wrong hex digit shows up as a join that never completes._

![BLE advertising data structure: 31 octets split into AD structures of length, AD type and AD data](https://wiki.dragino.com/assets/images/image-20250314140143-1-556af846b91373690bfabd44b488b2b3.png)

_§2.3.2.1.3: a BLE advertising or scan-response packet is 31 octets of AD structures, each `length + AD type + AD data`. Parameters `c` and `f` select the packet, `d` and `g` the offset inside it._

![BH01 web dashboard: office floor plan with a BH01 hub marker and a table of BLE tags with MAC, model, type, RSSI, hub, update time](https://wiki.dragino.com/assets/images/image-20250419142007-1-26408a8be4ee999f3977717d7b98afd3.png)

_§4.1 dashboard example. Left: a floor plan with the hub plotted and a popup showing its device name (`deui-716f`), X/Y position and temperature field. Right: every tag record seen — BLE MAC, model, type, RSSI, hub name, update time, create time._

![BH01 dashboard: hovering over a row in the tag list highlights the nearest BH01 in green on the floor plan](https://wiki.dragino.com/assets/images/image-20250419142122-2-533e2f2a382656409fba43355c760afd.png)

_§4.2 "real-time location tracking": hovering a tag row highlights the BH01 that heard it in green — the dashboard doing nearest-hub selection from RSSI and a configured map, not intrinsic direction finding._

![BH01 dashboard temperature and humidity panel showing current temperature and humidity values from the scanned tags](https://wiki.dragino.com/assets/images/image-20250419142122-4-c5d78694aabf479d0f46af159666f705.png)

_§4.2 "temperature and humidity monitoring": the readings come from the BLE tags. The BH01 measures no temperature itself; do not let the wording of §4.2 mislead a tender document._

### Commissioning: from power-on to first uplink

The BH01 ships in deep sleep with no LoRaWAN activation (§1.5). Follow §2.2 (TTN v3 example) plus the scan-filter step the manual puts in §2.3.2 — a joined hub with no scan mode configured uplinks status frames and little else.

#### Step 1 — Record the OTAA identity

Copy DevEUI, AppEUI and AppKey from the sticker (§2.2 step 1); the DevEUI is also printed inside the enclosure next to the LA66 module. Keep the sticker with the asset register — the AppKey cannot be read back over the air.

#### Step 2 — Create the application and the device on the network server

TTN v3: create an application → Add device → "Enter end device specifics manually". Set LoRaWAN version **1.0.3**, the frequency plan matching your band suffix, and paste the three keys (the three screens in §2.2). ChirpStack, ThingsBoard or Loriot are equivalent — there is no vendor lock-in.

#### Step 3 — Attach the payload decoder

§2.3.3 and §2.4 point at Dragino's end-node decoder repository, folder `BH01-LB`. In TTN v3: Applications → Payload formatters → Custom. Without it you still see raw hex on FPort 2 and FPort 5.

#### Step 4 — Configure the scan mode with `AT+MODEL`

Over BLE (press ACT 1–3 s to uplink and wake the BLE radio for 60 s) issue the mode for your tag: `AT+MODEL=0104` (DR-TAH02), `AT+MODEL=0205` (DR-ES01), `AT+MODEL=030500190b0004ff4c000215011223344556` (iBeacon). Several modes can run at once; send them one after another and read back with `AT+MODEL=?`.

#### Step 5 — Activate the node

Press ACT **longer than 3 s** (§1.6): green LED fast-blinks five times, the device enters OTA mode for 3 s, then joins; the green LED is solid for 5 s once joined. §2.2's prose says "press the button for 5 seconds" for the same action. BLE stays available for 60 s regardless of whether the join succeeds (§1.7).

#### Step 6 — Confirm both uplink ports

FPort 2 should show records for each matched tag. Send downlink `0x26 01` (Class A — delivered after the next uplink) to get the seven-byte FPort 5 status. If FPort 5 works and FPort 2 is silent, the radio is fine and the fault is in the scan filter.

#### Step 7 — Set the interval and scan window

`AT+TDC=600000` sets a 10-minute interval (minimum 2 minutes, default 20). `AT+BLESCANTIME=10` extends the 7 s scan window, which §6.5 recommends for dense sites or slow tag broadcast intervals. Both have downlinks (`0x01`, `0x06`).

#### Step 8 — Optional: clock alignment, band firmware

`AT+TIMEDSEND=1,10,60` scans at 10 s past every hour and uplinks every 60 minutes (§3.3.3). If the node was ordered for another band, update the firmware (§7) first — OTA over the air, with UART TTL as the fallback.

### Uplink payload decoding: FPort 5 status and FPort 2 tag records

FPort 5 is a fixed seven-byte status frame. FPort 2 is a concatenation of records, one per tag heard in the scan window; the layout depends on which `AT+MODEL` mode captured them.

#### FPort 5 — device status (7 bytes)

Sent on request with downlink `0x26 01` (§3.3.4), layout from §2.3.1:

| Offset | Size | Field            | Notes                                                         |
| ------ | ---- | ---------------- | ------------------------------------------------------------- |
| 0      | 1    | Sensor model     | `0x44` for BH01-LB/LS                                         |
| 1      | 2    | Firmware version | `0x0100` = v1.0.0                                             |
| 3      | 1    | Frequency band   | table below                                                   |
| 4      | 1    | Sub-band         | AU915/US915 `0x00`–`0x08`; CN470 `0x0B`–`0x0C`; others `0x00` |
| 5      | 2    | Battery          | millivolts; `0x0B45` = 2885 mV, `0x0B49` = 2889 mV            |

| Code   | Band  | Code   | Band    | Code   | Band  |
| ------ | ----- | ------ | ------- | ------ | ----- |
| `0x01` | EU868 | `0x06` | RU864   | `0x0B` | CN470 |
| `0x02` | US915 | `0x07` | AS923   | `0x0C` | EU433 |
| `0x03` | IN865 | `0x08` | AS923-1 | `0x0D` | KR920 |
| `0x04` | AU915 | `0x09` | AS923-2 | `0x0E` | MA869 |
| `0x05` | KZ865 | `0x0A` | AS923-3 |        |       |

Decoded example: `44 01 00 01 00 0B 45` → BH01, firmware v1.0.0, EU868, sub-band 0, battery 2885 mV.

#### FPort 2 — record layout (all modes)

Every record starts with a six-byte MAC address, a one-byte sensor type, a one-byte data length, the data, a one-byte battery field and a one-byte RSSI (§2.3.2.1.1):

| Field              | Size | Encoding                                                              |
| ------------------ | ---- | --------------------------------------------------------------------- |
| MAC address        | 6    | advertiser's BLE address, as printed `0xEE 3B 14 28 32 D1`            |
| Sensor type        | 1    | `0x01` TAH02, `0x02` ES01, `0x03` iBeacon, `0x04`–`0x16` user-defined |
| Sensor data length | 1    | 4 for TAH02, 5 for ES01, 6 for iBeacon                                |
| Sensor data        | n    | mode-specific, below                                                  |
| Battery            | 1    | percent; `0x64` = 100 %                                               |
| RSSI               | 1    | signed 8-bit; `0xC3` = −61 dBm                                        |

**Mode 1 (`a=0x01`) — DR-TAH02.** Data = 2-byte temperature, little-endian, ×0.1 °C. The manual's row `27 01` → `0x0127` = 295 → 29.5 °C. Complete record `EE 3B 14 28 32 D1 | 01 | 04 | 27 01 | 64 | C3`: MAC EE:3B:14:28:32:D1, TAH02, 4 bytes, 29.5 °C, battery 100 %, −61 dBm.

**Mode 2 (`a=0x02`) — DR-ES01.** Data = 1-byte humidity (%) then 2-byte little-endian temperature (×0.1 °C). Manual row `4C | 27 01` → 76 % RH, 29.5 °C, then battery `64` and RSSI `C3`.

**Mode 3 (`a=0x03`) — iBeacon.** Data = 2-byte Major, 2-byte Minor, 1-byte Measured Power, then battery and RSSI. Manual row: Major `0x1122`, Minor `0x004C`, measured power `0x64`, RSSI `0xC3` (−61 dB at 1 m).

**Modes 4–16 (user-defined).** The data field is whatever byte slice the filter extracted; the sensor-type byte tells the decoder how to read it.

#### Decoder behaviour worth reproducing

The official decoder walks FPort 2 record by record: 6 bytes MAC, 1 type, 1 length, `length` bytes of data, battery, RSSI, repeat while bytes remain. Two details are easy to get wrong: RSSI is a **signed** byte (`0xC3` = −61, not 195), and temperature is **little-endian** (`27 01` = 0x0127, not 0x2701). Dispatch on the type byte — the same five data bytes mean humidity + temperature in mode 2 and something else entirely in a user-defined mode.

#### Routing and fragmentation

§6.6: fragmentation is automatic at the application layer, a record is never split across fragments, and a record that does not fit the remaining space is postponed to the next fragment. One fragment is one LoRaWAN uplink, so when the record list exceeds the payload that fits at the current data rate the node splits on record boundaries over consecutive uplinks. A decoder must tolerate fragments that end on a record boundary mid-list, and a tag that appears in one uplink and is missing from the next (the postponed record arrives in the following one).

### AT+MODEL explained: the eight tuning parameters a–h

`AT+MODEL=abcdefgh` is the whole of the scan configuration (§2.3.2). Each letter is one hex byte (or a hex string) appended in order; the downlink form is `0x08` followed by exactly the same bytes.

| Param | Meaning                     | Values and limits                                                                       |
| ----- | --------------------------- | --------------------------------------------------------------------------------------- |
| `a`   | Mode / sensor type          | `0x01` TAH02, `0x02` ES01, `0x03` iBeacon, `0x04`–`0x16` user-defined                   |
| `b`   | Effective data length       | `0` cancels the mode; TAH02 default 4, ES01 default 5; modes 1–2 need nothing after `b` |
| `c`   | Where the valid data lives  | `0x00` advertising packet, `0x01` scan-response packet                                  |
| `d`   | Start of the valid data     | 0-based, maximum 30 as printed in §2.3.2.1.4                                            |
| `e`   | Scan-filter data length     | 1–31                                                                                    |
| `f`   | Where the filter data lives | `0x00` advertising packet, `0x01` scan-response packet                                  |
| `g`   | Start of the filter data    | 0-based, maximum 30                                                                     |
| `h`   | Filter data                 | hex string; include the AD type byte; more bytes = tighter filter                       |

**Modes 1 and 2, short form.** For the two Dragino tags the filter is baked in: `AT+MODEL=0104` starts TAH02 scanning, `0100` stops it; `AT+MODEL=0205` starts ES01, `0200` stops it. Per §2.3.2.1.2, once `b` is set the remaining parameters are not needed for modes 1–2, and `b=0` turns a mode off without touching the others.

**Mode 3, iBeacon.** `AT+MODEL=030500190b0004ff4c000215011223344556` reads as `a=03` (iBeacon), `b=05` (five data bytes captured), `c=00` (advertising packet), `d=19` (start at byte 25), `e=0b` (11 filter bytes), `f=00` (filter in the advertising packet), `g=04` (filter starts at byte 4), `h=ff4c000215011223344556` (AD type 0xFF, Company ID 4C 00, iBeacon prefix 02 15 01 12 23 34 45 56). `AT+MODEL=0300` disables it.

**Modes 4–16, user-defined capture.** §2.3.2.1.8 sets the workflow: get the raw advertising bytes from the sensor vendor (both packets), find the field you want, then express it as `b` (length), `c`/`d` (where the data is) and `e`/`f`/`g`/`h` (how to recognise the right advertiser). The manual's worked example:

```
  valid data : AD E8 F3 D4 B8 84 94 A0 AA F5 E2 0F 23 15 5A 95  (16 bytes, offset 0x20, advertising packet)
  filter data: 1A FF 4C 00 02 15 01 12 23 34 45 56 67 78 89 9A AB BC CD DE EF F0 27 17 70 73 C3  (27 bytes, offset 0x03)
  AT+MODEL=041600201b00031aff4c0002130112233445566778899aabbccddeeff027177073c3
```

Field by field: `a=04`, `b=16`, `c=00`, `d=20` (offset 32), `e=1b` (27), `f=00`, `g=03`, `h=1aff4c0002130112233445566778899aabbccddeeff027177073c3`.

**Two inconsistencies to check on a real unit.** The prose says the valid data length is "0x10 (16)" then annotates it `b = 0x16`, and the command carries `16` (22) — 16 bytes would be `b=0x10`. And §2.3.2.1.4 caps `d` at 30, yet this example uses `d = 0x20` (32); the iBeacon example (`d=0x19` = 25) is inside the cap. Verify against a BLE sniffer trace before trusting the user-defined example.

**Filtering by signal strength.** `AT+FILTERRSSI=XX` drops advertisers below the threshold: `AT+FILTERRSSI=-70` keeps −70…0 dBm, and the downlink is `0x09` plus the threshold as an unsigned byte (`09 BA` → −70). §6.5 recommends it, together with `AT+MODEL` filters, for staying inside the 40-per-cycle limit.

### Configuration commands and downlinks

The BH01 shares the DLWS-005 stack, so general system and LoRaWAN commands (keys, channels, ADR, duty cycle) are the ones on Dragino's "AT Commands" wiki page (§3.2). The BH01-specific commands from §3.3:

| Function           | AT command           | Downlink                         | Example in the manual                                                                              |
| ------------------ | -------------------- | -------------------------------- | -------------------------------------------------------------------------------------------------- |
| Transmit interval  | `AT+TDC`             | `0x01` + 3 bytes (s)             | `01000078` → 120 s; `0100012C` → 300 s                                                             |
| BLE scan time      | `AT+BLESCANTIME`     | `0x06` + 1 byte (s)              | `0607` → 7 s                                                                                       |
| Timed transmission | `AT+TIMEDSEND=a,b,c` | `0x07` + 1 byte enable + 3 bytes | `0701000030` printed as `AT+TIMEDSEND=1,10,60`                                                     |
| Read device status | —                    | `0x26 01`                        | triggers an FPort 5 uplink                                                                         |
| Set working mode   | `AT+MODEL=abcdefgh`  | `0x08` + same bytes              | `08 01 05` → `AT+MODEL=0105`; `08 03 05 00 19 0b 00 04 ff 4c 00 02 15 01 12 23 34 45 56` → iBeacon |
| RSSI filter        | `AT+FILTERRSSI=XX`   | `0x09` + 1 byte                  | `09 BA` → `AT+FILTERRSSI=-70`                                                                      |

**`AT+TDC`.** `AT+TDC=?` answers `1200000 OK` on a fresh unit (1200 s = 20 min); `AT+TDC=120000` sets 120 s. Minimum interval is 2 minutes. The downlink is a three-byte big-endian second count (`0x000078` = 120, `0x00012C` = 300). Each uplink also carries one scan window's records, so 2-minute reporting with a 7 s scan is the most aggressive combination the manual sanctions.

**`AT+BLESCANTIME`.** `AT+BLESCANTIME=?` answers `7 OK`; `AT+BLESCANTIME=5` sets five seconds. The window is how long the hub listens before compiling the records for the next uplink. §6.5: every configured broadcast is captured once within the window, but broadcast interval and distance mean the default may miss tags — raise the window rather than lowering `AT+TDC`.

**`AT+TIMEDSEND`.** `a` = enable (0/1), `b` = offset in seconds (0–3599) from the next full hour at which scanning starts, `c` = uplink interval in minutes (1–255). `AT+TIMEDSEND=1,10,60` starts scanning at 10 s past each hour and uplinks every 60 minutes: at 15:15 the first scan is 16:00:10, then 17:00:10. §3.3.3 warns that identically configured hubs collide and recommends staggering `b` (5 s, 10 s, 15 s …). The downlink is documented as `0x07` + 1 byte + 3 bytes with the example `0701000030`; that byte string does not obviously encode both a 10 s offset and a 60-minute interval, so set it by AT command and read back with `AT+TIMEDSEND=?`.

**Class A downlink timing.** Every downlink above is delivered **after** the node's next uplink: send the command, then wait for the scheduled uplink or press ACT 1–3 s to force one, and only then look for the effect (or the FPort 5 frame).

### Bluetooth sensor tags: DR-TAH02 and DR-ES01

The BH01 manual doubles as the configuration manual for the two Dragino BLE tags (§1.3, §6.1, §6.2).

| Item                     | DR-TAH02                                           | DR-ES01                     |
| ------------------------ | -------------------------------------------------- | --------------------------- |
| Bluetooth                | BLE 5.1                                            | BLE 5.3                     |
| Casing                   | PET composite, heat-sealed bag                     | PC                          |
| Temperature              | −40…+85 °C, ±0.3 °C                                | 0…+85 °C, ±0.2 °C           |
| Humidity                 | —                                                  | 0–100 % RH, ±2 % RH         |
| Waterproof               | IP67                                               | IP65                        |
| Battery                  | 600 mAh CR2450                                     | 1100 mAh AAA LR03 ×2        |
| Working temperature      | −40…+60 °C                                         | 0…+85 °C                    |
| Data storage             | 512 records                                        | not stated in §1.3          |
| Battery life             | 3 years (varies with power and broadcast settings) | 3 years (same caveat)       |
| Transmit power           | −19.5…+2.5 dBm, configurable                       | −20…+4 dBm, configurable    |
| Broadcast interval       | 500 ms, configurable                               | 1000 ms, configurable       |
| Sampling interval        | 5 min, configurable                                | —                           |
| Broadcast current        | 22 µA                                              | 34 µA                       |
| Range (default settings) | up to 100 m                                        | up to 100 m                 |
| Configuration app        | EW\_smartconfig (Android)                          | nRF Connect (Android / iOS) |

**DR-TAH02 via EW\_smartconfig (§6.1).** Search, connect to the device whose name starts with `TAH` and ends with the MAC printed on the label, then edit parameters. The register map: broadcast interval min/max `0x0100`/`0x0101` (default 800), broadcast channel `0x0102` (7), connection interval `0x0300`/`0x0301` (12), connection timeout `0x0303` (600), device name `0x0404` (`EW` + MAC) and length `0x0405` (14), password `0x0901` (default `31 32 33 34 35 46`), transmit power `0x0902` (default `0x0C`), battery level `0x0905`, battery sampling period `0x0906` (500, unit 10 ms), temperature sampling period `0x0908`, number of history records `0x0909`, history command `0x090B`.

Transmit power is a 12-step table: `0x01` −19.5 dBm, `0x02` −13.5, `0x03` −10, `0x04` −7, `0x05` −5, `0x06` −3.5, `0x07` −2, `0x08` −1, `0x09` 0, `0x0A` +1, `0x0B` +1.5, `0x0C` +2.5 dBm (default, quoted at 100 m). Dragino's advice is to test distance rather than trust the table: lower power = shorter range, higher power = shorter battery life.

**DR-ES01 via nRF Connect (§6.2).** Connect by MAC, open the characteristic whose UUID contains `750F`, write the 8-byte password — default `12345678` (`31 32 33 34 35 36 37 38`) — in the correct input type, then open `Radio TX Power` and write one signed byte. §6.2 warns the write window is about 30 seconds before the connection drops. Service UUID `A3C87500-8ED3-4BDF-8A39-A01BEBEDE295`, 14 characteristics: `7501` attribute (15 bytes), `7503` broadcast interval (2 bytes MSB, 500–10240 ms), `7504` transmit power (−40, −20, −16, −12, −8, −4, 0, 3, 4 dBm), `7506` lock state, `750A` raw page, `750B` factory reset (write `0x0B`), `750D` name (default `ES03`), `750F` password, `7510` disposition, `7511` history upload (10 bytes: 7-byte timestamp + 2-byte temperature + 1-byte humidity), `7512` record count, `7513` sampling period (ms), `7514` time sync (7 bytes), `7515` history command (0 upload, 1 stop, 2 clear).

**Worth flagging:** §6.2 links a document labelled "TAH01" for the ES01 section, and the ES01 characteristic table's default name reads `ES03` — likely a carry-over from a sibling tag. Check the advertised name in nRF Connect before searching for it.

### Capacity limits: 40 sensors per cycle, fragmentation and retention

Three published limits (§6.4–§6.7) decide whether a deployment is reliable.

**Forty sensors per cycle.** "The number of BLE sensors scanned in the same cycle is 40; data after more than 40 sensors will not be scanned to obtain data in this cycle." §6.5 adds that 40 is a hard upper limit and the way to live inside it is precise filtering — `AT+MODEL` filters to exclude irrelevant advertisers, `AT+FILTERRSSI` to exclude distant ones — plus a longer `AT+BLESCANTIME` if broadcasts are missed. A 41st tag may silently drop out of a cycle, and which one drops may change between cycles.

**Scan-window adequacy.** The FAQ describes the scan as capturing all configured broadcasts once within `AT+BLESCANTIME` (default 7 s) and says stability depends on the tag's broadcast interval and distance. A tag advertising every 1000 ms is heard about seven times in 7 s in free air; a tag advertising every 5 s may be caught once or not at all. With cold-chain tags set to a slow broadcast, raise the window.

**Automatic fragmentation.** §6.6: fragmentation happens at the application layer, a record is never split, and a record that does not fit the remaining space moves to the next fragment. Records per uplink is a floor division of the available LoRaWAN payload by the record size.

**Retention is one cycle.** §6.7: BLE scan records are not stored in Flash; retention equals one cycle and is cleared before the next cycle. There is no store-and-forward — a failed cycle is lost.

**Sizing example (OpenELAB arithmetic, not a Dragino statement).** A TAH02 record is 6 + 1 + 1 + 4 + 1 + 1 = 14 bytes, so 40 tags produce 560 bytes of FPort 2 payload per cycle. An EU868 DR3 frame carries about 51 bytes of application payload including the port, so the cycle needs roughly a dozen uplinks — exactly what the fragmentation rule describes. Size the window and interval for record volume, not tag count alone.

### Battery, power budget and the solar model protection state

**BH01-LB.** §1.4 gives an 8500 mAh Li/SOCl₂ battery, self-discharge below 1 % per year at 25 °C, 130 mA continuous ceiling and 2 A for 1 s boost; §5 identifies the pack as ER26500 + SPC1520 (the supercapacitor that supplies the transmit pulse). Quiescent draw is 5 µA at 3.3 V; the transmitter draws 125 mA at 20 dBm or 82 mA at 14 dBm. At 20 dBm the module is within 5 mA of the pack's stated continuous limit — which is why the SPC1520 exists, and why +22 dBm should not be used at the edge of the temperature range without confirming the pulse budget with Dragino. §5 points to the separate "Battery Info & Power Consumption Analysis" page for replacement; the pack is not a coin cell.

**BH01-LS.** Solar panel plus a 3000 mAh Li-ion cell. §6.3 answers the winter question — "why is there no LED response when I press the button on the solar panel model?" — the battery has entered protection mode; expose the panel to direct sunlight and the protection circuit releases. There is no charger connector in the manual.

**Power budget method.** The manual publishes no battery-life figure for either variant. What it gives is enough for a first-order estimate: 5 µA sleep, 125 mA at 20 dBm for preamble and payload, the daily uplink count from `AT+TDC`, and the scan window. The missing term is the BLE scanner's receive current, so any "X years" claim built from published numbers alone is an assumption. Use Dragino's battery-life calculator page, which §5 cites.

**What drains a BH01**, in order of impact: a short `AT+TDC`, a long `AT+BLESCANTIME` on a dense site, many tags forcing fragmented multi-uplink cycles, transmit power at maximum — and, on the LS, shade. None is published as a curve; measure battery voltage on FPort 5 over the first month and extrapolate.

### Firmware update, band change and the OTA path

§7 lists three reasons for new firmware: change frequency band or region, add features, fix bugs. Images and change log are at Dragino's firmware download location linked from the article. Two paths:

1. **Wireless OTA (recommended).** Dragino's LoRaWAN OTA upgrade article covers the server-side procedure; the BH01-side trigger is the activation sequence, during which the device "will enter OTA mode for 3 seconds" before joining (§1.6, §2.2). §1.1 describes OTA as running over a private LoRa protocol, so read the OTA article before scheduling a window.
2. **UART TTL.** The pin drawing shows the UART header (GND, TXD, RXD) next to the LA66 module with the ISP and RUN jumpers; Dragino's UART connection instructions cover wiring and the flashing tool.

**Band change is a firmware change.** §2.5: each band uses different firmware and the user updates the firmware to the band for their country. An EU868 unit cannot be moved to AU915 with an AT command. After a region change, update the firmware first, then re-join; the network server also needs a device profile for the new frequency plan, and FPort 5 should be checked to confirm the build.

**After any update**, re-read `AT+TDC=?`, `AT+BLESCANTIME=?` and `AT+MODEL=?`: confirm the interval and scan window survived and the scan modes are still active — a firmware default that reset `AT+MODEL` would look exactly like a dead tag fleet.

### Worked examples

**Example 1 — decode an FPort 5 status frame.** `44 01 00 01 00 0B 45`: byte 0 `0x44` = BH01; bytes 1–2 `0x0100` = firmware v1.0.0; byte 3 `0x01` = EU868; byte 4 `0x00` = no sub-band; bytes 5–6 `0x0B45` = 2885 mV. A frame with `0x04` in byte 3 would be AU915, `0x0B` CN470.

**Example 2 — decode a DR-TAH02 record on FPort 2.** `EE3B142832D1 01 04 2701 64 C3`: MAC EE:3B:14:28:32:D1, type `01` TAH02, length `04`, data `27 01` = 0x0127 = 295 → 29.5 °C, battery `0x64` = 100 %, RSSI `0xC3` = −61 dBm. The same MAC with type `02`, length `05`, data `4C 27 01` would be an ES01 at 76 % RH and 29.5 °C.

**Example 3 — ten-minute interval, AT and downlink.** AT: `AT+TDC=600000`. Downlink: 600 = 0x000258 → `01 00 02 58`. Verify with `AT+TDC=?` or by counting FPort 2 uplinks.

**Example 4 — hourly clock-aligned scanning.** `AT+TIMEDSEND=1,10,60`. On a site with four hubs, stagger the offsets: `1,5,60`, `1,15,60`, `1,25,60`, `1,35,60` — the §3.3.3 collision warning is exactly about this case.

**Example 5 — capture an iBeacon.** `AT+MODEL=030500190b0004ff4c000215011223344556` yields FPort 2 records of type `0x03`, length `0x06`: major, minor, measured power, battery, RSSI. Only beacons whose advertising packet carries `ff4c000215011223344556` at offset 4 are captured.

**Example 6 — RSSI floor.** `AT+FILTERRSSI=-70`, or downlink `09 BA` (−70 as a signed byte is 0xBA). Use it when a factory floor keeps seeing the same 55 tags from the neighbouring hall.

**Example 7 — uplinks for a 40-tag cycle.** 40 TAH02 records × 14 bytes = 560 bytes. At DR3 (51-byte application payload per uplink) that is ⌈560/51⌉ = 11 uplinks on record boundaries. OpenELAB arithmetic to show the order of magnitude; the exact figure depends on data rate and server settings.

### Acceptance testing and performance baseline

A BH01 is accepted on evidence, not on the green LED. Record these values at commissioning and keep them for comparison.

| Check            | How to observe it                    | Pass criterion                                                                  |
| ---------------- | ------------------------------------ | ------------------------------------------------------------------------------- |
| Join             | Network server console               | Join accept after the >3 s ACT press; green LED solid for 5 s                   |
| Device status    | Downlink `0x26 01`, read FPort 5     | Model `0x44`, expected firmware and band code, battery > 3400 mV for a fresh LB |
| Scan mode        | `AT+MODEL=?` over BLE                | Every intended mode listed; `0104` only if TAH02 tags are in range              |
| Tag inventory    | FPort 2 records over one cycle       | Every commissioned tag MAC appears; count ≤ 40                                  |
| RSSI             | RSSI byte per record                 | Commissioned tags at or above the site's chosen floor (for example −80 dBm)     |
| Record integrity | Compare with a reference thermometer | Within TAH02 ±0.3 °C / ES01 ±0.2 °C, no impossible values                       |
| Interval         | Server timestamps                    | Uplinks spaced by `AT+TDC` or the `AT+TIMEDSEND` schedule                       |
| Battery slope    | FPort 5 battery, weekly              | Flat within tens of mV per month at the chosen interval                         |

A useful baseline is a one-week log at the production interval: uplinks per day, records per uplink, distinct tag MACs per day, mean and minimum RSSI per tag. When a tag later disappears, compare against this baseline — a MAC that sat at −81 dBm and now sits at −95 dBm is a battery or placement problem, not a hub failure.

### Maintenance and lifecycle

* **Battery (LB).** The 8500 mAh pack is not a coin cell; §5 points to a separate battery replacement article. After a swap, read back `AT+TDC=?`, `AT+BLESCANTIME=?` and `AT+MODEL=?` — a pack swap is also when units get re-purposed.
* **Solar panel (LS).** Clean the panel on dusty sites; a dark unit recovers by exposing the panel to sunlight (§6.3). Check for new shade at each visit.
* **Firmware.** Track the change log (§7); update only with a reason (band change, a fix that affects you) and re-verify interval and scan mode afterwards.
* **Tag fleet.** DR-TAH02/DR-ES01 have their own 3-year battery life at default settings (§1.3). A tag that stops appearing while other records continue is a tag battery, placement or range problem; a TAH02 may still hold up to 512 records of local history (§1.3).
* **The 40-sensor budget** is the number to re-check at every site change: adding tags is trivial operationally and silent technically.
* **End of life.** The LB pack is a primary lithium cell and the LS a Li-ion cell; dispose of both under local battery regulations. Module, antenna and enclosure are ordinary WEEE.

### Deployment scenarios

**Cold-chain warehouse and freezer rooms.** The DR-TAH02 is the tag for this: −40…+85 °C, ±0.3 °C, IP67, heat-sealed PET casing, 5-minute sampling, 512 records of local storage. Mount the BH01 outside the insulated panels and within BLE range — 2.4 GHz does not pass well through metal-faced cold-room walls, and the tag's 100 m is a free-air figure at default power. Set `AT+MODEL=0104`, extend `AT+BLESCANTIME` if the tags broadcast slowly, and use the TAH02 power table to trade range against its 3-year battery life.

**Presence and asset tracking with iBeacon.** Mode 3 captures major, minor and measured power — enough to say "this asset is in this room" when one hub covers the room. The §4 dashboard example is RSSI-based zone detection, not direction finding: a beacon heard by two hubs at similar RSSI will not be localised reliably.

**Greenhouse and barn monitoring.** The DR-ES01 adds humidity (0–100 % RH, ±2 % RH) but its temperature range starts at 0 °C and its casing is IP65, so it suits a greenhouse rather than a freezer. A roof-space hub collecting from 5–15 ES01s is comfortably inside the 40-sensor limit.

**Building and heritage monitoring.** A BH01-LB on a wall with TAH02 tags gives temperature and humidity without a wired path; the Li-SOCl₂ pack and 20-minute default interval suit a low-maintenance install. Use `AT+TIMEDSEND` to align uplinks and stagger the offsets between hubs.

**Multi-hub coverage of one tag fleet.** Every hub reports every tag it hears, producing duplicates; the application can deduplicate on MAC and keep the strongest RSSI, which also gives coarse room-level location. Each hub's 40-sensor limit and fragmentation are independent.

### Troubleshooting

| Symptom                                           | Likely cause                                                                          | Fix                                                                                                                         |
| ------------------------------------------------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Node never joins                                  | OTAA keys mistyped; wrong band firmware; no gateway in range                          | Re-paste DevEUI/AppEUI/AppKey; check the FPort 5 band code; confirm coverage with a known-good node                         |
| Green LED fast-blinking, never solid              | Join attempts failing                                                                 | Check keys and the device profile (LoRaWAN 1.0.3, correct frequency plan); press ACT 1–3 s to wake BLE and read the console |
| No LED at all on a BH01-LS                        | Battery protection mode                                                               | Expose the solar panel to direct sunlight (§6.3) and retry                                                                  |
| FPort 5 status works, FPort 2 silent              | No `AT+MODEL` scan mode; filter too narrow; RSSI filter excluding tags                | Read `AT+MODEL=?`; enable `0104` / `0205` / the iBeacon command; relax `AT+FILTERRSSI`                                      |
| Some tags never appear                            | More than 40 advertisers; scan window too short; slow tag broadcast; flat tag battery | Filter down below 40 with `AT+MODEL`/RSSI, raise `AT+BLESCANTIME`, re-check the tag with its app                            |
| Tags appear, then stop                            | Node pressed ×5 into deep sleep; long interval; battery exhausted                     | Press ACT >3 s to re-activate; read `AT+TDC=?`; check FPort 5 battery voltage                                               |
| Records look truncated                            | Normal application-layer fragmentation                                                | Decode across consecutive uplinks; not every cycle fits in one frame                                                        |
| Downlink seems to do nothing                      | Class A: delivered only after the next uplink                                         | Send it, then wait for the scheduled uplink or trigger one with a 1–3 s ACT press                                           |
| Decoded temperature absurd                        | Big-endian assumption; type byte ignored                                              | Temperature is little-endian (`27 01` = 29.5 °C); dispatch on the sensor-type byte                                          |
| RSSI shows 195 instead of −61                     | Signed/unsigned error                                                                 | Read RSSI as int8 (`0xC3` = −61)                                                                                            |
| `AT+FILTERRSSI` excludes everything               | Wrong sign in the AT form, wrong unsigned byte in the downlink                        | `AT+FILTERRSSI=-70`; downlink `09 BA`                                                                                       |
| `AT+TIMEDSEND` schedule unexpected after downlink | Manual's downlink example does not map cleanly onto the AT parameters                 | Set with `AT+TIMEDSEND=a,b,c` over BLE and read back with `AT+TIMEDSEND=?`                                                  |
| BLE app cannot see the hub                        | BLE radio sleeps 60 s after activity                                                  | Press ACT 1–3 s or >3 s to wake it, then connect within 60 s                                                                |
| Battery falls faster than expected                | Short `AT+TDC`, long scan window, many tags, max TX power, cold site, shaded panel    | Lengthen interval, filter the tag fleet, reduce TX power, check panel                                                       |

### Frequently asked questions

**Does the BH01 include any Bluetooth tags?** No. §8 states the BH01-LB/LS does not include tags and lists DR-TAH02 and DR-ES01 as separate purchases.

**Which Bluetooth sensors can it read?** Three built-in modes — DR-TAH02, DR-ES01, iBeacon — plus user-defined modes 4–16 for byte-level capture. The introduction also names BCN02 and third-party BLE sensors, reached through the user-defined modes.

**Does it connect (GATT) or only listen?** Only listen. BLE is used for AT configuration; sensor data comes from advertising and scan-response packets, so a sensor that keeps its reading behind a GATT characteristic cannot be read directly.

**LB or LS?** 8500 mAh Li-SOCl₂ (ER26500 + SPC1520) versus solar plus 3000 mAh Li-ion. Everything else in the manual applies to both.

**How many sensors per hub?** 40 per scan cycle, a hard limit (§6.4); §6.5 recommends filters and a suitable scan window to stay inside it.

**How long does the battery last?** dragino publishes no figure for the BH01 — only currents and capacities. Use the calculator linked from §5 with your interval, scan window and tag count.

**Can I change the band later?** Yes, by flashing the firmware build for the target band (§2.5, §7). Not an AT setting.

**Is data stored during an outage?** No. §6.7: records are not stored in Flash, retention is one cycle and they are cleared before the next cycle.

**How is a long tag list uploaded?** Automatically fragmented at the application layer; no record is split and a record that does not fit is postponed (§6.6).

**How do I read battery voltage?** Downlink `0x26 01`; the FPort 5 reply carries the battery in millivolts.

**What is `AT+TIMEDSEND` for?** Clock-aligned scanning: scan at a fixed offset past the hour and uplink every N minutes; stagger the offset across co-located hubs.

**Does the §4 dashboard mean the hub locates beacons?** It plots hubs on a floor plan and highlights the nearest using RSSI — an application on top of RSSI, not a positioning feature of the BH01.

**Where is the manual?** `wiki.dragino.com/docs/LoRaWAN-End-Node/smart-home-controls/bh01-lb/` — one page for both variants.

### Downloads and technical documents

| Resource                             | Link                                                                                                                                                       | Purpose                                                                                     |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| BH01-LB/LS documentation centre page | [wiki.dragino.com/docs/LoRaWAN-End-Node/smart-home-controls/bh01-lb/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/smart-home-controls/bh01-lb/)         | The official manual used for this guide (§1–§9)                                             |
| Dragino end-node decoder repository  | [github.com/dragino/dragino-end-node-decoder](https://github.com/dragino/dragino-end-node-decoder)                                                         | Official TTN v3 payload decoder, folder `BH01-LB`                                           |
| Dragino AT commands reference        | [wiki.dragino.com/docs/LoRaWAN-End-Node/at-commands/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/at-commands/)                                         | General DLWS-005 commands shared by the BH01                                                |
| Dragino OTA upgrade mode             | [wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/](https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/) | Wireless firmware update procedure cited in §7                                              |
| Dragino battery life calculator      | [wiki.dragino.com/docs/lorawan-battery-life/](https://wiki.dragino.com/docs/lorawan-battery-life/)                                                         | Power-consumption analysis cited in §5                                                      |
| Dragino downloads                    | [dragino.com/downloads/](https://www.dragino.com/downloads/)                                                                                               | Datasheets, firmware images and change logs                                                 |
| DR-TAH02 / DR-ES01 tag documentation | [wiki.dragino.com](https://wiki.dragino.com/)                                                                                                              | Tag manuals referenced from §1.3 and §6                                                     |
| Dragino support                      | [support@dragino.com](mailto:support@dragino.com)                                                                                                          | Confirm band builds, +22 dBm pulse budget and firmware questions; Mon–Fri 09:00–18:00 GMT+8 |

### References and validation

* **Activation press duration.** §1.6's button table says ">3 s"; §2.2 step 3 says "press the button for 5 seconds". Both work; the table threshold is authoritative.
* **Worked user-defined example has two arithmetic slips.** §2.3.2.1.8 computes a 16-byte valid data field then sets `b = 0x16` (22) in the command string, and uses `d = 0x20` (32) although §2.3.2.1.4 caps `d` at 30. The iBeacon example is consistent (`b=05`, `d=0x19`). Verify offsets on a sniffer before copying.
* **`AT+TIMEDSEND` downlink example.** §3.3.3 says the payload is `0x07` + enable byte + 3 time bytes and prints `0701000030` as equivalent to `AT+TIMEDSEND=1,10,60`; those bytes do not transparently encode a 10 s offset plus a 60-minute interval. Use the AT form and read back.
* **Dashboard text claims on-board sensors.** §4.2 says "the BH01 devices are equipped with advanced temperature and humidity sensors"; §1.4 lists no such sensing in the hub and §1.3 attributes those readings to the DR-TAH02 and DR-ES01. Read §4.2 as describing the tags' data.
* **Band tables disagree in width.** §1.2 and §8 list eight bands; the FPort 5 table (§2.3.1) lists 14 codes including KZ865, RU864, AS923-1/2/3 and MA869 — firmware build identifiers.
* **Pin table is a photograph, not a list.** §1.8 is an annotated PCB photograph; no electrical table is published.
* **Dimensions only in drawings; §9 weight blank.** LB 117.50 × 55.60 × 47 mm (74 mm hole pitch, 127.80 mm overall); LS roughly 168 × 108 × 40 mm.
* **No IP rating and no hub battery-life figure** are published; the 100 m range belongs to the tags.
* **DR-ES01 appendix carries a sibling name.** §6.2 links a "TAH01" document and the characteristic table's default name reads `ES03`. Check the unit's advertised name.
* **Price coverage.** The 18 December 2026 workbook has one BH01 row (row 76, IoT-Shop, €54.62 incl. VAT, no SKU, "single listing / match not confirmed"); its "exact manual not located" scope note is out of date. No DR-TAH02 or DR-ES01 row exists in the workbook.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino BCN02 BLE beacon](dragino-bcn02-ble-ibeacon.md) · [Dragino LHT65N temperature and humidity sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino LSN50v2 sensor node](dragino-lsn50v2-sensor-node.md) · [Dragino LT-22222-L I/O controller](dragino-lt-22222-l-io-controller.md) · [Dragino PB05-L push button](dragino-pb05-l-push-button.md) · [AIoT documentation overview](../aiot-wiki-home-page.md) · [OpenELAB Wiki home](../../)
