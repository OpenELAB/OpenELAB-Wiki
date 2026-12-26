---
description: >-
  Dragino LC04 guide: 8–28 V Class C 4-channel control cable, wire colour code
  (VIN, CTL1–CTL4, GND), FPort 2 CTL_flags payload, FPort 5 device status 0x26
  01, downlinks 0xB0 immediate control, 0xB1 tim
keywords:
  - Dragino LC04
  - LC04 control cable
  - LC04 LoRaWAN
  - LoRaWAN 4 channel controller
  - LC04 payload decoder
  - LC04 downlink commands
  - LC04 0xB0
  - LC04 0xB1
  - LC04 wiring
  - LC04 stack light
  - Dragino LC04 Class C
  - LC04 datalog
  - LC04 FPort 2
  - LC04 manual
  - LC04 setup guide
  - LC04 troubleshooting
---

# Dragino LC04 LoRaWAN 4-Channel Low-Voltage Control Cable: Wiring, Downlinks and Timed Outputs

{% hint style="info" %}
**The LC04 is a LoRaWAN 1.0.3 Class C controller built into a cable: 8–28 V DC in, four low-voltage outputs out at the same voltage, 200 mA per channel, switched by LoRaWAN downlink.** It is aimed at devices such as RGB stack lights: `0xB0` sets any combination of the four channels, `0xB1` adds a timed return or toggle, and every change is confirmed by an uplink on **FPort 2**. **It is Class C, so it listens almost continuously: plan the power supply and the downlink budget for a mains-powered controller, not a battery sensor.**
{% endhint %}

### What the Dragino LC04 is — and what it is not

The **Dragino LC04** is a LoRaWAN **Class C** control cable that "can control up to four channel low power". Dragino's summary is compact: it is "powered by 8 \~ 28v and delivery this power to four channel outputs", and "user can send commands to LC04 via LoRaWAN network to configure LC04's 4-channel outputs so to control external low voltage device such as RGB Stack Light".

**A controller in a sealed module.** The product photo shows a small potted in-line module with a flying-lead input cable (red and black for supply) and a moulded output cable that ends in a white multi-pin connector with a label. The wire-colour diagram in §2.3.2 maps the output leads: **red = VIN, blue = CTL4, yellow = CTL3, black = GND, green = CTL2, white = CTL1**.

**What it does.**

* **Four low-voltage outputs**, each switching the **input voltage** (8–28 V DC) to its lead, up to **200 mA per channel**.
* **LoRaWAN 1.0.3 Class C**, so the receiver is open almost all the time: a downlink can switch a channel within seconds, not at the next uplink.
* **Downlink control** of channel state (`0xB0`), timed control with a delay (`0xB1`), a global enable/disable (`0x06`) and a transmit-interval setting (`0x01`).
* **Confirmation uplinks** on **FPort 2** immediately after each state change, plus device status on **FPort 5** and a datalog on **FPort 3**.

**What it is not.**

* **Not a mains relay board.** 200 mA per channel is a signal-level output for small indicator devices (a 24 V stack light, a relay module, an opto-isolated input). It is not for motors, valves, heaters or mains loads.
* **Not a sensor.** There is no measurement channel and no battery; the only inputs are the downlink commands and the button.
* **Not AT-configurable in the field.** The feature list mentions "AT Commands to change parameters", but §3.1 lists only **LoRaWAN downlink** as a configuration method, and the per-command sections repeatedly say "There is no AT command" for the relay. Plan on downlinks.
* **Not a dimmer or PWM device.** Outputs are on or off; there is no documented brightness, flash pattern or scheduling engine beyond the `0xB1` delay.

### Order codes, band variants and packing data

The order code is **`LC04-XX`**, where `XX` is the factory LoRaWAN band. The order-information section lists eight: `AS923`, `AU915`, `EU433`, `EU868`, `KR920`, `US915`, `IN865`, `CN470`. The features list names the same set. Each band runs different firmware (§2.6), so a unit cannot be re-banded by a setting — it needs the matching firmware image through the OTA procedure.

|                    | Dragino packing data (§6)                                                        |
| ------------------ | -------------------------------------------------------------------------------- |
| In the box         | "LC04 LoRaWAN 4 Channel low voltage control cable" — the module with both cables |
| Package size / pcs | 195 × 50 × 30 mm                                                                 |
| Weight / pcs       | 95 g                                                                             |
| Order code pattern | `LC04-XX`                                                                        |
| Supply             | 8–28 V DC through the flying leads                                               |
| Outputs            | 4 × switched supply voltage, 200 mA each                                         |
| Protocol           | LoRaWAN 1.0.3, Class C, OTAA                                                     |

**Reading the packing list for procurement.** There is no DIN rail clip, no enclosure, no terminal block and no power supply in the box — only the cable assembly. For a cabinet installation you need to add a 24 V (or 12 V) supply, a terminal block or an RJ-style mating connector for the output, and a mounting method (the module is a potted in-line block designed to be tie-wrapped or clipped).

**The `-EU868` variant.** EU retailers list the EU868 build as `LC04-EU868`. If you are buying for the EU, that is the only variant you will find in the comparison file; the other bands are ordered directly or through a Dragino distributor.

**Documentation status.** The wiki page is shorter than the rest of the DLWS-005 family: it has no §1.5 "Button & LEDs" heading beyond the ACT table, no explicit mechanical drawing, and no dimension table for the module itself (only the package size). The payload and downlink sections are complete and are the parts that matter in commissioning.

### Specification summary: supply, outputs and Class C behaviour

**Supply and outputs.**

| Parameter               | Dragino figure (§1.3–1.4)                              | What to plan for                                                     |
| ----------------------- | ------------------------------------------------------ | -------------------------------------------------------------------- |
| Input voltage           | 8–28 V DC                                              | 12 V or 24 V is the natural choice; 24 V is typical for stack lights |
| Output voltage          | Same as input voltage                                  | No regulation: a 24 V supply puts 24 V on CTL1–CTL4                  |
| Max current per channel | 200 mA                                                 | 4 channels at full load = 800 mA plus the module's own draw          |
| Outputs                 | 4 (CTL1–CTL4)                                          | Each is a switched supply, not a dry contact                         |
| Protocol                | LoRaWAN 1.0.3, Class C, OTAA                           | Downlink-driven; no uplink schedule required                         |
| Bands                   | EU868, US915, AU915, AS923, IN865, KR920, EU433, CN470 | Firmware per band                                                    |

**Class C is the defining feature.** Class C end devices open a receive window almost immediately after each transmission and keep it open until the next uplink. In return for higher standby power (which is irrelevant here, because the LC04 is mains-powered) it gives the server a **downlink at any time**, rather than having to wait for the next uplink's RX window as a Class A sensor would. Practical consequences:

* **Commands act quickly.** A stack-light change sent from a dashboard is delivered in the next downlink opportunity, typically within a second or two of reaching the network server.
* **The gateway must be reachable at the moment you send.** There is no "store the downlink until the device wakes" behaviour to rely on; the payload is delivered per the network server's Class C scheduling.
* **The network server must know the device is Class C.** In TTN v3 the end-device settings (Network layer → Class C) must be selected at registration. A device registered as Class A will be given a long receive delay and commands will feel slow or time out.
* **Downlink airtime is shared.** On EU868 the downlink uses the 869.525 MHz, 10 % duty-cycle band, so a large multi-channel command set at short intervals can run into duty-cycle limits.

**Power budgeting for the cabinet.** Add the four channel currents (max 800 mA) to the LC04's own idle draw (not published) and size the 24 V supply with at least 50 % headroom. If the outputs drive a 24 V RGB stack light, each light segment is typically 20–80 mA, well inside the 200 mA limit.

### Wiring, wire colours and the output connector

![LC04 wiring diagram showing VIN, CTL1 to CTL4, GND and the optocoupler input, with the cable wire colours red, blue, yellow, black, green and white](https://wiki.dragino.com/assets/images/1774942273335-987-74f60d9ed4d0ecce9cb102b0d01d0df6.png)

_Figure 1 — The LC04 wire-colour diagram: red VIN, blue CTL4, yellow CTL3, black GND, green CTL2, white CTL1 (official documentation)._

**The colour code, as drawn in §2.3.2:**

| Wire colour | Signal | Function                   |
| ----------- | ------ | -------------------------- |
| Red         | VIN    | Supply positive, 8–28 V DC |
| Black       | GND    | Supply / load common       |
| White       | CTL1   | Channel 1 switched output  |
| Green       | CTL2   | Channel 2 switched output  |
| Yellow      | CTL3   | Channel 3 switched output  |
| Blue        | CTL4   | Channel 4 switched output  |

The input side of the product photo shows **red and black** leads: the 8–28 V supply. The output side has the six-colour cable: red (VIN, the supply passed through to the load), black (GND) and the four channel leads. **The load is wired between a channel lead and GND** — with red available at the connector so an RGB stack light can be powered from the same cable without a separate supply run.

**Wiring checks before power-on.**

1. **Check the polarity** on the input red/black leads against the label on the module.
2. **Confirm the supply voltage** is inside 8–28 V DC. 24 V is the common choice for stack lights; 12 V works for 12 V indicators.
3. **Confirm the load current** per channel is below 200 mA. Measure an LED stack light segment or read its datasheet; do not assume.
4. **Insulate unused channel leads** individually. They are driven outputs and may be live when a command turns them on.
5. **Check the output connector mating** — the product photo shows a white multi-pin plug on the cable end; you need the matching socket and a pin-out confirmation from the distributor, because §2.3.2 documents colours, not a connector pin numbering.
6. **Fit the option of a fuse** in the VIN feed: the module has no documented over-current protection on the outputs.

**The diagram's "Optocoupler" note.** The drawing shows a block labelled "Optocoupler" with an "INT" node; the LC04 documentation does not explain it beyond the drawing (the same graphic style is reused from Dragino's other control products). Do not infer a digital input from it: §1.1 and §1.3 describe four outputs only, with no input channel.

### The ACT button, LED behaviour and the five-press channel test

The LC04 has one **ACT** button and one LED. §1.5:

| Action                | What happens                                                                                                                      | LED             |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Press 1–3 s           | Test uplink: if the device is joined, it sends an uplink packet                                                                   | Blue blink once |
| Press more than 3 s   | Restart: the device resets and reboots                                                                                            | —               |
| Press 5 times quickly | Channel test: "Activate the four DO channels in sequence once, with a 1-second interval between each, and then turn them all off" | —               |

**The five-press test is the installer's best friend.** Before a LoRaWAN network is even involved, it exercises each output in turn (CTL1, then CTL2, CTL3, CTL4, one second apart, then all off). Wire the stack light, power the supply, press five times, and you have proved the output wiring and the load without touching a gateway. If only two of the four segments light, the problem is on the output side, not in the radio.

**What the LED tells you during activation.** §2.2 Step 3: "Press the reset button once to activate the LC04. Red led will fast blink 5 times, device will enter bootloader mode for 5 seconds. And then start to JOIN LoRaWAN network. Red led will solidly turn on for 5 seconds after joined in network." Note that the LC04 uses a **red** LED for activation, where other Dragino DLWS-005 nodes use green; do not interpret red as a fault.

**"Reset button" and "ACT button".** The manual calls the same control "ACT" in §1.5 and "reset button" in §2.2. Both refer to the single button on the module. The difference is the press length: a short press (1–3 s) tests the uplink if joined; a press of more than 3 s restarts; the activation sequence in §2.2 comes from the button being pressed after the device is powered on for the first time.

**After a restart.** A reboot does not erase the OTAA registration; the device rejoins with its stored keys. If you change the band firmware, or if join attempts continue to fail after a move, perform the activate sequence again (press, watch for the 5 fast red blinks, wait for the solid red 5 s).

**A quick diagnostic habit:** if the button produces a blue blink, the device is joined and its radio is working; if the five-press test runs the channels, the output hardware is working. With those two established, any remaining problem is in the downlink path.

### Joining LoRaWAN with OTAA on TTN v3

§2.1–2.2: "The LC04 is configured as LoRaWAN OTAA Class C mode by default. It has OTAA keys to join LoRaWAN network. To connect a local LoRaWAN network, you need to input the OTAA keys in the LoRaWAN IoT server and press the button to activate the LC04." Each unit "is pre-load with a set of unique keys".

![LC04 registration key sticker showing DevEUI, AppEUI, AppKey, serial number and QR code](https://wiki.dragino.com/assets/images/image-20230426084152-1-2d08515ad171ffeaa78fda6161717b08.png)

_Figure 2 — The registration sticker on the LC04 cable: DevEUI, AppEUI, AppKey and serial number, with the QR code (official documentation, keys masked in the original)._

**Walk-through (TTN v3):**

1. In the TTN console create the **application** for the LC04 (§2.2 screenshots IMG4–5 show the Applications list and the Create application button).
2. **Add end device** → enter the end-device specifics manually.
3. **LoRaWAN version: 1.0.3**; regional parameters 1.0.3 rev A; frequency plan matching the `-XX` suffix.
4. **Paste DevEUI and AppKey** from the sticker. The AppEUI/JoinEUI field is typically the Dragino default for this family; the sticker in the manual shows an AppEUI value.
5. **Set the device class to Class C** in the end-device network settings.
6. **Give it a platform ID / description** so you can find it later.
7. **Activate the LC04**: press the button once — red LED fast blink 5×, a 5-second bootloader window, then the OTAA join. A **solid red LED for 5 seconds** means the join succeeded.
8. **Watch Live data** for the first uplink (the device sends sensor data on FPort 2 after joining, and you can trigger an uplink with a 1–3 s press, blue blink).

**Class C registration matters.** If the device is registered as Class A, the network server will only schedule downlinks in the RX slots after an uplink. The LC04 is actually listening all the time, so a command sent "now" should arrive almost immediately; if TTN shows a "class A" scheduling delay, check the device class setting first.

**Sub-band check.** US915 and AU915 units use a sub-band (0–8) and CN470 uses 0x0B–0x0C; the frequency plan in the network server must match. The status uplink on FPort 5 reports the sub-band the device is actually on (§2.3.1).

### Uplink FPort 2: the three-byte channel-state payload

After every state change the LC04 reports the new output state. Dragino documents the sensor-data uplink on **FPort 2** as three bytes:

| Byte | Size | Field              | Meaning                                                                                                                 |
| ---- | ---- | ------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| 0    | 1    | Meaningless        | Reserved / filler; not defined in the manual                                                                            |
| 1    | 1    | `CTL_flags`        | Bitmap of the four channels: 0x01 CTL1, 0x02 CTL2, 0x04 CTL3, 0x08 CTL4                                                 |
| 2    | 1    | `exit_flag_status` | Validity flags for associated signals; documented only as "di1\_status is valid: 0x01" and "exit\_temp1 is valid: 0x10" |

**`CTL_flags` examples from the manual:**

| Binary | Hex    | Channels open |
| ------ | ------ | ------------- |
| 0000   | `0x00` | None          |
| 0001   | `0x01` | CTL1          |
| 0010   | `0x02` | CTL2          |
| 0100   | `0x04` | CTL3          |
| 1000   | `0x08` | CTL4          |

Because the four bits are independent, **CTL1 + CTL2 = `0x03`, CTL1 + CTL3 = `0x05`, CTL1–CTL4 all on = `0x0F`**. That is exactly the bitmap the 8-byte `0xB1` downlink uses (§3.3.6), which is a useful cross-check: after sending a `0xB1 ... 0x0F ...` command, the confirmation uplink's `CTL_flags` should show `0x0F` while the load is on (or the toggled state, depending on mode).

**`exit_flag_status`** is the weakest-documented byte on the page. The two examples (`0x01` = "di1\_status is valid", `0x10` = "exit\_temp1 is valid") do not correspond to anything the LC04 has — there is no digital input and no temperature sensor. It is a hold-over from a sibling product's payload. In a decoder, the safe interpretation is: treat it as a flags byte, log it, and do not derive behaviour from it until Dragino clarifies. In most deployments the useful content is the **second byte**.

**What triggers an FPort 2 uplink.** §3.3.5: after a `0xB0` command, "an uplink packet will be reported immediately after the change is completed". The same is stated for `0xB1`. And the ACT button 1–3 s press sends an uplink on demand. So FPort 2 is effectively a **state-confirmation channel**: it tells the server what the outputs are doing right now.

**Decoded view.** TTN's Live data with the official decoder shows the channel state in readable form; the manual's screenshot below shows the decoded record with the channel fields and the raw hex alongside.

![Dragino LC04 decoded uplink on The Things Network](https://wiki.dragino.com/assets/images/1774920805582-701-4bcbfdd8a4e9a21dc7a5a9de699e659e.png)

_Figure 3. TTN Live data after decoding an LC04 FPort 2 uplink (Dragino manual §2.4)._

### Worked examples of the FPort 2 payload and a decoder sketch

Dragino's own screenshot of a live uplink shows the three-byte record. Walking two examples:

**Example A — CTL1 on.** Payload `00 01 00`:

* Byte 0 `0x00` — filler.
* Byte 1 `0x01` → CTL1 open, CTL2–4 closed.
* Byte 2 `0x00` — no validity flags set.

**Example B — CTL2 and CTL4 on.** Payload `00 0A 00`: `0x0A` = `0000 1010` → bit 1 (CTL2) and bit 3 (CTL4).

**Example C — all off after a timed pulse.** `00 00 00`.

**A decoder you can paste into TTN's Custom JavaScript formatter:**

```js
function decodeUplink(input) {
  const b = input.bytes;
  const f = b[1];
  return {
    data: {
      ctl1: !!(f & 0x01),
      ctl2: !!(f & 0x02),
      ctl3: !!(f & 0x04),
      ctl4: !!(f & 0x08),
      ctlFlags: f,
      exitFlagStatus: b[2]
    },
    warnings: [],
    errors: []
  };
}
```

**Handling the FPort.** Branch on `input.fPort`: FPort 2 is this three-byte state record; FPort 5 is the eight-byte status (§2.3.1); FPort 3 is a datalog record (timestamped, §2.5.4). A shared decoder that assumes FPort 2 for all uplinks will produce nonsense on the other two.

**What a "state confirmation" gives you in operations.** Every commanded change is acknowledged by a real uplink, so a dashboard can show **commanded state** and **reported state** separately. If you send `B0 01 00 00 00` (CTL1 open) and the next FPort 2 uplink shows `CTL_flags = 0x00`, the command either was not delivered or the output could not switch — that is the single most useful diagnostic on the whole device.

**The "meaningless" first byte.** It is `0x00` in every example. Do not reject a payload because of it, and do not rely on it being 0x00 in future firmware.

### Device status on FPort 5 and the 0x26 01 downlink

Sending the two-byte downlink **`0x26 01`** asks the LC04 to report its configuration; it answers on **FPort 5** with seven bytes:

| Bytes | Field            | Notes                                                 |
| ----- | ---------------- | ----------------------------------------------------- |
| 1     | Sensor model     | **`0x46` for the LC04**                               |
| 2     | Firmware version | **`0x0110` = v1.1.0** on the documented example       |
| 1     | Frequency band   | See the band table                                    |
| 1     | Sub-band         | AU915/US915: 0x00–0x08; CN470: 0x0B–0x0C; others 0x00 |

There is **no battery field** — the LC04 is mains-powered, so the eight-byte pattern used by battery nodes is seven bytes here.

**Band byte values:** `0x01` EU868, `0x02` US915, `0x03` IN865, `0x04` AU915, `0x05` KZ865, `0x06` RU864, `0x07` AS923, `0x08` AS923-1, `0x09` AS923-2, `0x0A` AS923-3, `0x0B` CN470, `0x0C` EU433, `0x0D` KR920, `0x0E` MA869.

**Why to send it during commissioning.** The status reply proves three things at once: that a **downlink reaches the device** (the most fragile part of a Class C install), that the **band and sub-band** match what you think you ordered, and which **firmware** is on the unit — useful when a later batch arrives and you want to know whether it is on the same release. The TTN Live data screenshot in §2.3.1 shows exactly this exchange with the model, version, band and sub-band decoded.

**Order of operations for a first test.** Register → join (red LED solid 5 s) → send `26 01` → read FPort 5. Once you see the FPort 5 reply, you know downlinks work; only then send a real `B0` command to a stack light, so you are not debugging two unknowns at once.

**If FPort 5 never arrives.** Check that the network server is treating the device as Class C (a Class A server will still deliver it, but only after the next uplink); check the downlink is sent on a port the server will forward (TTN "Application" downlinks use FPort 1 by default, but Dragino's DLWS-005 expects the command payload on the same port the device listens on — see the server notes in §3.1); and check the payload is two bytes, not ASCII.

### Downlink control 0xB0: switch any combination of the four channels

`0xB0` is the immediate control command: five bytes, one per channel.

**Format: `0xB0 aa bb cc dd`**

| Byte     | Channel      | Value                                              |
| -------- | ------------ | -------------------------------------------------- |
| 0        | Command type | `0xB0`                                             |
| 1 (`aa`) | CTL1         | `0x01` = open, `0x00` = close, other = no response |
| 2 (`bb`) | CTL2         | same                                               |
| 3 (`cc`) | CTL3         | same                                               |
| 4 (`dd`) | CTL4         | same                                               |

"This function is to control CTL closing or opening, and an uplink packet will be reported immediately after the change is completed."

**Documented examples:**

| Downlink         | Effect                                                                                       |
| ---------------- | -------------------------------------------------------------------------------------------- |
| `B0 01 01 01 01` | All four channels open                                                                       |
| `B0 00 00 00 00` | All four channels close                                                                      |
| `B0 01 01 02 02` | CTL1 and CTL2 open; CTL3 and CTL4 do not respond (the value `0x02` is outside the 00/01 set) |
| `B0 01 00 00 00` | CTL1 open, CTL2–4 closed (derived from the format)                                           |
| `B0 00 00 00 01` | CTL4 open, CTL1–3 closed (derived)                                                           |

**Read "do not respond" carefully.** `0x02` in a channel position does not mean "leave the channel alone" in the sense of preserving state; it means **the device ignores the command** for that channel. Dragino's phrasing is "other values do not respond". If you want to change one channel without disturbing the others, the manual's own `B0 01 01 02 02` example shows the mechanism: put the current state (0x00/0x01) in the channels you want to hold and `0x02` in the ones you do not want to touch. **But** you must know the current state, which is why FPort 2 confirmations matter. A safer alternative is to send a full-state command every time: read the last reported state, modify the bit you want, and send all four values. That is idempotent and avoids the "0x02 means don't touch" ambiguity entirely.

**Turning a stack light's colours.** An RGB stack light wired with CTL1 = red, CTL2 = green, CTL3 = blue, CTL4 = buzzer gives the familiar states through this one command: `B0 01 00 01 00` = red + blue (purple), `B0 00 01 00 00` = green only, `B0 00 00 00 01` = buzzer only, `B0 00 00 00 00` = all off. Wire the common of the stack light to GND and its colour leads to the CTL leads, with VIN available for the lamp supply.

### Simple commands: 0x06 enable, 0x01 interval, 0x07 datalog, 0x08 clear flash

The LC04's shorter downlinks are inherited from the DLWS-005 command set. Each is a single command byte plus, where needed, one parameter byte.

| Downlink      | Command                                            | Use                                            |
| ------------- | -------------------------------------------------- | ---------------------------------------------- |
| `06 01`       | Relay (outputs) enabled                            | Normal operating mode                          |
| `06 00`       | Relay (outputs) disabled                           | Blocks the outputs without changing the wiring |
| `01 00 00 1E` | Set transmit interval = 0x00001E = 30 s            | Faster status/confirmation cadence             |
| `01 00 00 3C` | Set transmit interval = 60 s                       | Dragino's second example                       |
| `07 01`       | Enable automatic None-ACK message resend (datalog) | Store-and-forward behaviour on                 |
| `08 01`       | Clear all saved data in flash                      | Wipe the datalog                               |
| `26 01`       | Get device status → FPort 5                        | Identity check                                 |
| `28 01`       | Automatic time synchronisation enabled             | DeviceTimeReq/Ans on join                      |
| `28 00`       | Automatic time synchronisation disabled            | —                                              |

**About `0x06`.** The LC04 has no relay; the manual's wording is copied from the relay controllers, and "Relay Enabled" means the four outputs are permitted to switch. §3.3.4: `0x06 01` = "Relay Enabled", `0x06 00` = "Relay Disable". If a `B0` command produces an FPort 2 uplink but the load never energises, check that `06 00` was not sent earlier.

**About `0x01`.** §3.3.1: there is "no AT command to set TDC time", but the downlink works: command code `0x01` followed by a **3-byte** time value in seconds. `0100001E` → 30 s; `0100003C` → 60 s. The default is not given explicitly on the LC04 page; the DLWS-005 family default is generally long (minutes), so set it deliberately if you rely on periodic uplinks.

**About `0x07`.** §2.5.1: "With the platform downlink 07 01, turn on the device to send None-ACK message function automatically." This is the switch that enables the store-and-forward behaviour described in the datalog section below. `0x07 00` is not documented but follows from the pattern; test before relying on it.

**About `0x08`.** §3.3.3: "Clear all saved data in flash", `0x08 01`. Use it after retrieving a backlog or when moving a unit to a new site, so old records do not replay.

### Timed control with 0xB1: the 7-byte and 8-byte formats

`0xB1` is the timed control command: it sets a channel (or several) to a state **now** and either returns it to its previous state or flips it after a delay, "and an uplink packet will be reported immediately after the state change". It has two encodings.

**A. 7-byte format — one CTL at a time**

| Byte | Description                                                                    |
| ---- | ------------------------------------------------------------------------------ |
| 0    | `0xB1` (relay control with delay)                                              |
| 1    | Mode: `0x00` = flip after delay; `0x01` = return to original state after delay |
| 2    | CTL number: 1–4                                                                |
| 3    | State: `0x00` = open, `0x01` = close, other = no response                      |
| 4–6  | Delay in **seconds**, 24-bit big-endian (MSB first)                            |

**B. 8-byte format — several CTLs at once**

| Byte | Description                                                                                |
| ---- | ------------------------------------------------------------------------------------------ |
| 0    | `0xB1`                                                                                     |
| 1    | Mode: `0x00` flip, `0x01` return to original                                               |
| 2    | `0x00` — fixed value marking multi-CTL control                                             |
| 3    | **CTL bitmap**: bit0 = CTL1, bit1 = CTL2, bit2 = CTL3, bit3 = CTL4 (1 = control, 0 = skip) |
| 4    | State: `0x00` = open all selected, `0x01` = close all selected                             |
| 5–7  | Delay in seconds, 24-bit big-endian                                                        |

**Bitmap reference:** `0x01` CTL1 only; `0x02` CTL2 only; `0x03` CTL1 + CTL2; `0x0F` all four. Any combination works by summing bits — `0x05` = CTL1 + CTL3, `0x0A` = CTL2 + CTL4, and so on.

**Which format to use.** The 8-byte format is the one to standardise on: it addresses all four channels in one downlink, uses the same bitmap as the FPort 2 `CTL_flags` byte, and makes multi-channel pulses (a buzzer plus a red lamp for one second) a single command. Use the 7-byte format only when your tooling finds it easier to address one channel by number.

**About "open" and "close".** The manual's terminology comes from relay products: `0x00` = open and `0x01` = close. With a stack light wired between a CTL lead and GND, one of those states is "lamp on" and the other "lamp off". Determine which by sending `B0 01 00 00 00` and watching the light: whichever state lights it, use that polarity consistently in your commands. The FPort 2 `CTL_flags` byte uses the same convention — a set bit means the channel is in the "open" state.

### Worked 0xB1 examples, and a note on the manual's inconsistent labels

Dragino's six examples, as printed in §3.3.6:

| Downlink                  | Bytes explained                                    | Intended effect                                        |
| ------------------------- | -------------------------------------------------- | ------------------------------------------------------ |
| `B1 01 01 00 00 00 02`    | mode 01 (return), CTL1, state 00 (open), delay 2 s | CTL1 opens for 2 s, then returns to its original state |
| `B1 00 04 01 00 00 02`    | mode 00 (flip), CTL4, state 01, delay 2 s          | CTL4 flips state, then flips back after 2 s            |
| `B1 01 00 0F 00 00 00 02` | return, bitmap 0x0F (all), state 00, 2 s           | all four CTLs open for 2 s, then return                |
| `B1 00 00 0F 01 00 00 02` | flip, bitmap 0x0F, state 01, 2 s                   | all four CTLs toggle for 2 s, then toggle back         |
| `B1 01 00 03 00 00 00 02` | return, bitmap 0x03 (CTL1+2), state 00, 2 s        | CTL1 and CTL2 open for 2 s, then return                |
| `B1 00 00 03 01 00 00 02` | flip, bitmap 0x03, state 01, 2 s                   | CTL1 and CTL2 toggle for 2 s, then toggle back         |

**The label inconsistencies to ignore.** In the prose beside the examples the manual mixes up CTL numbers ("Control DO3 to Flip" beside a byte that encodes CTL4; "CTL2 will change state" in the explanation), and it calls the channels "relays" and "DO" interchangeably. The **bytes are unambiguous**; the table above decodes them from the byte definitions. When the prose and the bytes disagree, follow the bytes.

**A 24-bit delay field.** Bytes 4–6 (7-byte format) or 5–7 (8-byte format) are three bytes of seconds, MSB first: `00 00 02` = 2 s, `00 00 3C` = 60 s, `00 01 00` = 256 s, and the maximum is 16 777 215 s (about 194 days — not a realistic setting). There is no documented sub-second delay, so this feature is for **pulses from one second upward**, not for millisecond timing.

**What "flip" does when the current state is unknown.** Mode `0x00` toggles whatever the channel is doing; if you have lost track of the state, the result is unpredictable. Mode `0x01` ("return to original state") is the safer choice for a momentary action: it sets the state you specify for the delay and then restores what was there before, so the steady-state output is unchanged even if you do not know what it was.

**Confirmation uplinks.** Each example states that "an uplink packet will be reported immediately after the state change". With a 2-second pulse, the confirmation appears when the pulse starts; after the return, another FPort 2 uplink reports the restored state. Two uplinks per pulse is a useful audit trail.

### Datalog: store-and-forward and the FPort 3 retrieval record

The LC04 keeps a datalog "to ensure IoT Server can get all sampling data from Sensor even if the LoRaWAN network is down. For each sampling, LC04 will store the reading for future retrieving purposes." For a controller, the practical meaning is that **every state change is logged with a timestamp** and can be retrieved later.

**How the replay works (§2.5.1).**

* With `07 01` sent, the device turns on "send None-ACK message function automatically".
* It waits for an ACK for every uplink; when the LoRaWAN network is down it marks the record as non-ACK and stores it.
* After the network returns it sends all stored messages at **10-second intervals**.
* It sends in confirmed mode but "won't resend the packet if it doesn't get ACK, it will only mark it as a NONE-ACK message"; the next ACK it receives is taken as proof the network is back, and the backlog is replayed.

**The retrieval record (§2.5.4, FPort 3)** is **8 bytes per entry**:

| Bytes | Field          | Notes                                                                  |
| ----- | -------------- | ---------------------------------------------------------------------- |
| 4     | Unix timestamp | Seconds, big-endian                                                    |
| 1     | Event          | e.g. `0x04` = `RELAY_ACK_EVENT`                                        |
| 1     | Plugstatus     | e.g. `0x00` = PULL\_OUT                                                |
| 1     | Relaystatus    | e.g. `0x00` = relay closed                                             |
| 1     | DatalogReply   | `0x40` = polled data; bit 1 set also means "this is a reply to a poll" |

**How many entries per uplink.** Each entry is 8 bytes, and the device fills the payload according to the current data rate. In US915: **DR0 → 1 entry (11 bytes max), DR1 → 4 entries (44 bytes), DR2 → 11 entries, DR3 → 22 entries**. On EU868 the payload budget is larger, so more entries travel per record at the higher data rates. If there is no data in the requested window the device "will uplink 8 bytes of 0".

**Enabling the clock.** Datalog entries are timestamped, so the device needs the time: send `28 01` to enable synchronisation, and the node will issue `DeviceTimeReq` after joining. If the network server does not support the LoRaWAN 1.0.3 MAC command (TTN v3 v2 does not; ChirpStack, TTN v3 and LORIOT do), the request packet may be dropped — see the flag in the references section.

### Datalog polling worked example, time sync and the 0x30/0x31 commands

**The poll command `0x31`:**

| Bytes | Field           | Notes                 |
| ----- | --------------- | --------------------- |
| 1     | `0x31`          | Poll command          |
| 4     | Start timestamp | Unix time, big-endian |
| 4     | End timestamp   | Unix time, big-endian |
| 1     | Uplink interval | Seconds, range 5–255  |

**Manual example:** `31 68 1D 45 80 68 1D 6F B0 05` — poll from `0x681D4580` = 2025-05-09 08:00:00 to `0x681D6FB0` = 2025-05-09 11:00:00, one record every 5 s.

**Worked response** (the payload printed beside the example):

```
68 1D 5C 51 | 04 | 00 | 00 | 40    68 1D 6A 61 | 03 | 00 | 00 | 40
```

| Entry | Timestamp     | Decode                           | Event                                  | Plugstatus       | Relaystatus         | DatalogReply       |
| ----- | ------------- | -------------------------------- | -------------------------------------- | ---------------- | ------------------- | ------------------ |
| 1     | `68 1D 5C 51` | 1746754641 → 2025-05-09 09:37:00 | `0x04` RELAY\_ACK\_EVENT               | `0x00` PULL\_OUT | `0x00` relay closed | `0x40` polled data |
| 2     | `68 1D 6A 61` | 1746754145 → 2025-05-09 09:29:05 | `0x03` (event not named in the manual) | `0x00`           | `0x00`              | `0x40` polled data |

Note that the two entries are **not in chronological order** (09:37 then 09:29) — decode each timestamp independently and sort in the server rather than assuming the first entry is the oldest.

**Setting the clock directly — `0x30`.** §2.5.2: "we can use downlink `3060137afd00` to set the current time 2021 – Jan – 29 Friday 03:03:25". Format: `0x30` + 4-byte Unix timestamp (`0x60137AFD` = 1611885205 → 2021-01-29 03:13:25 UTC; the manual's stated 03:03:25 is slightly off, a reminder to verify with epochconverter.com). Use this to seed a clock on a network that cannot answer `DeviceTimeReq`.

**Time synchronisation — `0x28`.** §2.5.3: `28 01` enables automatic synchronisation (the node sends `DeviceTimeReq` after joining; `28 00` disables). §3.3.7 describes the same command byte differently: "0x28 01 // Synchronize once a day", "0x28 03 // Synchronize once every three days", with the text "default is 10 days, Unit: days". These two descriptions of `0x28` conflict — one reads the parameter as an enable flag, the other as an interval in days. **You can tell them apart by the join log:** with `28 01` in the enable interpretation, the node sends a `DeviceTimeReq` immediately after joining; in the days interpretation, 1 day equals the default behaviour. Both interpretations agree that `28 03` means "every three days" under the interval reading.

### Frequency plans, firmware bands and OTA updates

**Bands.** §2.6: "The LC04 uses OTAA mode and below frequency plans by default. Each frequency band use different firmware, user update the firmware to the corresponding band for their country." The order codes cover EU868, US915, AU915, AS923, IN865, KR920, EU433 and CN470.

**Changing band.** Because the band is in firmware, changing region means an OTA update, not an AT command. The OTA procedure is the standard Dragino one ("Firmware OTA Update for LoRaWAN End Node"), and works because the LC04 is **Class C and mains-powered** — there is no battery to exhaust during the transfer. That makes the LC04 one of the easiest Dragino devices to update over the air.

**The firmware link is empty on the page.** §2.7 "Firmware Change Log" consists of the heading "\*\* Firmware download link" with no URL and no changelog text in the page as fetched on 26 December 2026. The OTA section (§4) repeats "Firmware and changelog can be downloaded from : Firmware download link". To get the current firmware, use Dragino's firmware download page (linked from the wiki navigation) or ask support for the file matching your band.

**What OTA can and cannot do.** §4 lists three reasons: "Change Frequency band / region", "Update with new features", "Fix bugs". It cannot change the hardware: an EU868 unit remains an 868 MHz radio; the band change works because the same radio covers the regional frequency ranges (862–1020 MHz for the family). Do not buy a US915 unit expecting to convert it to EU868 unless Dragino confirms the RF front end matches.

**A caution on Class C during OTA.** Class C devices listen continuously, which is ideal for the multicast/unicast OTA transfer; but it also means the network server must be able to deliver a long series of downlinks. Check that your gateway's downlink duty cycle and the network server's downlink queue can sustain the transfer. Dragino's OTA guide covers the timing.

**Firmware version on the status uplink.** FPort 5 reports `0x0110` = v1.1.0 in the manual example. Record it at commissioning and after any OTA; if a unit reports a different value after an update, the transfer may have failed or partially applied.

**No frequency plan tables on the LC04 page.** The page points to Dragino's "Frequency Band" page for channel plans. For EU868 the standard Dragino 8-channel plan plus RX2 869.525 MHz at DR0 applies; US915/AU915 sub-bands are selected by the sub-band byte reported on FPort 5.

### Payload decoder setup in TTN and field naming

Dragino does not inline the LC04 decoder in the manual; §2.4 says: "In TTN, use can add a custom payload so it shows friendly reading. In the page Applications --> Payload Formats --> Custom --> decoder to add the decoder from: Dragino end node decoder" (a link to the GitHub org/repo page).

**Where to get it.** The Dragino end-node decoder repository on GitHub (`dragino/dragino-end-node-decoder`) holds one folder per product; the LC04's decoder should be in the folder matching the product name. Check the file's `decodeUplink`/`Decoder` function against the three-byte FPort 2 payload and the seven-byte FPort 5 status before relying on its field names.

**Setup steps in TTN v3:**

1. Application → End devices → LC04 → **Payload formatters**.
2. Formatter type: **Custom JavaScript**.
3. Paste the decoder, save.
4. Trigger an FPort 2 uplink (send a `B0` command or press the button 1–3 s) and confirm the decoded object in **Live data**.
5. Send `26 01` and confirm the FPort 5 record decodes to model `0x46`, firmware `v1.1.0`, band and sub-band.

**The minimum decoder** is the one in the worked-example section: it reads byte 1 as the CTL bitmap and byte 2 as the exit flags. Whatever the official decoder calls the fields, the semantics are:

| Raw                | Meaning                         |
| ------------------ | ------------------------------- |
| `CTL_flags` bit 0  | CTL1 / white lead               |
| bit 1              | CTL2 / green lead               |
| bit 2              | CTL3 / yellow lead              |
| bit 3              | CTL4 / blue lead                |
| `exit_flag_status` | Validity flags; treat as opaque |

**On the exit flags.** As noted in the payload section, the two documented flags (`di1_status is valid`, `exit_temp1 is valid`) name signals the LC04 does not have. A decoder should pass the byte through without inventing a meaning, and a dashboard should not show "temperature valid" for a controller with no temperature sensor.

**FPort routing.** FPort 2 = channel state; FPort 5 = device status; FPort 3 = datalog records. Add a branch for FPort 3 that reads the 4-byte timestamp and then the 4-byte event block per entry, repeating at 8-byte steps until the payload ends.

### Retailer listing versus the official manual

The workbook records one EU listing for the LC04 (prices as of **18 December 2026**):

| Retailer | SKU          | Price excl. VAT |
| -------- | ------------ | --------------- |
| EXP-Tech | `LC04-EU868` | **€27.50**      |

IoT-Shop and Antratek do not list the LC04. The workbook note is "Single listing / match not confirmed".

**What the price covers.** At €27.50 this is one of the cheapest LoRaWAN controllers on the list — but the packing list is one item: the control cable. Budget for:

* a **24 V DC (or 12 V) supply** sized for 4 × 200 mA plus headroom;
* the **mating connector** for the white output plug (not included, and the pin-out is not documented in the manual);
* a **stack light or relay module** whose per-channel current stays under 200 mA;
* **mounting** — the module is a potted in-line block with no mounting ears in the product photo; cable ties or an adhesive clip.

**Compatibility checks before ordering.**

* **Voltage.** Output voltage equals input voltage. A 24 V stack light needs a 24 V supply; a 12 V light needs 12 V. Supplying 28 V to a 24 V stack light is inside the LC04's input range but outside the light's.
* **Current.** A 24 V RGB stack light with a bright buzzer can draw more than 200 mA on the buzzer channel; check the datasheet.
* **Class C at the network server.** Confirm your LoRaWAN server supports Class C (TTN v3, ChirpStack, LORIOT all do). Class C uses more gateway downlink capacity than Class A.
* **Band.** The EXP-Tech SKU is EU868; other bands are ordered from Dragino or another distributor.

**Price sanity.** Compared with a 4-channel LoRaWAN relay board, the LC04 is cheap because it has no relays, no enclosure and no terminals — you are paying for a Class C radio and four switched low-voltage outputs in a sealed cable. If you need dry contacts for a PLC input, a relay-based controller is the right product instead.

### Commissioning checklist and acceptance testing

A repeatable first-article sequence from the manual's documented behaviour. Nothing here was run on hardware for this article.

**Wiring (power off).**

1. Confirm the input leads: red = VIN (8–28 V DC), black = GND.
2. Wire the load between the channel leads and GND per §2.3.2 colour code (white CTL1, green CTL2, yellow CTL3, blue CTL4).
3. Check each channel's load current is ≤ 200 mA and the supply is rated for the total.
4. Confirm the output connector pin-out with the distributor, or buzz it out against the colour code.

**Power and local test.**

5. Apply 8–28 V DC. Confirm the module draws current and does not heat.
6. **Press ACT five times quickly** — the four channels should activate in sequence, 1 s apart, then all off. This proves the outputs before any network is involved.
7. Press ACT 1–3 s — blue LED blinks once if the device is already joined.

**Network and join.**

8. Register the device in TTN: LoRaWAN 1.0.3, matching frequency plan, **device class Class C**, DevEUI/AppKey from the sticker.
9. Activate: press the button once — red fast blink 5×, 5 s bootloader, then join; solid red for 5 s = joined.
10. Confirm an uplink in Live data.

**Downlink and confirmation.**

11. Send `26 01`; confirm the FPort 5 status: model `0x46`, firmware `0x0110` (v1.1.0), band and sub-band as ordered.
12. Send `B0 01 00 00 00`; confirm the load switches and an FPort 2 uplink reports `CTL_flags = 0x01`.
13. Send `B0 00 00 00 00`; confirm the load drops and the FPort 2 uplink reports `0x00`.
14. Send `B1 01 00 01 00 00 00 02` (return mode, bitmap CTL1, state 00, 2 s) and confirm the 2-second pulse and two FPort 2 confirmations.
15. If the outputs do not switch although FPort 2 confirms: send `06 01` (enable) and re-test.

**Acceptance criteria:**

| Check              | Pass criterion                                                           |
| ------------------ | ------------------------------------------------------------------------ |
| Five-press test    | All four channels sequence and turn off                                  |
| Join               | Solid red LED 5 s after activation                                       |
| Status             | FPort 5: model 0x46, band/sub-band as ordered                            |
| On/off command     | Both the load and the FPort 2 bitmap change within seconds               |
| Timed command      | Pulse duration matches the `0xB1` delay field                            |
| Datalog (optional) | `07 01` sent; a forced reboot still shows stored records after reconnect |

### Troubleshooting

| Symptom                                           | Likely cause                                                                                                                   | Fix                                                                                             |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| No LED on power-up                                | Supply polarity or voltage outside 8–28 V; blown fuse in feed                                                                  | Measure at the red/black leads; confirm 8–28 V DC; check polarity                               |
| Five-press test does not sequence channels        | Load open, lead colour mis-assigned, or output disabled with `06 00`                                                           | Check the colour code (white/green/yellow/blue); send `06 01`; swap a known lamp onto each lead |
| Device will not join                              | Wrong band firmware; keys mistyped; network server set to Class A; no gateway coverage                                         | Match the frequency plan to `-XX`; re-enter DevEUI/AppKey; set class C; check gateway logs      |
| Joined (solid red 5 s) but no uplinks appear      | Transmit interval long; Live data filter                                                                                       | Press ACT 1–3 s (blue blink) or send a `B0` command to force a confirmation uplink              |
| `26 01` downlink receives no FPort 5 reply        | Device registered as Class A (downlink queued for a later RX window); wrong FPort in the server console; payload sent as ASCII | Set the device class to Class C; send raw hex `2601` on the application downlink port           |
| `B0` command delivered but output does not switch | Outputs disabled (`06 00`); load above 200 mA; wiring open                                                                     | Send `06 01`; measure the channel lead to GND; check the load datasheet                         |
| Load switches but no FPort 2 confirmation         | Downlink arrived in the same second as an uplink; decoder hides FPort 2                                                        | Look at raw Live data for the 3-byte payload; wait for the next report                          |
| Timed pulse is the wrong length                   | Delay field misread (3 bytes, big-endian, seconds)                                                                             | Example: 2 s = `00 00 02`; 60 s = `00 00 3C`                                                    |
| Timed command flips instead of returning          | Mode byte `0x00` instead of `0x01` (or 7-byte vs 8-byte confusion)                                                             | Use mode `0x01` for return-to-original; use the 8-byte form for multiple CTLs                   |
| Records replay in an odd order                    | The device does not sort entries by time                                                                                       | Sort on the timestamp field in the server                                                       |
| After OTA the band is wrong                       | Wrong firmware image for the SKU; OTA aborted                                                                                  | Re-add the correct band firmware; verify FPort 5 band byte                                      |

### Downloads and technical documents

| Resource                            | Link                                                                                                                                         | Purpose                                                               |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| LC04 documentation page             | [wiki.dragino.com/docs/LoRaWAN-End-Node/smart-home-controls/lc04/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/smart-home-controls/lc04/) | Manual: wiring, payload, downlink formats, datalog                    |
| LC04 product page                   | [dragino.com — LC04](https://www.dragino.com/products/generic-end-node/item/387-lc04.html)                                                   | Datasheet, band list, product photos                                  |
| Dragino end-node decoder repository | [github.com/dragino/dragino-end-node-decoder](https://github.com/dragino/dragino-end-node-decoder)                                           | Official payload decoders (per-product folders)                       |
| AT commands / downlink reference    | [wiki.dragino.com — AT Commands](https://wiki.dragino.com/docs/LoRaWAN-End-Node/at-commands/)                                                | General DLWS-005 command set (`0x01`, `0x26`, `0x28`, `0x30`, `0x31`) |
| Dragino OTA firmware update guide   | [wiki.dragino.com — Firmware OTA Update](https://wiki.dragino.com/docs/LoRaWAN-End-Node/firmware-ota-update/)                                | Band change and firmware update procedure                             |
| Epoch converter                     | [epochconverter.com](https://www.epochconverter.com/)                                                                                        | Converting datalog and `0x30` Unix timestamps                         |
| Dragino support                     | [support@dragino.cc](mailto:support@dragino.cc)                                                                                              | Weekday support 09:00–18:00 GMT+8                                     |

**Not published on the page as reviewed (26 December 2026):** the LC04's own dimensions and weight (only the 195 × 50 × 30 mm package is given), the output connector part number and pin numbering, the firmware download URL and changelog (§2.7 is empty), the default transmit interval, and any mechanical drawing.

**Copy-paste checklist of the downlink bytes used in this guide:** `2601` (status), `B001000000` (CTL1 on), `B000000000` (all off), `06 01` (enable), `B101000100000002` (CTL1 return pulse 2 s), `B101000F00000002` (all return pulse 2 s), `0701` (datalog on), `0801` (clear flash), `0100001E` (30 s interval).

### Frequently asked questions

**What does "low voltage control cable" mean?** It is a cable-shaped LoRaWAN controller: the 8–28 V supply goes in on red/black, and the switched outputs come out on four colour-coded leads at the same voltage.

**What is the difference between `0xB0` and `0xB1`?** `0xB0` sets the channel states and leaves them there. `0xB1` sets a state and after a programmed delay either returns it to the previous state (mode `0x01`) or flips it (mode `0x00`).

**What is the difference between the 7-byte and 8-byte `0xB1` forms?** The 7-byte form addresses one CTL by number (1–4); the 8-byte form addresses several at once with a bitmap in byte 3. Use the 8-byte form for anything newer than a single channel.

**Why does my timed command flash twice?** A `B1` pulse produces a confirmation uplink at each state change: one when the pulse starts, one when the state returns. Two FPort 2 records is expected.

**What does the `0x02` in `B0 01 01 02 02` do?** It means "do not respond" for those channels — the device ignores the command for that channel. Send a full state with 00/01 for every channel when you know the current state.

**Is there an AT command interface?** The feature list says yes, but §3.1 lists only LoRaWAN downlink as a configuration method and the individual commands state there is no AT command for the relay. Plan on downlinks; if you need serial access, ask Dragino support.

**Can I use the LC04 as a digital input?** No. The "di1\_status" wording in the exit flags is carry-over text; the product has four outputs only.

### References and validation

**Sources read on 26 December 2026:** the Dragino documentation page `https://wiki.dragino.com/docs/LoRaWAN-End-Node/smart-home-controls/lc04/` (all sections: features, ACT button, payload, datalog, downlink commands, order and packing info) and the product page `https://www.dragino.com/products/generic-end-node/item/387-lc04.html`. Retail price: OpenELAB retailer comparison workbook, EXP-Tech column, as of 18 December 2026.

**What was checked here:** every downlink byte string in the tables was re-read against §3.3; the 7-byte and 8-byte `0xB1` layouts were verified byte by byte against the manual's own examples; the datalog record was decoded field by field; Unix timestamps were converted.

**Conflicts and gaps in the official manual, flagged for the reader:**

1. **"LVS04-L" in the ACT table.** The button table refers to "LVS04-L" instead of LC04 — copied from a sibling product. Interpret as LC04.
2. **AT commands claimed but not specified.** The feature list says "AT Commands to change parameters", but §3.1 lists only LoRaWAN downlink, and §3.3.1–3.3.5 say "There is no AT command" for TDC and the relay.
3. **`0x28` described two ways.** §2.5.3: `28 01` enables automatic time sync, `28 00` disables. §3.3.7: `28 01` = synchronise once a day, `28 03` = every three days, default 10 days. Resolve by observing whether a `DeviceTimeReq` is sent after join.
4. **Datalog example timestamps.** `0x681D4580` is 2025-05-09 08:00:00 UTC and `0x681D6FB0` is 11:00:00 UTC; the two returned entries (09:37 and 09:29) are not sorted chronologically. In the `0x30` example the manual's stated time (03:03:25) is slightly off from the timestamp `0x60137AFD` (03:13:25 UTC).
5. **`exit_flag_status` examples** name "di1\_status" and "exit\_temp1", signals the LC04 does not have. Treat the byte as opaque.
6. **Firmware changelog and download link are empty** (§2.7), and the colour-code diagram labels a block "Optocoupler" with no explanation. **Disclaimer.** No hardware testing was performed; values were transcribed from the official documentation and should be confirmed against the current Dragino manual before procurement or deployment.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino LT-22222-L I/O controller](dragino-lt-22222-l-io-controller.md) · [Dragino LCC01 LoRaWAN controller](dragino-lcc01-lb-ls-load-cell-converter.md) · [Dragino PB05-L push buttons](dragino-pb05-l-push-button.md) · [Dragino LSN50v2 sensor node](dragino-lsn50v2-sensor-node.md) · [AIoT documentation overview](../aiot-wiki-home-page.md) · [OpenELAB Wiki home](../../)
