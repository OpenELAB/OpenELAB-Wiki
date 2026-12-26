---
description: >-
  Dragino PB05-L guide: LoRaWAN 1.0.3 Class A five-button wall panel and
  push-button sensor, 2 x AA LR6 batteries, approximately 30k presses, 5 uA idle
  and 110 mA peak transmit current, IP20, -10 to 50
keywords:
  - Dragino PB05-L
  - PB05-L push button
  - LoRaWAN push button
  - PB05-L payload decoder
  - PB05-L FPort 2
  - PB05-L FPort 3
  - PB05-L FPort 5
  - PB05-L AT commands
  - PB05-L downlink commands
  - PB05-L manual
  - PB05-L datasheet
  - PB05-L setup guide
  - PB05-L troubleshooting
  - PB05-L datalog
  - PB05-L sensor model 0x3B
  - PB05-L 0x26 01
---

# Dragino PB05-L LoRaWAN Push Button: Five Buttons, Buzzer Feedback, FPort 2/3/5 and Downlink Commands

{% hint style="info" %}
**The Dragino PB05-L is a wall-mounted LoRaWAN 1.0.3 Class A five-button panel with 2 × AA batteries, a tri-colour LED and a speaker that can play both a key tone and an ACK tone.** A short press sends an alarm-flagged FPort 2 uplink immediately; the default 20-minute heartbeat, FPort 3 datalog and the 0x26 01 status request are the other paths you will use. **The official manual says the FPort 5 sensor-model byte is 0x3B, while the published decoder checks 0x35; the manual and decoder also swap the two Sound\_ACK/Sound\_key bits. Treat those as validation points, not silent assumptions.**
{% endhint %}

### What the Dragino PB05-L is — and what it is not

The **Dragino PB05-L** is a "wireless device with 5 push buttons" that sends a LoRaWAN packet when a button is pressed (§1.1). It is a fixed, wall-mountable feedback or call-button panel rather than a general-purpose remote control: the five keys are alarm inputs, the board stores them as a five-bit key mask, and it adds a built-in speaker and tri-colour LED so the person pressing a key gets local confirmation.

![The Dragino PB05-L five-button LoRaWAN panel](https://wiki.dragino.com/assets/images/1779518258761-931-500193de5c19cd9731880441c6db0ba8.jpg)

_The PB05-L front panel: five push buttons under a customisable sticker area, with an LED and buzzer behind the face and a 2 × AA battery compartment at the bottom._

**What is actually inside.** Dragino lists **5 push buttons**, a **built-in speaker**, **LoRaWAN v1.0.3 Class A**, **AT-command configuration**, **remote downlink configuration** and a firmware-upgradable programming port (§1.2). It runs from **2 × AA LR6 (1.5 V) cells**, which the manual says should deliver "approximately 30k presses across all five buttons"; when they run out they can be replaced (§1.1, §4.1). Idle current is **5 µA** and maximum transmit current is **110 mA** (§1.3). The enclosure is **IP20** (§1.2) — an indoor, dry-location product. The default periodic uplink is every **20 minutes** (§2.1, §2.4.2).

**The interaction model.** A press on an _alarm_ button causes an immediate uplink with the alarm flag set and the corresponding key bit set (§2.7). The receive side is LoRaWAN Class A, so the confirmation arrives only after the next uplink; while waiting, the red LED flashes until the network returns an ACK, then the blue LED stays on for five seconds (§2.8). The buzzer can play a key tone on press and an ACK tone when confirmation arrives, and either sound can be turned off (§2.9, §3.3).

**What it is not.**

* **Not a life-safety or emergency-stop device.** Nothing in the page claims EN 54, UL 864, SIL, a supervised radio path or a guaranteed delivery time. The manual's confirmed-uplink mode is a LoRaWAN ACK mechanism, not a certified alarm panel.
* **Not IP65 or outdoor-rated.** §1.2 says **IP20**. A transit shelter, factory wall or service counter is plausible; a rain-exposed bus stop face is not.
* **Not a five-channel radio.** One radio transmits a five-byte payload carrying one key mask. Two keys pressed within the same transmit window may appear in one packet; the manual does not define a multi-key scan order beyond the bit map.
* **Not Class C and not mains-powered.** It is a battery Class A device with a 20-minute default heartbeat. There is no continuous receive path and no external power input on the standard unit.
* **Not a device with a pre-attached branded face.** The PVC sticker is "not attached by default" for customisation (§1.6); §7.1 says a default sticker artwork exists but ships loose.
* **Not the older PB01-L.** The §2.3 network-diagram prose says "The PB01-L sends" — a copy-paste slip in the PB05-L manual. The actual product, payload decoder and button count are PB05-L; do not order a PB01-L accessory on that sentence alone.
* **Not a sensor with a calibrated temperature or humidity reading.** Temperature appears only as a storage/operating limit (§1.4). The battery voltage in FPort 2 is the supply measurement, not a calibrated environmental sensor.

### Order codes, packing data and what has to be added

§8 gives the order code as **`PB05-L-XX`**, with `XX` the frequency band. The list is **AS923, AU915, EU433, EU868, KR920, US915, IN865 and CN470**. §1.2's feature list is shorter and different: **CN470, EU433, KR920, US915, EU868, AS923 and AU915** — it omits IN865. Ask for the band suffix in writing and check the label; an IN865 unit is listed in §8 even though the feature summary does not mention it.

**In the box.** §9 lists one item: **PB05-L LoRaWAN Push Buttons × 1**. There is no gateway, no network-server subscription, no mounting screw kit, no USB cable and no E2 breakout cable in that list. §9's dimension and weight fields are printed as blank placeholders ("Device Size: cm", "Device Weight: g", "Package Size / pcs: cm", "Weight / pcs: g"). The page therefore does **not** supply a reliable shipping size or weight; confirm with the distributor rather than copying a guessed value into a freight quote.

**What the bill of materials needs.**

1. **Two AA LR6 cells.** The manual recommends generic AA batteries and gives a 2.1 V low-battery indication threshold (§4.1). Confirm whether the retailer includes cells; §9's packing list does not.
2. **A LoRaWAN gateway and network server.** The panel needs coverage from a gateway on the ordered band and an application registered in The Things Stack, ChirpStack or another LoRaWAN 1.0.3 server (§2.3.1). The manual's example is The Things Stack Sandbox.
3. **An installation surface and fasteners.** §1.2 says "Wall-mountable" and §1.7 gives a mechanical drawing, but the packing list does not name screws or an adhesive pad. The enclosure has no user-serviceable screws (§4.1); mounting hardware is a site decision.
4. **The E2 extension cable if you need serial configuration.** §2.10 describes a 1 m breakout cable that exposes the Type-C pins for AT commands and firmware updates on PB05-L, LHT52 and LHT65N. A standard USB-C data cable is not described as an AT-console cable; the E2 breakout is the documented accessory.
5. **A custom sticker if the default face is not suitable.** §7.1 says the PVC sticker is not attached by default so that a customised panel design can be fitted. The default artwork and a design template are linked from that FAQ; plan print lead time.

### Official specifications: radio, power and enclosure

The PB05-L page has no single datasheet table; the specifications are split across §1.2–§1.4, §2.1, §4 and §8. Consolidated, the official figures are:

| Item                    | Official figure                                                       | Where it appears | What it means in practice                                             |
| ----------------------- | --------------------------------------------------------------------- | ---------------- | --------------------------------------------------------------------- |
| Product type            | LoRaWAN push-button panel, 5 push buttons                             | §1.1, §1.2       | Alarm-style key inputs, not a five-channel analog sensor              |
| Protocol                | LoRaWAN v1.0.3, Class A                                               | §1.1, §1.2       | Uplink-initiated; downlinks wait for the next uplink                  |
| Frequency bands         | CN470, EU433, KR920, US915, EU868, AS923, AU915 (§1.2); §8 adds IN865 | §1.2, §8         | Order the exact band suffix; regional firmware matters                |
| Supply                  | 2 × AA LR6, 1.5 V                                                     | §1.1, §4.1       | User-replaceable; no external DC input documented                     |
| Battery endurance       | "approximately 30k presses across all five buttons"                   | §1.1             | Press-count claim, not a calendar-life guarantee; radio rate matters  |
| Idle current            | 5 µA                                                                  | §1.3             | Quiescent figure for battery-life budgeting                           |
| Transmit current        | Max 110 mA                                                            | §1.3             | Peak current; the AA cells must survive the pulse at cold temperature |
| Default uplink interval | 20 minutes                                                            | §2.1, §2.4.2     | `AT+TDC` default in §3.1 is 1200000 ms                                |
| Operating temperature   | −10 to 50 °C, or −40 to 60 °C depending on battery type               | §1.4             | The cell datasheet, not the radio, is the limiting item               |
| Enclosure               | Wall-mountable, IP20                                                  | §1.2             | Indoor dust/water rating; not washdown or outdoor                     |
| Buttons                 | 5 push buttons + ACT button                                           | §1.1, §2.7       | Five alarm keys plus a recessed-ish reset/activate key                |
| Audio                   | Built-in speaker; button sound and ACK sound                          | §1.1, §2.9       | Both can be enabled/disabled with `AT+SOUND`                          |
| Indicators              | Tri-colour LED (green/blue/red)                                       | §2.8             | Join, uplink and ACK states                                           |
| Configuration           | AT commands; LoRaWAN downlink                                         | §1.2, §3         | Password-protected serial console; remote parameters                  |
| Firmware                | Upgradeable via programming port; OTA recommended                     | §1.2, §5         | E2 cable for UART; OTA over LoRaWAN when available                    |
| Packing data            | One unit; dimension/weight fields blank                               | §9               | Not sufficient for freight calculations                               |

**Temperature is a battery choice.** §1.4 gives two ranges: **−10 to 50 °C** or **−40 to 60 °C**, explicitly "depends on the battery type, see FAQ". An industrial freezer or a cold-store wall needs a cell rated for that range and a check that the 110 mA transmit pulse does not collapse the supply; the page does not name a specific cell model.

### Retailer listings versus the official documentation

The OpenELAB retailer comparison workbook (Dragino row 317) records three EU listings for the PB05-L, prices as of **18 December 2026**:

| Retailer | SKU            | Band                   | Price excl. VAT | Price incl. VAT |
| -------- | -------------- | ---------------------- | --------------- | --------------- |
| IoT-Shop | `DG-PB05-L`    | Not printed in the SKU | —               | **€28.44**      |
| Antratek | `PB05-L-EU868` | EU868                  | **€39.95**      | **€47.54**      |
| EXP-Tech | `PB05-L-EU868` | EU868                  | **€26.60**      | —               |

The spread is wide: roughly €26.60 to €39.95 before tax for the same EU868 product family. The IoT-Shop SKU does not print the band, so confirm it is EU868 before assuming the €28.44 listing is directly comparable. I have not re-checked stock or today's price independently; the comparison is a dated snapshot, not a quote.

**What the listing price covers.** The official packing list is one PB05-L only (§9). Two AA cells, a gateway, a network-server account, mounting hardware, the E2 cable and a custom printed sticker are not in that list. The retailer page may bundle or exclude batteries; that is a listing-specific check. For a ten-door pilot, budget for ten units plus at least one E2 cable for bench configuration if you intend to use AT commands.

**Checks before ordering.**

* **Band suffix.** `EU868` is explicit at Antratek and EXP-Tech. For US915, AU915, AS923, IN865, KR920, CN470 or EU433, order the corresponding `PB05-L-XX` and make sure the firmware image matches. The band is not merely a server setting.
* **Sticker and face.** §1.6 says the PVC sticker is not attached by default. If the panel will be labelled "Cleanliness / Punctuality / Overall", ask the seller whether a custom sticker is included; otherwise order the print separately from the §7.1 design template.
* **Firmware version.** Ask for a unit with a current image and read the version in FPort 5 after joining. The manual's examples use `0x0100` = v1.0.0 and the decoder prints major.minor.patch from the two-byte field.
* **Battery type.** For a cold room, specify cells rated to the required temperature and test the transmit pulse; the PB05-L's two ranges are battery-dependent (§1.4).

### Hardware: enclosure, batteries, ACT button and the five alarm keys

**The enclosure.** §1.6 shows the front panel and §1.7 gives the mechanical drawing. The outer shell is a wall-mount box; §2.2 step 1 says "Open the enclosure from the bottom", and §4.1 adds that there are "no screws so you can use a nail to open it by the middle". That is a pry-open clip design, not a hinged service door. Do not use a metal screwdriver against the battery contacts, and do not force the seam beyond its clips.

![PB05-L product appearance and button layout](https://wiki.dragino.com/assets/images/image-20250303102218-1-14021177a4a84684175ebe54eef591ba.jpeg)

_The appearance view in §1.6: five keys across the face, a status LED above them, and the bottom seam that is opened to reach the batteries._

![PB05-L mechanical drawing](https://wiki.dragino.com/assets/images/image-20250312090840-1-c6ea178425326cd7f0def722a040ddd0.png)

_The §1.7 mechanical drawing. The page does not fill in the §9 dimension fields, so use this drawing for the mounting envelope and confirm the exact millimetres with Dragino or the distributor._

**Opening and fitting cells.** §2.2's activation sequence is: open the bottom, insert **2 × AA LR6** in the correct direction, then long-press **ACT**. §4.1 repeats the polarity warning and shows the battery orientation. The two cells sit side by side in a holder; reverse one and the board sees no supply or a lower rail. If the panel does not wake, remove both cells, check the moulded `+`/`−` marks and the holder spring contacts, then refit them.

![The PB05-L battery compartment](https://wiki.dragino.com/assets/images/image-20250303105439-2-df4a94533302708bcfc154af5b4d937f.jpeg)

_The battery holder in §2.2/§4.1. The board uses two AA LR6 cells; the polarity silkscreen and spring ends must both be followed._

**The ACT button.** The key marked **ACT** on the board is the reset/activate control. §2.7: "Long-press the ACT button to reset the device and allow it to join the network again." §2.8: hold ACT until the green LED lights, then the green LED flashes as the node restarts, the blue LED flashes once for the join request, and green stays on for five seconds after successful join. A short press is not the documented reset gesture; use a long press and watch for green.

![The PB05-L ACT button](https://wiki.dragino.com/assets/images/image-20250303105945-3-8bb8a1f43226cdfd5518ebbe2b758da0.jpeg)

_The ACT key inside the enclosure. It is the long-press control for reset and rejoin; the five front-panel keys are the alarm inputs._

**The five alarm keys.** The front keys are numbered **key1 to key5** in the payload (§2.4.2) and are scanned into a five-bit mask: bit 0 = key1, bit 1 = key2, bit 2 = key3, bit 3 = key4, bit 4 = key5. §2.7: "When you press the alarm button, the PB05-L immediately uplinks data. The alarm flag is set to 'TRUE,' and the corresponding button status is 'Yes'." The face has five positions; the product page's use-case graphics show satisfaction faces, but §1.6 warns that the default PVC sticker ships unattached, so the physical legends are whatever sticker you fit.

**What the hardware does not include.** No tamper switch, no keypad lock, no NFC reader, no external contact input and no relay output appear in the manual. The Type-C port is a service connector for the E2 breakout/AT console and firmware work (§2.10), not a USB power input described for normal operation. An installer who needs a wired push button elsewhere should use the E2 wiring only if Dragino confirms the pin function; the page documents the breakout for configuration, not as a field-input interface.

### Activation, LEDs, button sounds and the immediate alarm uplink

**First power-up and join.** With fresh cells fitted and the enclosure closed, long-press ACT until the green LED appears. §2.8 gives this state machine:

1. On restart, the **green LED flashes**.
2. For each **join request**, the **green LED blinks once**.
3. On a successful join, **green stays on for five seconds**.
4. In normal operation, each uplink produces **one blue or green blink**.
5. When an alarm key is pressed, the **red LED flashes until an ACK** is received; after ACK, **blue stays on for five seconds**.

That LED vocabulary is the fastest bench diagnostic. If red flashes forever, the radio is transmitting the alarm uplink but the server/network is not ACKing it; if nothing happens after a long ACT press, check the cells and their polarity first.

**The immediate press path.** §2.7 says an alarm press immediately uplinks. The payload uses **FPort 2** (§2.4.2): byte 0–1 is battery voltage, byte 2 is the sound-enable bits, byte 3 bit 0 is the alarm flag, and byte 4 is the key bit mask. A key press therefore produces an FPort 2 frame with `Alarm = TRUE` and one key bit set, rather than waiting for the default 20-minute heartbeat. The periodic FPort 2 frame has the same layout with `Alarm = FALSE` and the key mask reflecting whatever state the firmware puts in it; the manual's wording ties the key bits to the uplink trigger.

**Sound behaviour.** §2.9 separates two tones: a **button sound** played after an alarm key is pressed, and an **ACK sound** played when the node receives an ACK. Both are enabled by default. §3.3's `AT+SOUND=x,y` sets the button sound (`x`) and ACK sound (`y`), with `0 = OFF` and `1 = ON`; the downlink is `0xA1` followed by the two bytes. §3.4's `AT+OPTION=0..4` selects one of five button-music types (default in the example is 3), and the downlink is `0xA3` plus one byte. §3.5's `AT+STIME` sets the required press hold, 0–1000 ms, downlink `0xA2` plus two bytes.

**The press-hold contradiction.** §3.5's table says `AT+STIME=1000` sets 1000 ms and the downlink `A203E8` equals 1000, but the paragraph immediately below says "Hold the alarm button for 10 seconds before the node will send the alarm packet." Ten seconds is not 1000 ms. The byte format and sample clearly implement 0–1000 ms; treat the "10 seconds" sentence as a documentation error and validate the actual hold time on the bench before relying on a long-press debounce.

### Registering the PB05-L in The Things Stack

§2.3.1 walks through The Things Stack (TTS) Sandbox. The same manual-registration pattern works on a private TTS or ChirpStack deployment if you enter the regional parameters and keys correctly.

**Network path.** The §2.3 diagram shows the panel sending a LoRa-modulated uplink to a gateway; the gateway forwards it over the internet to the network server, which passes the application payload to the application server. Downlinks follow the reverse path and are delivered on the next Class A receive window. The text in that section mistakenly says "The PB01-L sends"; the diagram and the rest of the page describe the PB05-L.

![PB05-L LoRaWAN network diagram](https://wiki.dragino.com/assets/images/image-20230426083617-1-2d08515ad171ffeaa78fda6161717b08.png)

_The official network path: five-button panel → LoRaWAN gateway → network server → application server, with Class A downlinks on the return path._

**Create an application.** Sign in to The Things Stack Sandbox (or your own TTS instance), choose **Applications**, and use **+ Add Application**. Supply a unique **Application ID**, optionally a name and description, and click **Create application** (§2.3.1.1). The three screenshots show the Applications list, the create form and the empty application view.

**Register the end device — manual only.** §2.3.1.2 says: "Currently, the PB05-L supports only manual registration." On **End devices**, click **+ Register end device**, choose **Enter end device specifics manually**, and set:

* **Frequency plan** — the plan matching the ordered band and, for US915/AU915, the sub-band you will use;
* **LoRaWAN version** — **LoRaWAN Specification 1.0.3**;
* **Regional Parameters version** — **RP001 Regional Parameters 1.0.3 revision A**;
* **JoinEUI** — the value printed as **AppEUI** on the PB05-L label;
* **DevEUI** and **AppKey** — from the same label;
* **End device ID** — a unique name in the application;
* **After registration** — **View registered end device**.

![Manual registration of the PB05-L in The Things Stack](https://wiki.dragino.com/assets/images/image-20250306095706-4-df9b93a0bf4b28be53fe07b23c7a131b.jpeg)

_The manual-registration form from §2.3.1.2. There is no PB05-L entry in the device repository, so JoinEUI, DevEUI and AppKey are transcribed from the unit label._

**Decoder.** In the device's **Payload formatters → Uplink** page, choose **Use Device repository formatters** only if your TTS instance has one; the manual's screenshot and text point to the Dragino **PB05-L decoder** and show a paste/select step. The official decoder file is the authority for field names and has two differences from the prose: FPort 5 checks `0x35` for the model while the manual prints `0x3B`, and its FPort 2 `Sound_key`/`Sound_ACK` bit assignments are reversed relative to §2.4.2. Load the current Dragino JavaScript and then verify one known frame against the tables in this guide.

**First traffic.** After the device joins, TTS Live Data should show FPort 5 status and then the periodic FPort 2 frame. The manual's screenshot (IMG15 in §2.3.1.3) shows the Live Data panel with the joined device. If fields are blank, check that the formatter is attached to the right application/device and that the FPort is 2, 3 or 5; the decoder returns "unknown FPort" for anything else.

### FPort 5: device status, model byte and the 0x26 01 query

The status request is a downlink payload of **`0x26 01`**. The manual says: "You can get the Device Status uplink through the downlink command: Downlink: 0x2601. The device uplinks the status using FPort=5." It does not print a downlink FPort in that sentence, so follow the network server's DLWS-005/downlink convention and confirm the request arrives; the reply itself is definitely on **FPort 5**.

The FPort 5 frame is **7 bytes**:

| Offset (bytes) | Size | Field                | Decode                                                                                                                                                                                                      |
| -------------- | ---- | -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0              | 1    | **Sensor Model**     | Manual: **`0x3B`** for PB05-L. Official decoder: checks **`0x35`** before emitting `SENSOR_MODEL = "PB05-L"`.                                                                                               |
| 1–2            | 2    | **Firmware Version** | Manual example `0x0100` = v1.0.0. Decoder: major = `bytes[1] & 0x0F`, minor = `bytes[2] >> 4`, patch = `bytes[2] & 0x0F`.                                                                                   |
| 3              | 1    | **Frequency Band**   | `01` EU868, `02` US915, `03` IN865, `04` AU915, `05` KZ865, `06` RU864, `07` AS923, `08` AS923-1, `09` AS923-2, `0A` AS923-3. The decoder additionally maps `0B` CN470, `0C` EU433, `0D` KR920, `0E` MA869. |
| 4              | 1    | **Sub-band**         | `0x00`–`0x08` only for CN470, AU915 and US915; other regions use `0x00`. The decoder prints `NULL` when the byte is `0xFF`.                                                                                 |
| 5–6            | 2    | **BAT**              | Big-endian millivolts. Example `0x0C48` = **3144 mV**.                                                                                                                                                      |

![FPort 5 device-status example in The Things Stack](https://wiki.dragino.com/assets/images/image-20241030165804-1-da1b6f258744a84ae633f310b1fe2295.png)

_The §2.4.1 status frame in the TTS Live Data panel: seven bytes on FPort 5 after the `26 01` request._

**Worked decode.** Suppose the seven bytes are `3B 01 00 01 00 0C 48`:

* model `0x3B` = PB05-L per the manual;
* firmware `01 00` = v1.0.0;
* band `01` = EU868;
* sub-band `00` = not applicable/zero;
* battery `0C48` = 3144 mV.

**Battery meaning.** `BAT` is the cell-pack voltage at the board in millivolts. §4.1 says a platform display of **2.1 V** means the batteries are running low. Do not infer state of charge from a single reading under transmit load; take a resting frame or trend the value over days.

### FPort 2: the five-byte key and alarm frame

FPort 2 is the "real-time sensor value" frame. It is sent after the FPort 5 status following a join and then periodically; the default interval is **20 minutes** (§2.4.2). An alarm-key press also produces this frame immediately (§2.7). The manual's table defines five bytes:

| Byte | Field                       | Width | Definition                                                                                                                                                         |
| ---- | --------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 0–1  | **Battery**                 | 2     | Big-endian millivolts. `0x0CEA` = **3306 mV**; `0x0D08` = **3336 mV**.                                                                                             |
| 2    | **Sound\_key & Sound\_ACK** | 1     | Bit 0 = `Sound_key`, bit 1 = `Sound_ACK` in the manual's prose: `0x03` = both ON, `0x01` = key ON/ACK OFF. The official decoder implements the opposite bit order. |
| 3    | **Alarm**                   | 1     | Bit 0 = 1 means an alarm-triggered packet (`Alarm=TRUE`); 0 means normal periodic data.                                                                            |
| 4    | **key1…key5**               | 1     | Bit 0 key1, bit 1 key2, bit 2 key3, bit 3 key4, bit 4 key5. `0x10` = key5 only; `0x01` = key1 only.                                                                |

![FPort 2 real-time payload in The Things Stack](https://wiki.dragino.com/assets/images/image-20241031101215-3-94882885091d596a7cc0ccef8b2b342a.png)

_The §2.4.2 FPort 2 example. The decoder gives the battery voltage and the five named key fields; check its sound-bit labels against the table before using them._

**Worked decode.** Take `0C EA 03 01 10`:

* battery `0x0CEA` = **3306 mV**;
* `0x03`: in the manual's convention, `Sound_ACK = (0x03 >> 1) & 1 = 1` and `Sound_key = 0x03 & 1 = 1`, so both sounds are ON;
* alarm `0x01 & 1 = 1` → **TRUE**, an alarm-key packet;
* key byte `0x10`: `(0x10 >> 4) & 1 = 1` → **key5 = Yes**; keys 1–4 are 0/No.

A normal heartbeat would have byte 3 = `00` and a key byte chosen by the firmware's current key state. The manual does not say whether a periodic frame preserves a previous key bit or clears it, so do not treat a non-alarm frame as a fresh button event without checking the `Alarm` bit and the sequence in Live Data.

**Low battery.** §4.1's low-battery threshold is **2.1 V** (2100 mV) on the platform. At `0x0834` the board is near that line; replace both AA cells as a pair. A single fresh cell and a tired cell produce a lower pack voltage and can cause transmit resets, even if the average looks acceptable.

**The bit-order trap.** This is the most consequential conflict for a dashboard. The manual says:

* `Sound_ACK = (byte >> 1) & 0x01` and `Sound_key = byte & 0x01` (so `0x01` = key ON, ACK OFF).

The published decoder says:

* `data.Sound_key = (byte >> 1) & 0x01` and `data.Sound_ACK = byte & 0x01`.

Both cannot be right. Pick one convention in your application, record the decoder commit you used, and verify by toggling `AT+SOUND=0,1` and watching the next FPort 2 frame.

### FPort 3: datalog format, 11-byte entries and worked decoding

The PB05-L can store data records and return them in **FPort 3** when polled. Each record occupies **11 bytes**, packed little-endian by field order:

| Offset | Size | Field                                | Meaning                                                                                                     |
| ------ | ---- | ------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| 0–3    | 4    | Reserve                              | Not interpreted in the manual or decoder                                                                    |
| 4      | 1    | **key5 & key4 & key3 & key2 & key1** | Bit 4 key5, bit 3 key4, bit 2 key3, bit 1 key2, bit 0 key1                                                  |
| 5      | 1    | Reserve                              | Not interpreted                                                                                             |
| 6      | 1    | **Poll message flag & alarm**        | bit 7 No-ACK, bit 6 Poll reply, bit 5 Sync time OK, bit 4 Unix-time request, bits 3–1 reserved, bit 0 Alarm |
| 7–10   | 4    | **Unix timestamp**                   | Big-endian seconds, e.g. `0x6722E531` = 1730340145                                                          |

![FPort 3 datalog response with multiple entries](https://wiki.dragino.com/assets/images/image-20241031135901-2-359f1961e416e3283e47e36eae8b4ac6.png)

_The §2.4.3 example: the server receives a long FPort 3 frame containing many 11-byte entries, each with its own key mask, flags and Unix time._

**Worked first entry.** The manual's sample starts `00000000 10 00 41 6722E531`, i.e. 11 bytes:

* bytes 0–3 `00000000`: reserved;
* byte 4 `10` = `0001 0000` → only **key5** is set (bit 4 = 1);
* byte 5 `00`: reserved;
* byte 6 `41` = `0100 0001`: bit 6 = **poll reply**, bit 0 = **alarm TRUE**;
* bytes 7–10 `6722E531` = 1,730,340,145 → **2024-10-31 02:02:25 UTC**.

The manual's accompanying prose says "key5 & key4" for `10(H)`; that is a typo. `0x10` is bit 4 only, so key5 = Yes and key4 = No. The decoder's loop reads `bytes[4+i]` for the key byte, which agrees with bit 4 = key5.

**How many entries fit.** The device fills the frame up to the maximum payload allowed at the current data rate and band. The manual's US915 example says:

| US915 DR | Maximum payload                    | Records sent |
| -------- | ---------------------------------- | ------------ |
| DR0      | 11 bytes                           | 1 entry      |
| DR1      | 53 bytes                           | 4 entries    |
| DR2      | "Payload includes 11 data entries" | 11 entries   |
| DR3      | "Payload includes 22 data entries" | 22 entries   |

The DR2/DR3 rows state an entry count, not a byte count; 11 × 11 = 121 bytes and 22 × 11 = 242 bytes, which is consistent with the larger US915 payload limits. On other regions the same 11-byte packing rule applies, and the network server's maximum payload size is the ceiling.

**No data.** §2.4.3: "If the PB05-L has no data at the polling time, it will transmit an uplink containing 11 bytes of zeros." That is an expected empty poll reply, not a corrupt frame. The official decoder still parses it as one entry with an empty key mask and a 1970 timestamp; check for the all-zero record before displaying a date.

### Time sync, PNACKMD and polling historical records (0x31)

The PB05-L has an internal clock and a datalog. §2.6.1 explains the design: every uplink is checked for an ACK; if no ACK arrives, the record is marked **non-ack** and stored. A later uplink that does get an ACK tells the node the network is reachable, and it resends the stored messages at a **10-second interval**. Importantly, the node sends the uplink in confirmed mode but the manual says it "won't re-transmit the packet if it doesn't get ACK"; it marks it instead. That is a store-and-forward design, not immediate LoRaWAN retransmission.

**Enable it.** §2.6.2 requires two settings:

* **`AT+SYNCMOD=1`** (default) — synchronise time through the LoRaWAN MAC `DeviceTimeReq`/`DeviceTimeAns` exchange;
* **`AT+PNACKMD=1`** — enable the non-ACK datalog feature.

**Time request period.** `AT+SYNCTDC` sets how often the node asks the server for time; the default is **10 days** (§2.6.2). After joining, the node sends a `DeviceTimeReq` MAC command and the server replies with `DeviceTimeAns`. If no answer arrives, the node keeps using its internal clock and waits for the next request. §2.6.4 warns that the server must support LoRaWAN 1.0.3 MAC (or later); it names ChirpStack, TTS v3 and Loriot as supporting it and says "TTS V3 v2 doesn't support" it. The note's "TTN V3 v2" wording is legacy naming; the operational check is whether your network server advertises MAC v1.0.3 and answers `DeviceTimeReq`.

**Manual time.** Set `AT+SYNCMOD=0` to use manual time. §2.6.4: otherwise a server-provided time will overwrite what you set. The manual does not print a separate `AT+TIME` syntax on this page, so use the DLWS-005 general AT command reference for the actual set-time command and keep `SYNCMOD=0` while commissioning.

**Poll downlink.** The historical query is:

`31 | Timestamp start (4 B) | Timestamp end (4 B) | Uplink interval (1 B)`

* **`31`** — fixed command;
* **start/end** — Unix timestamps, 4 bytes each;
* **interval** — seconds between response frames, range **5–255 s**; `0A` = 10 s.

The example in §2.6.5 is `31 61DE7C70 61DE8A80 0A`; the §3.1 table repeats `0X3161DE7C7061DE8A800A`. §3.1's row describes the fields with 2022/1/12 15:00:00 and 16:00:00, while §2.6.5's prose says "2024/10/31 01:30:00 to 2020/12/1 04:00:00" and then "Uplink Internal =5s" even though the example's last byte is `0A` = 10. Treat the hex field order and 5–255 s range as the implementable facts; compute your own start/end bytes and interval for the query.

**Response.** The node returns records on **FPort 3**, one or more 11-byte entries per frame, using the interval as the spacing between uplinks. A poll with no records returns an 11-byte all-zero frame (§2.4.3). The datalog's objective is that the server can recover sampling data after a network outage without the node needing to re-join.

### Downlink and AT command reference

The PB05-L uses the common **DLWS-005** command set plus PB05-specific buzzer commands. §3 says the general commands are documented on Dragino's **End Device Downlink Command** page; the table below collects the commands printed on the PB05-L page so you can see the whole configuration surface in one place.

| AT command                                | Default / example reply                   | Downlink payload                             | Effect and caveats                                                                                                                                    |
| ----------------------------------------- | ----------------------------------------- | -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AT+TDC=?` / `AT+TDC=300000`              | `1200000 OK` (20 min) / `OK`              | `01` + 3-byte seconds; `01 00 01 2C` = 300 s | Uplink interval. The example row pairs `AT+TDC=300000` (300 s) with `01 00 01 2C`; the prose conversion is correct for seconds.                       |
| `ATZ`                                     | —                                         | `04 FF`                                      | Reset node; required after `AT+NJM` changes.                                                                                                          |
| `AT+FDR`                                  | —                                         | `04 FE`                                      | Restore factory settings.                                                                                                                             |
| `AT+CFM=?` / `AT+CFM=1,7,1`               | `0,7,0 OK` / `OK`                         | `05 01 07 01`                                | Confirmed-uplink mode. Field layout: mode, retries, FCnt increment. The query example elsewhere returns `0 OK`; see conflict list.                    |
| `AT+NJM=?` / `AT+NJM=0`                   | `1 OK` (OTAA) / `OK`                      | `20 00` ABP, `20 01` OTAA                    | Network join mode; takes effect after `ATZ`.                                                                                                          |
| `AT+RPL=?` / `AT+RPL=1`                   | `0 OK` / `OK`                             | `21 01`                                      | Radio power level / command described by the common DLWS-005 page; check the linked table for the exact semantics of `RPL`.                           |
| `AT+ADR=?` / `AT+ADR=0`                   | Manual column says "1 OK" but "Default 0" | `22 00` off, `22 01` on                      | Adaptive data rate. The row contradicts itself; read the live value with `AT+ADR=?` before changing it.                                               |
| `AT+DR=?` / `AT+DR=1`                     | `OK`                                      | `22 00 01 01` (with ADR=0)                   | Data rate; only takes effect when ADR is off.                                                                                                         |
| `AT+TXP=?` / `AT+TXP=1`                   | `OK`                                      | same `22 <ADR><DR><TXP>` example             | Transmit power index; only when ADR is off.                                                                                                           |
| `AT+RJTDC=10`                             | `OK`                                      | `26 00 0A`                                   | RJTDC interval in minutes (`0x000A` = 10).                                                                                                            |
| Datalog poll                              | —                                         | `31` + start + end + interval                | FPort 3 historical query; interval 5–255 s; see the dedicated section.                                                                                |
| `AT+DDETECT=?` / `AT+DDETECT=1,1440,2880` | `1,1440,2880 OK`                          | `32 01 05 A0` open, `32 00 05 A0` close      | Re-join when no downlink arrives for the configured time. The 3-value AT form does not fit the 2-byte `05A0` (= 1440 min) downlink example; validate. |
| `AT+PWORD`                                | `123456 OK` / `OK`                        | **No downlink command**                      | Change the AT-console password; maximum 9 digits.                                                                                                     |
| `AT+SOUND=?` / `AT+SOUND=0,1`             | `1,1 OK` / `OK`                           | `A1 00 01`                                   | Button sound and ACK sound, each 0/1.                                                                                                                 |
| `AT+OPTION=?` / `AT+OPTION=1`             | `3 OK` / `OK`                             | `A3 00`                                      | Buzzer music type 0–4.                                                                                                                                |
| `AT+STIME=?` / `AT+STIME=1000`            | `0 OK` / `OK`                             | `A2 03 E8`                                   | Valid push time 0–1000 ms; the "10 seconds" sentence below the row is inconsistent.                                                                   |
| `AT+SYNCMOD` / `AT+SYNCTDC`               | `1` default / 10 days                     | —                                            | Time sync via MAC; use the general DLWS-005 downlink table for their byte encoding.                                                                   |
| `AT+PNACKMD=1`                            | —                                         | —                                            | Enable non-ACK datalog; required for FPort 3 history.                                                                                                 |

**How to send a downlink.** In TTS, open the end device → **Messaging → Downlink → Schedule downlink**, choose the confirmed/unconfirmed queue and FPort, paste the hex payload in the correct byte order and schedule it. On a Class A device the server holds it until the next uplink. The exact FPort for control commands is part of the DLWS-005 convention; the PB05-L page's table gives payloads without repeating that port. Use the Dragino common downlink page or your server's DLWS-005 integration notes rather than guessing a port.

**Factory reset vs reset.** `AT+FDR` (`04 FE`) restores defaults; `ATZ` (`04 FF`) resets the node and applies a changed join mode. Both are disruptive to a live installation. Record `AT+TDC`, `AT+SOUND`, `AT+OPTION`, `AT+STIME`, `AT+NJM`, `AT+CFM`, `AT+ADR`, `AT+DR`, `AT+TXP`, `AT+DDETECT` and `AT+PNACKMD` before a reset.

### AT console, password and the E2 extension cable

**Serial console.** §3: connect to the PB05-L's service port with a serial tool such as PuTTY or SecureCRT at **9600 baud**, 8 data bits, no parity, 1 stop bit (the page gives 9600 baud; the other framing values are the normal serial default). AT commands are disabled by default. Enter the password, default **`123456`**, then `ATZ` to activate the console. The command input timeout is **5 minutes**; after that, enter the password again.

![The PB05-L Type-C service connector and PC serial setup](https://wiki.dragino.com/assets/images/image-20250303141745-4-7256f6d68d131c57321e8f77a0d64638.jpeg)

_The §3 service connection: the board's Type-C connector goes to the E2 breakout and a PC serial terminal at 9600 baud._

![AT console after entering the password and ATZ](https://wiki.dragino.com/assets/images/image-20250303114409-8-7079b2e89cd13018f3e0690c752254ee.png)

_The §3 console example: password entry and `ATZ` activate the AT interface; the prompt returns after each command._

**Series commands.** `AT+PWORD`, `AT+SOUND`, `AT+OPTION` and `AT+STIME` are PB05-specific; the interval, join, CFM, ADR, DR/TXP, RJTDC, DDETECT and datalog controls are the common DLWS-005 set (§3). `AT+VER` is not shown on this page; use the FPort 5 reply for a remote firmware-version check rather than inventing a command.

**The E2 extension cable.** §2.10 describes a **1 m breakout cable** for the PB05-L Type-C connector. Its features are: AT commands; firmware updates for PB05-L; compatibility with LHT52 and LHT65N; and it "exposes all pins" from the Type-C connector. A pin-mapping diagram is printed in §2.10.

![The Dragino E2 1 m breakout cable](https://wiki.dragino.com/assets/images/image-20250303135532-3-b53fa9c50be03383de5e931ce87f8a4a.jpeg)

_The E2 breakout cable: a Type-C plug at one end and labelled header pins at the other, used for AT commands and firmware work._

![E2 cable pin mapping for the PB05-L](https://wiki.dragino.com/assets/images/image-20250303134914-1-c807e773e2f92294ed39943e71a80aaf.png)

_The official pin mapping between the PB05-L Type-C connector and the E2 cable. Use this diagram, not a generic USB-C breakout, before connecting a serial adapter._

**Bench procedure.** Disconnect the battery, connect the E2 cable to the PC serial adapter and the board, open the terminal at 9600 baud, fit the batteries, send the password and `ATZ`, then read the current configuration. Do not plug a USB-C charger into the board while the E2 header is wired; the manual describes the port as a programming/service interface, not a charging port. If the console prints nothing, check TX/RX crossover, ground continuity, the password window and that the board is powered.

**No over-the-air password change.** Because there is no downlink for `PWORD`, a remote site cannot be re-keyed over LoRaWAN. Plan a site visit or leave the default in place with physical access control. The same physical-access requirement applies to any firmware recovery that uses the UART route.

### Datacake dashboard: the official integration path

§2.5 shows how to forward PB05-L data from The Things Stack to Datacake. It is a display example, not a required part of the radio link.

**Prerequisites.** A TTS application with the PB05-L joined and sending data, plus a Datacake account (§2.5.1). In TTS, open **Applications → Integrations → Add integrations**, choose the **Datacake** webhook template, and copy the API token from Datacake **Account Settings → API Token** into the TTS webhook form (§2.5.2). The webhook ID is whatever unique name you choose.

**Add the device in Datacake.** Choose **Devices → + Add Device → LoRaWAN → Next**, select **New Product**, give the product a name (for example `pb05-l`) and continue; choose **The Things Stack V3**, enter the PB05-L **DevEUI** and a device name (for example `PB05`), then open the device's configuration page. Paste the Dragino TTN decoder into **Payload Decoder** and save. The §2.5 screenshots walk through the webhook setup, device creation and decoder paste.

### Battery life, replacement and the battery calculator

**Cells and replacement.** §4.1: PB05-L uses **2 × AA LR6 (1.5 V)**. When the platform shows about **2.1 V**, replace both with generic AA cells. The enclosure has no screws; §4.1 says to use a **nail in the middle seam** to open it, then install the cells in the orientation shown. The same photo is used in the activation step (IMG39/IMG40).

![Opening the PB05-L enclosure at the middle seam](https://wiki.dragino.com/assets/images/image-20250303112351-7-c29692af4931799f4c57c9154f1d6a22.png)

_§4.1: no screws; pry the middle seam carefully rather than levering the battery contacts._

![AA battery orientation in the PB05-L](https://wiki.dragino.com/assets/images/image-20250303105439-2-df4a94533302708bcfc154af5b4d937f.jpeg)

_The two AA cells and their polarity marks. Fit both, close the shell, and long-press ACT to restart and rejoin if needed._

**Battery life.** §1.1 states "approximately 30k presses across all five buttons" and §1.3 gives 5 µA idle / 110 mA max transmit. Those two figures are not a complete life model: the 20-minute heartbeat, join attempts, confirmed-mode traffic, downlink reception, datalog resends and temperature all draw current. §4.2 points to Dragino's **`DRAGINO_Battery_Life_Prediction_Table.xlsx`** as the updated calculator based on real-device measurements.

**Using the calculator.** Download the workbook from the §4.2 link, open it, choose **Product Model**, **Uplink Interval** and **Working Mode**, and read the life-expectancy columns on the right. The §4.2 screenshot shows the calculator's input cells. For a realistic estimate, use the production interval (not the 20-minute default if you change it), add the expected alarms per day, and derate for the site's cold or hot extreme. The calculator is an estimate, not a warranty.

### Firmware update: OTA and the UART TTL route

§5 lists three reasons to update: change the frequency band/region, add features and fix bugs. The official firmware and changelog are linked from the PB05-L page's "Firmware download link" (the Dropbox firmware folder).

**Recommended: OTA over LoRaWAN.** §5 calls wireless OTA the "Recommended way" and points to Dragino's **Firmware OTA Update for LoRaWAN End Node** guide. An OTA needs a compatible network server, a stable downlink path and enough battery for the transfer. Because the PB05-L is Class A, the server must wait for uplinks and pace the image chunks accordingly; do not start an OTA on a low battery or a marginal gateway.

**Alternative: UART TTL.** Use the E2 breakout and the UART TTL instruction linked from §5. This is the recovery path when the radio is not joined or an OTA fails. The manual says the E2 cable supports firmware updates for PB05-L (and LHT52/LHT65N). Follow the update tool's exact binary selection for the PB05-L image; do not flash an LHT52 or PB05-L image from another band unless the release notes explicitly permit it.

**Band changes.** A frequency-band change is a firmware image change, not an `AT+...` region switch in this manual. Order the band you need (PB05-L-XX) and, before a field OTA, confirm the image's band matches the gateway and the server frequency plan. The FPort 5 `Frequency Band` byte is the post-update check.

**Post-update checks.** Re-read FPort 5 (model/firmware/band/sub-band/battery), send `26 01` again, press each of the five keys and confirm the key bits, check `AT+SOUND` and `AT+OPTION` survived or were reset, and verify the datalog `PNACKMD`/time-sync settings. The manual's examples use firmware `0x0100` = v1.0.0; the published decoder prints major.minor.patch from the 2-byte field. If you change firmware, record the old and new version in the site log.

### Use cases: transport, events and service counters

The PB05-L's five keys and local sounds make it a compact satisfaction/feedback panel. §6 gives three deployment patterns.

**Public transport satisfaction.** "Public transport satisfaction terminals, placed inside buses, trams, or train stations, allow passengers to quickly rate aspects like cleanliness, punctuality, or overall experience after a ride" (§6.1). The panel is battery-powered and indoor, so a vehicle cabin or station wall is plausible where a gateway covers the route or stop. The five buttons can be labelled with five rating faces or five attributes; the LoRaWAN frame sends a key mask, so the application must map key number to the chosen question.

![Public transport satisfaction use case](https://wiki.dragino.com/assets/images/public-transport-dce9a98910ebd4a9a428582c78df80b3.jpg)

_§6.1: a five-button panel as a passenger feedback terminal inside a vehicle or station._

**Event or conference feedback.** §6.2: terminals at **session exits, information booths or entrance gates** let attendees rate talks, exhibitors or the overall event immediately, "without relying on constant internet connectivity". A hotel or conference centre can cover the rooms with a private gateway; the panel's datalog helps when a gateway is busy or the backhaul drops.

![Event and conference feedback use case](https://wiki.dragino.com/assets/images/conference-77b2556ea7d490c70fee947365702bfe.jpg)

_§6.2: a feedback panel at a session exit or information booth; the five keys map to five rating choices._

**Retail stores or service desks.** §6.3: at cashier counters or near store exits, the panel rates "staff behaviour, checkout experience, and store cleanliness". Here the ACK tone and LED matter: the customer gets immediate feedback without a screen, and the store gets a timestamped count of key presses. Avoid mounting it where a passer-by can press it accidentally, and label the question clearly because the device itself has no display.

![Retail store and service-desk feedback use case](https://wiki.dragino.com/assets/images/retail-store-1a183664ae200f9a0fc72df144704137.jpg)

_§6.3: a counter-mounted feedback panel; the buzzer and LED provide local confirmation while the payload carries only the key mask and alarm flag._

### Commissioning checklist and acceptance testing

Use this sequence on a bench with a gateway and a network server, then repeat the radio checks on site.

1. **Record the label.** Copy DevEUI, AppEUI and AppKey from the PB05-L. Confirm the order code's band suffix matches the unit and the gateway/server plan.
2. **Register before power-up.** Create the TTS application and register the end device manually: LoRaWAN 1.0.3, RP001 1.0.3 rev A, OTAA, frequency plan for the unit (§2.3.1.2). There is no device-repository entry.
3. **Install the decoder.** Use the official Dragino PB05-L JavaScript in Payload formatters → Uplink. Confirm the formatter is attached to this end device.
4. **Open the enclosure and fit cells.** Pry the bottom/middle seam, fit 2 × AA LR6 in the marked polarity, and check the board is powered (§2.2, §4.1).
5. **Long-press ACT.** Hold until green lights; watch green flash on restart, blue on join request and green for five seconds on join success (§2.8).
6. **Verify the first frames.** In Live Data, expect FPort 5 status after `26 01` or the join sequence, then FPort 2. Decode `BAT`, model, firmware, band, sub-band, alarm and key bytes.
7. **Confirm the decoder discrepancy.** Note the first model byte and the Sound\_key/Sound\_ACK labels. Record which values the unit actually sends before building a dashboard rule.
8. **Exercise all five keys.** Press key1 through key5 one at a time, five seconds apart. Each alarm press should produce immediate FPort 2 with `Alarm=TRUE`, the right key bit and an ACK/LED transition.
9. **Check the buzzer.** Listen for the button tone and ACK tone. Use `AT+SOUND=0,0`, `AT+SOUND=1,1` and `AT+OPTION=0..4` on the bench, then restore the intended configuration; test `AT+STIME` hold time explicitly because of the 10-second prose conflict.
10. **Set the interval.** Record the default `AT+TDC=?` (`1200000 OK` = 20 min). Choose the production interval from the battery calculator and application freshness need; change it by AT or downlink, then read it back.
11. **Test the trigger and datalog.** With `AT+SYNCMOD=1` and `AT+PNACKMD=1`, confirm a time sync (DeviceTimeAns in the server log), send an alarm, and verify the record appears in FPort 3. Poll a short window with `31` and check the 11-byte entry and all-zero empty response.
12. **Test the low-battery and reset paths.** Do not drain a cell in a live installation; on the bench, confirm the 2.1 V threshold is visible and that replacing the cells plus ACT restart rejoins. Confirm `AT+PWORD` is changed if the site requires it and that the password is recorded.
13. **Install and label.** Fit the custom sticker and mount the panel at the intended height. Verify the gateway path from the actual wall, not just from the bench. Check that the red LED does not stay flashing after a press.
14. **Record the acceptance evidence.** Save a screenshot of FPort 5, one FPort 2 alarm per key, one FPort 3 poll, the firmware version, the TTS decoder commit and the installed battery type.

**Acceptance table.** This is a bench/site acceptance record, not a certification. Fill in the date, firmware (`FPort 5`), gateway and network server.

| Test              | Method                                       | Pass criterion                                                 |
| ----------------- | -------------------------------------------- | -------------------------------------------------------------- |
| Join              | OTAA with registered keys; watch LED and TTS | Join accepted; green on 5 s; first frames arrive               |
| FPort 5           | Send `26 01` from the server                 | 7-byte reply on FPort 5; model byte logged; battery plausible  |
| FPort 2 heartbeat | Wait one interval or trigger after joining   | 5-byte frame; BAT matches a meter at the cells                 |
| Key mapping       | Press key1–key5 in turn                      | Exactly one bit set per press, in the expected position        |
| Alarm flag        | Compare alarm press with periodic uplink     | Alarm byte bit 0 = 1 on press; 0 on normal periodic frame      |
| ACK feedback      | Server returns ACK; watch LED/buzzer         | Red stops flashing; blue 5 s; ACK tone if enabled              |
| Datalog           | Poll a known time window                     | FPort 3 entries decode to the right key, alarm and timestamp   |
| Empty poll        | Poll a window with no data                   | 11 zero bytes on FPort 3; no false 1970 event in the dashboard |

### Troubleshooting

| Symptom                                                                  | Likely cause                                                                                               | Fix                                                                                                                                                                                                                                                   |
| ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No LED after fitting AA cells                                            | Cells reversed, flat, or enclosure not fully closed                                                        | Check both polarities against IMG40; fit a matched pair; confirm the seam is closed and long-press ACT (§2.2, §4.1)                                                                                                                                   |
| ACT press does nothing                                                   | Short press instead of long press                                                                          | Hold ACT until green lights, then release; watch the restart flash (§2.7–2.8)                                                                                                                                                                         |
| Green blinks forever, never stays on 5 s                                 | Not registered, wrong band/region, gateway out of range or JoinEUI/DevEUI/AppKey mismatch                  | Re-check the TTS manual registration, frequency plan and label; check gateway Live Data; verify antenna/gateway coverage                                                                                                                              |
| First FPort 5 starts with `0x35` or `0x3B` and decoder/table disagree    | Official manual and decoder differ on the PB05-L model byte                                                | Record the byte; do not gate the device solely on `0x3B`; update or patch the formatter and flag the conflict                                                                                                                                         |
| Decoded Sound\_key and Sound\_ACK look swapped                           | Manual bit order (bit 0 key, bit 1 ACK) is opposite the official decoder                                   | Toggle `AT+SOUND=0,1` and observe; choose one convention and document it                                                                                                                                                                              |
| Red LED flashes repeatedly and no ACK tone                               | No network ACK: unjoined, poor gateway path, downlink scheduling or wrong region                           | Check TTS Live Data and gateway logs; confirm uplink FPort 2 arrives; verify server can schedule Class A RX; confirm frequency plan                                                                                                                   |
| Button press ignored or needs a long hold                                | `AT+STIME` hold setting or the manual's inconsistent "10 s" prose                                          | Read `AT+STIME=?`; set a value in 0–1000 ms, test on the bench, and record the actual hold required                                                                                                                                                   |
| No datalog entries in FPort 3                                            | `PNACKMD` off, time not synced, poll window has no data, or FPort 3 decoder not loaded                     | Set `AT+PNACKMD=1` and `AT+SYNCMOD=1`; confirm the server supports MAC v1.0.3 and answers DeviceTimeReq; poll a window that contains a known alarm; all-zero reply = no data                                                                          |
| Poll returns a 1970 timestamp or `DATALOG` shows 1970                    | All-zero empty poll parsed as a normal 11-byte record                                                      | Treat 11 zero bytes as "no data"; do not display the decoder's zero timestamp as an event                                                                                                                                                             |
| Downlink command appears accepted but setting unchanged                  | Class A device is asleep; downlink queued for next uplink; wrong FPort/order; a conflicting manual default | Wait for the next uplink and read back with `AT+...=?` or FPort 5; confirm DLWS-005 FPort and command bytes; check the conflict list before assuming the device is faulty                                                                             |
| `AT+CFM=?` or `AT+ADR=?` reply differs from the table's "Default" column | The PB05-L page contradicts itself in §3.1                                                                 | Read the live value from the unit; the query response is the unit's current setting                                                                                                                                                                   |
| `AT+DDETECT` downlink does not carry both times                          | §3.1's downlink example uses only one `05A0` field while the AT form lists three values                    | Treat the printed 2-byte example as incomplete; use the common DLWS-005 DDETECT documentation or avoid remote DDETECT changes until confirmed                                                                                                         |
| Serial terminal silent                                                   | Wrong cable (non-E2 USB-C), wrong baud, no ground, unpowered board, password window expired                | Use the E2 breakout and pinout (https://wiki.dragino.com/assets/images/image-20250303134914-1-c807e773e2f92294ed39943e71a80aaf.png), 9600 baud, verify TX/RX/GND, fit batteries, send password then `ATZ`; the console times out after 5 minutes (§3) |
| Cannot change password over LoRaWAN                                      | `AT+PWORD` has no downlink command                                                                         | Change it over the serial console or leave the default and control physical access (§3.2)                                                                                                                                                             |

### Frequently asked questions

**How many buttons does the PB05-L have?** Five push buttons on the face plus the internal **ACT** button used for activation/reset (§1.1, §2.7). The five face keys map to bits 0–4 in the FPort 2/3 key byte.

**How long do the batteries last?** Dragino's headline is "approximately 30k presses across all five buttons" (§1.1); the real answer depends on the uplink interval, number of presses, join attempts, confirmed traffic and temperature. Use `DRAGINO_Battery_Life_Prediction_Table.xlsx` from §4.2. A platform reading near **2.1 V** means replace both AA cells (§4.1).

**Can I turn the beeper off?** Yes. `AT+SOUND=x,y` sets button sound and ACK sound independently (`0` off, `1` on); the downlink is `A1` followed by the two bytes (§3.3). `AT+OPTION=0..4` chooses the button-music type; `AT+STIME` sets the hold window (§3.4–3.5).

**Can I change the button labels?** The PVC sticker is not attached by default for customisation (§1.6). §7.1 says a default sticker with satisfaction icons exists and links a design template. The payload only reports `key1`–`key5`; your application decides what each key means.

**Is the PB05-L weatherproof?** No. §1.2 says **IP20**. Indoors, dry wall/counter/vehicle-cabin installations only. It is not a washdown or outdoor panel.

**Can I use it below 0 °C?** §1.4 gives **−10 to 50 °C** or **−40 to 60 °C** depending on battery type. Choose AA cells rated for the required range and test the 110 mA transmit pulse at the cold extreme.

**Which frequency bands are available?** §1.2 lists CN470, EU433, KR920, US915, EU868, AS923 and AU915; §8's order list adds IN865. Order the exact `PB05-L-XX` suffix and verify the firmware band in FPort 5. A band change is a firmware change, not a server setting alone.

**Does it need a gateway?** Yes. It is a LoRaWAN end device, not a cellular/Wi-Fi device. It needs a LoRaWAN gateway and a network server (The Things Stack, ChirpStack or another LoRaWAN 1.0.3 server). §2.3's diagram shows the gateway and network-server path.

**Which network server does the manual use?** The Things Stack Sandbox, with **manual** registration; the manual says PB05-L currently supports only manual registration, not a device-repository picker (§2.3.1.2). TTS v3 or another 1.0.3 MAC-capable server is needed for the DeviceTimeReq time sync feature (§2.6.2).

**How do I patch the model byte?** The manual says PB05-L model is `0x3B`; the official decoder checks `0x35`. If your unit sends `0x35`, the published decoder will name it PB05-L; if it sends `0x3B`, the published decoder may leave `SENSOR_MODEL` unset. Patch your formatter to accept both or record the raw first byte and decide after checking the firmware release notes.

**Why does my datalog show 1970?** An all-zero 11-byte empty-poll reply is decoded as one record with timestamp zero. Treat it as "no data" in the application (§2.4.3). A non-zero timestamp with a 1970 date would instead point to a bad time sync or a decoder issue.

**How do I retrieve history after an outage?** Ensure `AT+PNACKMD=1` and `AT+SYNCMOD=1`, then send the `31` poll downlink with start/end Unix timestamps and a 5–255 s interval. The node replies on FPort 3 with 11-byte records. The manual says non-ACK messages are stored and resent after a later ACK, at 10 s spacing (§2.6.1–2.6.2).

**What does `0x2601` do?** It requests device status; the reply is on **FPort 5** (§2.4.1). The example is 7 bytes: model, 2-byte firmware, band, sub-band, 2-byte battery voltage.

**Is the E2 cable required?** Not for normal LoRaWAN operation. It is required for the documented serial AT console and UART firmware update path, and it is sold as a 1 m breakout compatible with PB05-L, LHT52 and LHT65N (§2.10). A normal USB-C cable is not shown as an AT-console cable.

**Is the password remote-changeable?** No. `AT+PWORD` has no downlink command, maximum 9 digits (§3.2). The console timeout is five minutes, so re-enter the password after that.

### Downloads and technical documents

| Resource                          | Link                                                                                                                                                                                                                                                                                                                                                                     | Purpose                                                                                                                                       |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| PB05-L official documentation     | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/trackers-buttons-beacons/pb05-l/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/trackers-buttons-beacons/pb05-l/)                                                                                                                                                                                                       | Complete §1–§11 manual: introduction, activation, TTS, payloads, Datacake, AT/downlinks, battery, firmware, use cases, FAQ, order and packing |
| PB05-L official product page      | [https://www.dragino.com/products/lorawan-nb-iot-door-sensor-water-leak/item/354-pb05-l-lorawan-push-buttons.html](https://www.dragino.com/products/lorawan-nb-iot-door-sensor-water-leak/item/354-pb05-l-lorawan-push-buttons.html)                                                                                                                                     | Dragino product listing and the same downloads/links                                                                                          |
| PB05-L payload decoder            | [https://github.com/dragino/dragino-end-node-decoder/tree/main/PB05](https://github.com/dragino/dragino-end-node-decoder/tree/main/PB05)                                                                                                                                                                                                                                 | Official JavaScript decoder for FPort 2, 3 and 5; check the 0x35 model byte and Sound bit order                                               |
| PB05-L firmware download folder   | [https://www.dropbox.com/scl/fo/ztlw35a9xbkomu71u31im/AJMhnx3c0FzFZCAcS6HMXZ8/LoRaWAN%20End%20Node/PB05-L/Firmware?dl=0\&rlkey=slk2s7r8z5q5b4rwh7c1v01sc\&subfolder\_nav\_tracking=1](https://www.dropbox.com/scl/fo/ztlw35a9xbkomu71u31im/AJMhnx3c0FzFZCAcS6HMXZ8/LoRaWAN%20End%20Node/PB05-L/Firmware?dl=0\&rlkey=slk2s7r8z5q5b4rwh7c1v01sc\&subfolder_nav_tracking=1) | Firmware and changelog; linked from §5                                                                                                        |
| PB05-L documentation folder       | [https://www.dropbox.com/scl/fo/4i7ezfiwdxqvnmo5d30pe/AO8KACW7i6tRiNC22ZLR\_RU?rlkey=9z9bdlix0hal7dmy9lztgmrel\&st=9su98u3a\&dl=0](https://www.dropbox.com/scl/fo/4i7ezfiwdxqvnmo5d30pe/AO8KACW7i6tRiNC22ZLR_RU?rlkey=9z9bdlix0hal7dmy9lztgmrel\&st=9su98u3a\&dl=0)                                                                                                      | Dragino document folder referenced from the product page                                                                                      |
| Battery analysis folder           | [https://www.dropbox.com/sh/sxrgszkac4ips0q/AAA4XjBI3HAHNpdbU3ALN1j0a/Battery%20Document/Battery\_Analyze?dl=0\&subfolder\_nav\_tracking=1](https://www.dropbox.com/sh/sxrgszkac4ips0q/AAA4XjBI3HAHNpdbU3ALN1j0a/Battery%20Document/Battery_Analyze?dl=0\&subfolder_nav_tracking=1)                                                                                      | Battery-life prediction workbook and analysis referenced by §4.2                                                                              |
| AT command and downlink reference | [https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/](https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/)                                                                                                                                                                                                                                             | Common DLWS-005 AT commands, downlink formats and server-specific instructions                                                                |
| Firmware OTA update guide         | [https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/](https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/)                                                                                                                                                                                                                                                         | Recommended OTA procedure for LoRaWAN end nodes; UART TTL alternative is linked here                                                          |
| LoRaWAN server instructions       | [https://wiki.dragino.com/docs/LoRaWAN-Server/](https://wiki.dragino.com/docs/LoRaWAN-Server/)                                                                                                                                                                                                                                                                           | Server registration and integration links referenced by §3                                                                                    |
| LoRaWAN troubleshooting           | [https://wiki.dragino.com/docs/LoRaWAN-Trouble-Shootings/](https://wiki.dragino.com/docs/LoRaWAN-Trouble-Shootings/)                                                                                                                                                                                                                                                     | Dragino general LoRaWAN troubleshooting and FAQ material                                                                                      |
| Datacake documentation            | [https://docs.datacake.de/](https://docs.datacake.de/)                                                                                                                                                                                                                                                                                                                   | Dashboard/device setup referenced by §2.5                                                                                                     |

### References and validation

**Sources read on 26 December 2026:** the official Dragino documentation page `https://wiki.dragino.com/docs/LoRaWAN-End-Node/trackers-buttons-beacons/pb05-l/`, sections §1–§11; the Dragino product page `https://www.dragino.com/products/lorawan-nb-iot-door-sensor-water-leak/item/354-pb05-l-lorawan-push-buttons.html`; the published PB05 decoder in `github.com/dragino/dragino-end-node-decoder`; and the OpenELAB retailer comparison workbook Dragino row 317 for the 18 December 2026 prices. No hardware testing was performed.

**What was checked:** the §1.2/§1.4/§3.1 specs and order bands; the §2.2–§2.3 activation and TTS steps; the FPort 5 field sizes and example `0C48`; the FPort 2 five-byte layout and the `0CEA`/`0D08` examples; the FPort 3 11-byte layout, `10` key byte, `0x41` flags and `6722E531` timestamp; the decoder's FPort 2/3/5 branches; the §2.6 time-sync and polling logic; the §3.1–§3.5 AT/downlink rows; the E2 pin mapping and §4–§6 battery/firmware/use-case statements. The manual's prose was not treated as error-free where its own tables/examples disagree.

**Conflicts and gaps in the official materials, flagged for the reader:**

1. **FPort 5 model byte** — §2.4.1 says PB05-L's Sensor Model is **`0x3B`**; the published decoder checks **`0x35`** before emitting `SENSOR_MODEL = "PB05-L"`. Capture the first frame from your unit and patch/accept both values.
2. **Sound bit order** — §2.4.2 defines bit 0 as `Sound_key` and bit 1 as `Sound_ACK` (`0x03` = both, `0x01` = key on/ACK off); the decoder sets `Sound_key` from bit 1 and `Sound_ACK` from bit 0. Toggle `AT+SOUND=0,1` to determine the unit's behaviour.
3. **FPort 2 key-bit table** — §2.4.2's table header says `bit[1:7] | bit0` and its key5 text example uses `(0x10>>4)` but the surrounding wording has `bit[1:7]`/bit0 typos; the five bits are key1=bit0 through key5=bit4 in the worked examples.
4. **`AT+STIME` button hold** — §3.5's `AT+STIME=1000` row and `A203E8` example set a 0–1000 ms hold, while the explanatory sentence says "Hold the alarm button for 10 seconds". The 1000 ms interpretation agrees with the byte field and range.
5. **`AT+CFM`** — §3.1's query/default column says `0,7,0 OK` (default `0,7,0`), while the FAQ/other query examples show `0 OK`. Read the live reply and record the firmware-dependent format.
6. **`AT+ADR`** — §3.1 says `AT+ADR=?` returns `1 OK` but the same row's Default column says `0`. The current setting is firmware-dependent; query before changing.
7. **`AT+DDETECT`** — the AT form takes `1,1440,2880` (three values), but the downlink examples are `32 01 05 A0`/`32 00 05 A0`, containing only one 2-byte `05A0` (= 1440 min). The manual does not explain how the second time (2880) is encoded over the air.
8. **Datalog `key5 & key4` prose** — §2.4.3 says the first entry's `10(H)` means key5 & key4; the bit table and the decoder show `0x10` is bit 4 = key5 only, key4 = 0. Use the bit map.
9. **Datalog example dates** — §2.6.5's prose says the example polls "2024/10/31 01:30:00 to 2020/12/1 04:00:00" and "Uplink Internal =5s", while the same example's interval byte is `0A` = 10 s and §3.1 labels the start/end as 2022/1/12 15:00–16:00. Use your own calculated timestamps/interval; the field order is consistent.
10. **Manual §2.3 prose says "PB01-L"** — a copy-paste error in the PB05-L network paragraph. The product, payload tables and decoder are PB05-L.
11. **Bands** — §1.2's feature list omits IN865, while §8's order list includes it; the FPort 5 band table lists KZ865, RU864 and AS923-1/2/3, and the decoder adds CN470, EU433, KR920 and MA869. Confirm the actual firmware's band mapping.
12. **§2.6.2 server naming** — the note says "TTN V3 v2" does not support MAC v1.0.3, while TTS v3 is supported. The legacy naming is ambiguous; verify the actual network server version before enabling `SYNCMOD=1`.
13. **Packing data blank** — §9 prints `Device Size: cm`, `Device Weight: g`, `Package Size / pcs: cm`, `Weight / pcs: g` without numbers. Do not fabricate dimensions or shipping weight.

**Disclaimer.** No hardware testing was performed; all values were transcribed from the official documentation, the published decoder and the dated retailer workbook, and should be confirmed against the current Dragino manual and your unit's firmware before procurement or deployment.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino PB01 push button](dragino-pb01-lorawan-button.md) · [Dragino BCN02 beacon](dragino-bcn02-ble-ibeacon.md) · [Dragino LDS02 door sensor](dragino-lds02-door-sensor.md) · [Dragino LWL02 water leak sensor](dragino-lwl02-water-leak-sensor.md) · [Dragino LHT52 temperature and humidity sensor](dragino-lht52-temperature-humidity-sensor.md) · [AIoT documentation overview](../aiot-wiki-home-page.md) · [OpenELAB Wiki home](../../)
