---
description: >-
  Dragino LT-22222-L guide: LoRaWAN 1.0.3 Class A/Class C DIN-rail I/O
  controller, STM32L072 + SX1276/78, 7–24 V DC supply, 2 bidirectional digital
  inputs, 2 NPN digital outputs (36 V / 450 mA), 2 relay
keywords:
  - Dragino LT-22222-L
  - LT-22222-L I/O controller
  - LoRaWAN I/O controller
  - LT-22222-L payload decoder
  - LT-22222-L working modes
  - LT-22222-L downlink commands
  - LT-22222-L AT commands
  - LT-22222-L wiring
  - LT-22222-L manual
  - LT-22222-L datasheet
  - LT-22222-L setup guide
  - LT-22222-L troubleshooting
  - ADDMOD6 trigger mode
  - LT-22222-L relay control
  - LT-22222-L analog input
  - LT-22222-L 0x26 01
---

# Dragino LT-22222-L LoRaWAN I/O Controller: Payload Modes, Downlinks, Wiring and AT Commands

{% hint style="info" %}
**The Dragino LT-22222-L is a 7–24 V DC, DIN-rail LoRaWAN 1.0.3 I/O controller: two bidirectional digital inputs, two NPN digital outputs, two relays and four analog inputs (2 × 0–30 V, 2 × 0–20 mA).** Five working modes pack those channels into an 11-byte FPort 2 uplink; an optional trigger mode (`AT+ADDMOD6=1`) adds confirmed alarm packets. **The manual contradicts itself on channel count: §1.2 and every payload table describe 2 × DI + 2 × DO, while the §1.5 variant table says 3 × DI + 3 × DO. This guide follows the 2 + 2 wiring and payload tables and flags the conflict.**
{% endhint %}

### What the Dragino LT-22222-L is — and what it is not

The **Dragino LT-22222-L** is an "advanced LoRaWAN end device … to provide seamless wireless long-range connectivity with various I/O options, including analog current and voltage inputs, digital inputs and outputs, and relay outputs" (§1.1). Dragino positions it for "irrigation systems, smart metering, smart cities, building automation" and other installations that need to read a handful of industrial signals and switch a load or relay without running a data cable back to a PLC.

![The Dragino LT-22222-L I/O controller](https://wiki.dragino.com/assets/images/image-20220523163353-1-c5389445bb2380ce17f212774065d086.jpeg)

_The LT-22222-L in its DIN-rail housing: two screw-terminal rows, an SMA antenna port and status LEDs; the field wiring is the point of the product._

**The manual is shared with a discontinued model.** The notice at the top of §1.1 says plainly: "This manual is also applicable to the LT-33222-L. The LT-33222-L is discontinued. It is no longer in production and cannot be ordered." Several payload diagrams still carry an LT-33222-L `DI3` and `DO3` bit; the LT-22222-L tables say those bits are "not valid". If a wiring schedule or decoder reports a third input, check the hardware label before trusting it.

**What is on board.** §1.2 lists an STM32L072 microcontroller and an SX1276/78 radio, a **7–24 V DC** supply, an idle draw of **4 mA at 12 V**, a 20 dBm transmit draw of **34 mA at 12 V**, and an operating range of **−40 to 85 °C, no dew**. The I/O complement in §1.2 is:

* **2 × digital input**, bidirectional (detects high or low; **50 V maximum**, or **220 V with an optional external resistor**);
* **2 × digital output**, NPN, maximum pull-up **36 V**, **450 mA**;
* **2 × relay output**, rated **5 A at 250 V AC / 30 V DC**;
* **2 × 0–20 mA analog input**, resolution **0.01 mA**;
* **2 × 0–30 V analog input**, resolution **0.01 V**.

**Radio.** §1.2 gives a 168 dB link budget, +20 dBm / +14 dBm transmit, up to 300 kbps, −148 dBm sensitivity, 10.3 mA receive current, 61 Hz synthesizer resolution and the usual SX1276 feature list. §1.3 lists Class A and Class C, an optional custom LoRa protocol, AT-command configuration, downlink configuration, firmware update through the program port, and "Counting". **Class C is the factory default** (§3), which matters for power sizing: a mains-powered controller can sit in continuous receive, but the supply must actually carry it.

**What it is not.**

* **Not a mains switch.** The relays are rated 5 A at 250 V AC / 30 V DC and the terminals are on a screw block beside low-voltage inputs. Nothing in the manual describes creepage, enclosure, surge protection or a qualified-electrician requirement; that is the installer's design.
* **Not a 4–20 mA loop-powered transmitter.** The ACI inputs are passive measurement channels that sense current through an internal shunt (see §3.7.4), not a supply for the sensor. A two-wire 4–20 mA sensor still needs its loop supply.
* **Not a precision power meter.** Voltage resolution is 0.01 V and current resolution 0.01 mA at a 11-byte payload; these are process-monitoring channels, not revenue metering.
* **Not a cellular or Wi-Fi bridge.** LoRaWAN only, through a gateway. No Ethernet, no Modbus, no Wi-Fi provisioning appears in this manual.
* **Not the LT-33222-L.** The older board's `DI3`/`DO3` bits are explicitly invalid on the LT-22222-L. Do not copy a 3-channel decoder from the sibling model without checking which unit you have.

**Where it fits.** A pump station with a float switch, a 4–20 mA pressure transmitter, a 0–10 V tank probe and a contactor coil is the canonical use: two DIs watch door/float/fault contacts, two AIs read transducers, two AOs/relays start and stop pumps, and one LoRaWAN uplink every 10 minutes carries the state. Counting modes are for the same box when a pulse meter or run-hour signal is available.

### Order codes, packing data and what has to be added

§8 lists the order code as **`LT-22222-L-XXX`**, where `XXX` is the frequency band: **EU433, EU868, KR920, CN470, AS923, AU915, US915, IN865 or CN779**. §1.3's feature list names a different set — CN470, EU433, KR920, US915, EU868, AS923, AU915, RU864, IN865 and MA869 — and omits CN779 while adding RU864 and MA869. **Verify the band on the invoice and the firmware label**; the two official lists do not agree.

The §9 box contains:

* 1 × LT-22222-L I/O controller;
* 1 × LoRa antenna matched to the ordered frequency;
* 1 × bracket for DIN-rail mounting;
* 1 × 3.5 mm programming cable.

Package size is **145 × 80 × 50 mm** and weight **180 g** per piece (§9). The unit does not include a power supply, field wiring, sensors or a gateway.

**What else the bill of materials needs.**

1. **A 7–24 V DC supply** with enough current for the controller and any loads you switch. The manual's 4 mA idle / 34 mA transmit figures cover the controller alone, not the NPN outputs, relays or the sensors powered from the same rail.
2. **A LoRaWAN gateway and network server** — the manual uses a Dragino LPS8N and The Things Stack Sandbox as its example (§3.2). Check the gateway's band and the site's RF path; a DIN cabinet is an RF shield.
3. **Field cables and terminations** for the 6-pin upper and 10-pin lower blocks. The terminal pitch and wire gauge are not printed in this manual, so match them to the terminal datasheet on the physical unit.
4. **A load circuit** for each relay or NPN output, including flyback suppression for coils. The manual shows a relay in series with a load (§3.7.5) but no snubber or varistor.
5. **An antenna with line of sight to the gateway.** §2.1 warns, "Do not power on the device without connecting the antenna."

**Revision check.** The manual cites firmware v1.5.4 for the shared AT command set, v1.6.0 for the relay-state save feature and 4/2-byte timed relays, and v1.7 for ChirpStack multicast. The device-repository entry is labelled **v1.6.0**, while §6.1 says the latest image "as of this writing" is **v1.6.1**. Ask the supplier which image is loaded before planning a remote roll-out.

### Official specifications: radio, supply and I/O ratings

The specification is split between §1.2 (electrical and radio) and §3.7 (how the terminals behave). Read together, the limits are:

| Item             | Official figure                                                | Notes                                                      |
| ---------------- | -------------------------------------------------------------- | ---------------------------------------------------------- |
| MCU / radio      | STM32L072 / SX1276 or SX1278                                   | §1.2                                                       |
| Supply           | **7–24 V DC**, VIN and GND                                     | §2.2–2.3; polarity matters                                 |
| Idle current     | 4 mA at 12 V                                                   | §1.2; radio idle, no loads                                 |
| Transmit current | 34 mA at 12 V at 20 dBm                                        | §1.2; add relay/output/sensor current                      |
| Temperature      | **−40 to 85 °C, no condensation**                              | §1.2                                                       |
| Digital input    | 2 × bidirectional; max **50 V** (220 V with external resistor) | §1.2; NEC2501 optocoupler, 1 mA active, 50 mA max (§3.7.2) |
| Digital output   | 2 × NPN, max **36 V**, **450 mA**                              | §1.2; sinks to GND or floats (§3.7.3)                      |
| Relay            | 2 × changeover contact, **5 A at 250 V AC / 30 V DC**          | §1.2; **NO when unpowered** (§3.7.5)                       |
| Analog voltage   | 2 × 0–30 V, **0.01 V** resolution                              | AVI1, AVI2                                                 |
| Analog current   | 2 × 0–20 mA, **0.01 mA** resolution                            | ACI1, ACI2; shunt voltage measured on IN2                  |
| Radio            | 862–1020 MHz HF / 410–528 MHz LF, 168 dB, +20 dBm, −148 dBm    | §1.2; exact band depends on image                          |
| Network          | LoRaWAN 1.0.3, OTAA or ABP, Class A and C                      | §3, §3.1; **Class C default**                              |

**The 220 V input is not a mains-rated terminal.** §3.7.2 Example 3 reaches 220 V by putting a 50 kΩ resistor in series with DI1+ so the optocoupler sees about 4.3 mA. It does not say the resistor's voltage rating, creepage distance or a fuse value. Treat that as a reference circuit to be engineered, not a UL/CE claim.

**Output behaviour is inverse of intuition.** §3.3.1 defines "DO is for reverse digital output: DOx=1 LOW, DOx=0 HIGH or FLOATING." In the payload a `1` therefore means the output transistor is on and the terminal is pulled low. On the LED panel, DO1 and DO2 are **ON when low** and OFF when high (§3.8). Confirm with a meter before writing an interlock.

**No IP rating, no CE/FCC claim and no calibration data appear on this page.** The unit is a DIN-rail board intended for an enclosure. For outdoor or washdown sites, the enclosure and cable glands are a separate design decision.

### Retailer listings versus the official documentation

The OpenELAB retailer comparison workbook (row 279) records three EU listings, prices as of **18 December 2026**:

| Retailer | SKU                | Price excl. VAT | Price incl. VAT |
| -------- | ------------------ | --------------- | --------------- |
| IoT-Shop | `DG-LT-22222-L`    | —               | **€53.43**      |
| Antratek | `LT-22222-L-EU868` | **€44.95**      | **€53.49**      |
| EXP-Tech | `LT-22222-L-EU868` | **€40.00**      | —               |

All three are the EU868 model. The workbook's listing URL for IoT-Shop is the only one that does not print a band in the SKU; check the actual product page or invoice if you are not buying for Europe. I have not re-checked stock or current prices independently.

**What the price covers and what it does not.** The listing is for the controller — the §9 box adds antenna, DIN bracket and programming cable. It does **not** include a 7–24 V DC supply, a LoRaWAN gateway, a network-server subscription, sensors, contactors or an enclosure. Budget for those separately, plus the time to wire and commission the DIN panel.

**Cross-retailer checks before ordering.**

* **Band suffix.** `EU868` is explicit in the Antratek and EXP-Tech SKUs. If the project is US915, AU915, AS923, IN865, KR920, CN470 or EU433, order that suffix; changing band means flashing a different image (§6.2), not flipping an AT setting.
* **Firmware revision.** Ask whether the stock unit carries v1.6.0 or later. Relay state saving needs v1.6.0+ (§6.9) and multicast downlink needs v1.7 (§3.6). The manual's device-repository entry is still labelled v1.6.0.
* **Connector and wiring accessories.** The included 3.5 mm cable is for configuration and firmware only. Field wiring uses the screw terminals; a DIN enclosure, wire ferrules and a 12 V or 24 V supply are not in the box.
* **Price sanity.** At roughly €40–54 for a LoRaWAN radio plus eight I/O points, the device is cheaper than most industrial LoRaWAN I/O blocks. The saving is partly in documentation: the manual is shared with a discontinued board and contains several table-level contradictions, so allow engineering time for validation.

### Terminals, power, antennas and field wiring

**Antenna first.** §2.1: the SMA connector is marked **ANT**, on the top right of the enclosure next to the upper terminal block, and the antenna is secured clockwise. The warning is explicit: "Do not power on the device without connecting the antenna."

**Terminal layout.** There are two screw blocks. The upper block has six terminals, left to right:

| Upper terminal | Function                |
| -------------- | ----------------------- |
| GND            | Ground                  |
| VIN            | Supply input, 7–24 V DC |
| AVI2           | Analog voltage input 2  |
| AVI1           | Analog voltage input 1  |
| ACI2           | Analog current input 2  |
| ACI1           | Analog current input 1  |

The lower block has ten terminals, left to right: **RO1-2, RO1-1, RO2-2, RO2-1, DI2+, DI2−, DI1+, DI1−, DO2, DO1**. The relay terminals are the two poles of each relay; the DI terminals are the two ends of an optocoupler input, not a common-ground logic input.

![The upper and lower terminal blocks and power connection](https://wiki.dragino.com/assets/images/1653297104069-180-4f3c41b0b3220dc982fb28677810a215.png)

_Wiring power and field signals: supply positive to VIN, negative to GND, and keep the antenna fitted before power-up (§2.2–2.3)._

**Power.** §2.3: "Connect your power supply's positive wire to the VIN and the negative wire to the GND screw terminals." The PWR LED is on when powered. Dragino recommends registering the device on the network server **before** first power-up, otherwise it will repeatedly send join requests that cannot succeed.

**Digital inputs (DI1/DI2).** §3.7.2 says the inputs accept **NPN, PNP or dry-contact** sensors and use a NEC2501 photocoupler. The active current from pin 1 to pin 2 is **1 mA**, with a maximum of 50 mA; when current flows the input goes **HIGH** and the LED changes. Both DI+ and DI− must be connected. The manual's worked connections are:

* **Low-active sensor (sinks to GND when active):** sensor output → **DI−**, sensor VCC → **DI+**. At 12 V the 1 kΩ path passes about **12 mA**.
* **High-active sensor:** sensor output → **DI+**, sensor GND → **DI−**. At 24 V the path passes about **24 mA**.
* **220 V high-active signal:** output → a **50 kΩ series resistor** → DI+, and sensor GND → DI−; at 220 V this is about 4.3 mA through the 51 kΩ total.
* **Dry contact:** a passive contact cannot create the voltage difference, so supply an external source to one side and wire the other through the contact across DI+ and DI− (§3.7.2, IMG36).
* **Open collector:** the reference diagram in §3.7.2 (https://wiki.dragino.com/assets/images/image-20240219115718-1-3a2698b8dcbe892e150d1f4e8edb773f.png) shows the transistor sinking the optocoupler current.

![NEC2501 digital-input reference circuit](https://wiki.dragino.com/assets/images/1653357170703-587-2bc638a601a513182756c62594ff8483.png)

_The DI input is an optocoupler with a series resistor: 1 mA is enough to assert it, and the external circuit sets the current (§3.7.2)._

**Digital outputs (DO1/DO2).** NPN, "GND or Float"; the maximum voltage on the output pin is **36 V**. §3.7.3 warns: "The DO pins will float when the device is powered off." A DO therefore cannot be relied on to hold a contactor off through a power failure; use a relay or external safety circuit where fail-safe matters.

**Analog voltage (AVI1/AVI2).** Connect the signal between the AVIx terminal and GND. The input range is 0–30 V and the payload reports millivolts (0.01 V resolution). A regulated 12–24 V supply can be measured for health monitoring (§3.7.4, IMG42–44).

**Analog current (ACI1/ACI2).** §3.7.4: the LT measures the voltage at its IN2 node to calculate the current through the load: **AC2 = (IN2 voltage) / 12**. The worked example is a three-wire 4–20 mA wind sensor: **red 12–24 V, yellow 4–20 mA signal, black GND** (IMG40–41). A two-wire loop-powered transmitter needs an external loop supply; the terminal is not a 24 V transmitter supply.

**Relays (RO1/RO2).** Each relay has two terminals, **ROx-1 and ROx-2**, and is wired in series with the load's power line. §3.7.5 warns that the contacts are **open (NO) when the device is powered off**. There is no built-in normally-closed relay; §6.8 says an external relay is needed for an NC function.

![Relay output connected in series with a load](https://wiki.dragino.com/assets/images/image-20220524100215-9-4f2bcba202ba7a14724479176feb7b5c.png)

_A relay channel is a dry contact: the load supply goes through ROx-1 and ROx-2, not through the controller's VIN rail (§3.7.5)._

**LEDs (§3.8).** PWR is always on with power. TX blinks five times at boot, stays on for five seconds after a successful join, and blinks once per transmitted packet. RX blinks once per received packet. DO1/DO2 are **on when low**; DI1/DI2 are **on when high**; RO1/RO2 are **on when closed**. Because the LEDs are active-low on the outputs, a dark DO LED with a meter reading 0 V deserves a second look.

### Registering the LT-22222-L in The Things Stack

§3 says the device supports both **OTAA** and **ABP**, recommends OTAA for security because session keys are regenerated on every join, and notes that **Class C is the default** — not Class A. The registration sticker inside the box carries DevEUI, AppEUI and AppKey (§3.1); the caution says that if you cannot set those values on the server, generate new identifiers and keys and write them to the device over AT commands.

**Device-repository route (§3.2.1.1).** In The Things Stack Sandbox (formerly Community Edition), create an application, open **End devices → Register end device**, and choose **Select the end device in the LoRaWAN Device Repository**. The manual's dropdown values are:

* End device brand: **Dragino Technology Co., Limited**
* Model: **LT22222-L I/O Controller**
* Hardware version: **Unknown**
* Firmware version: **1.6.0**
* Profile: the region matching the unit
* Frequency plan: the plan matching the unit

Enter the AppEUI in **JoinEUI** and click Confirm; a valid EUI produces "This end device can be registered on the network". Enter DevEUI, AppKey and a unique End device ID, choose **View registered end device**, then **Register end device**.

![The Things Stack: selecting the LT-22222-L in the LoRaWAN Device Repository](https://wiki.dragino.com/assets/images/lt-22222-l-dev-repo-reg-p1-0716321c2238010a68657b8b39107c2d.png)

_The repository path fills in the regional parameters and the decoder; the EUI and key still have to come from the label (§3.2.1.1)._

**Manual route (§3.2.1.2).** Choose **Enter end device specifics manually**, pick the frequency plan, set **LoRaWAN Specification 1.0.3**, **RP001 Regional Parameters 1.0.3 revision A**, open the advanced activation/class settings, select **Over the air activation (OTAA)** and **Class C (Continuous)**. Then enter JoinEUI, DevEUI, AppKey and the device ID. The manual's screenshots show the two pages of that form (IMG10–11).

**Joining and formatters (§3.2.2–3.2.4).** After the device is powered it sends a join request (https://wiki.dragino.com/assets/images/lt-22222-l-joining-07dab483514b4ec63b8e9f6335a7afa3.png); the first uplink follows the successful join. By default the uplink interval is **10 minutes**, on **FPort 2**. TX is on for one second per uplink and RX for one second per downlink. If the payload shows raw bytes rather than fields, open **Payload formatters → Uplink** and choose **Use Device repository formatters** (https://wiki.dragino.com/assets/images/lt-22222-ul-payload-fmt-198097b9e15a1dcbc13d2fc4beee4eeb.png). Dragino warns that its own JavaScript formatter (https://wiki.dragino.com/assets/images/lt-22222-l-js-custom-payload-formatter-bb3d0538312d5411238607fca6ca97d9.png) fixes "some decoding issues present in The Things Stack Device Repository payload formatter" and provides it in the decoder repository. Check which one you loaded before blaming the device.

**ABP and class notes.** ABP registration is covered in §6.3 for single-channel gateways and in §4.3 for multi-channel gateways. Class C is the factory default; to change to Class A, send `AT+CLASS=A` then `ATZ` (§4.3.3), or set the class in the server and match it on the device. A Class C device opens RX continuously; the server must not expect Class A timing after a downlink.

### Working modes MOD1–MOD5 and the 11-byte FPort 2 payload

§3.3: "The LT-22222-L has 5 working modes … an interrupt/trigger mode … can be used together with any working mode". Every normal uplink is **11 bytes on FPort 2**; the mode is the low six bits of the last byte. `AT+MOD=<n>` selects the mode and **takes effect only after `ATZ`** (or the matching downlink plus a reset).

| Mode            | Name in §3.3                            | Layout, first byte to last                                                                | Typical use                                                     |
| --------------- | --------------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| **1** (default) | 2 ACI + 2 AVI                           | AVI1 (2), AVI2 (2), ACI1 (2), ACI2 (2), DIDORO (1), Reserve (1), MOD (1)                  | Monitor two voltages, two currents and the contact states       |
| **2**           | Double DI counting                      | COUNT1 (4), COUNT2 (4), DIDORO (1), Reserve (1), MOD (1)                                  | Two pulse meters on DI1 and DI2                                 |
| **3**           | Single DI counting + 2 ACI              | COUNT1 (4), ACI1 (2), ACI2 (2), DIDORO (1), Reserve (1), MOD (1)                          | One pulse input plus two current loops                          |
| **4**           | Single DI counting + 1 voltage counting | COUNT1 (4), AVI1 count (4), DIDORO (1), Reserve (1), MOD (1)                              | One pulse input plus machine run-hours from a voltage threshold |
| **5**           | Single DI counting + 2 AVI + 1 ACI      | AVI1 (2), AVI2 (2), ACI1 (2), COUNT1 (2), DIDORO (1), Reserve (1), MOD (1)                | One pulse counter (16-bit) plus three analog channels           |
| **6** (add-on)  | Trigger mode                            | See the ADDMOD6 section: flags, status, DI flag/status, six reserved bytes, enable, MOD=6 | Event-driven alarms alongside any mode 1–5                      |

**The DIDORO byte.** In modes 1 and 2 the eight bits are `RO1, RO2, (DI3), DI2, DI1, (DO3), DO2, DO1` (§3.3.1). In modes 2–5 bit 5 becomes **FIRST** ("first packet after joining") and bits 4–3 become reserved; the low three bits remain `DO3, DO2, DO1`. For the LT-22222-L the `DI3` and `DO3` positions are explicitly "not valid". Bit semantics:

* `ROx = 1` means the relay is **closed**, `0` means open;
* `DIx = 1` means the input is **HIGH or floating**, `0` means LOW;
* `DOx = 1` means the output is **LOW** (transistor on), `0` means HIGH or floating.

**Worked example (mode 1).** The manual's example payload is `04AB 04AC 1310 1300 AA 00 01`:

| Field   | Hex    | Decoding                                                                                        |
| ------- | ------ | ----------------------------------------------------------------------------------------------- |
| AVI1    | `04AB` | 0x04AB = 1195 → **1.195 V**                                                                     |
| AVI2    | `04AC` | 0x04AC = 1196 → **1.196 V**                                                                     |
| ACI1    | `1310` | 0x1310 = 4880 → **4.880 mA**                                                                    |
| ACI2    | `1300` | 0x1300 = 4864 → **4.864 mA**                                                                    |
| DIDORO  | `AA`   | binary `10101010`: RO1 closed, RO2 open, DI2 LOW, DI1 floating/high; DO2 LOW, DO1 floating/high |
| Reserve | `00`   | —                                                                                               |
| MOD     | `01`   | mode 1                                                                                          |

The relay state `RO1=1` agrees with the RO1 LED being on; `DI1=1` is described as "FLOATING when no sensor is connected … HIGH when a sensor is connected and active". The decoder returns `AVI1_V`, `AVI2_V`, `ACI1_mA`, `ACI2_mA`, `DO1_status`, `DO2_status`, `RO1_status`, `RO2_status`, `DI1_status`, `DI2_status`, `Hardware_mode` and `Work_mode`.

**Counting modes.** Mode 2 uses DI1 and DI2 as pulse inputs; §3.3.2 gives the setup `AT+MOD=2`, `ATZ`, then `AT+TRIG1=0,100` (falling edge, 100 ms minimum pulse) or `1,100` (rising), the same for `AT+TRIG2`, and optional preloads `AT+SETCNT=1,60` / `AT+SETCNT=2,60`. Four-byte counters run to `FFFFFFFF` = 4,294,967,295 and wrap. Mode 3 counts DI1 only and adds ACI1/ACI2. Mode 4 counts DI1 and also increments the AVI1 counter every 60 s when AVI1 is above or below a threshold; `AT+SETCNT=3,60` preloads the AVI1 count and `AT+VOLMAX=20000[,0|,1]` sets 20 V, lower-than (`0`) or higher-than (`1`). Mode 5 uses a **2-byte** count (maximum 65,535) and adds both voltages and ACI1. The manual's note in §3.3.5 says "four bytes FFFF" — a copy error; 0xFFFF is two bytes and that is how the decoder slices it.

**Counter persistence.** §6.5 says `AT+DEBUG` prints counting events on the serial console (update firmware if the command is missing). §6.7 explains that in modes 2–5 the DO/RO states and pulse count are saved to flash and restored after a restart, but the relay defaults to open if the unit is simply powered down without a proper shut-down path. Firmware v1.6.0 is required to save RO state (§6.9). `AT+COUTIME=<seconds>` sets how often counters and RO/DO states are written (minimum 30 s, maximum 16,777,215 s) and `AT+RODORESET=0` restores the saved state after reset in modes 2–5 instead of closing on join.

### ADDMOD6: trigger mode alongside a normal mode

Trigger mode is not a sixth replacement mode; it is an add-on enabled with `AT+ADDMOD6=1` while `AT+MOD` stays at 1–5 (§3.3.6). The controller polls **AV1, AV2, AC1 and AC2 every 5 seconds**. It sends:

* the normal **periodic uplink** on the `AT+TDC` schedule, unconfirmed, in the current mode's payload;
* a **trigger pair** when a condition is met: first an 11-byte **MOD=6** payload, then the normal-mode payload. **Both trigger packets are confirmed.**

**Threshold commands.** `AT+AVLIM=<AV1_LOW>,<AV1_HIGH>,<AV2_LOW>,<AV2_HIGH>` in millivolts, `AT+ACLIM=<AC1_LOW>,<AC1_HIGH>,<AC2_LOW>,<AC2_HIGH>` in microamps (the example `10000,15000` means 10 mA / 15 mA), and `AT+DTRI=<DI1>,<DI2>` to enable DI triggers. A zero limit means "not used". Examples from §3.3.6:

* `AT+AVLIM=3000,6000,0,2000` — trigger if AVI1 < 3 V or > 6 V, or AVI2 > 2 V;
* `AT+AVLIM=5000,0,0,0` — trigger only if AVI1 < 5 V;
* `AT+ACLIM=10000,15000,0,0` — trigger if AC1 < 10 mA or > 15 mA;
* `AT+DTRI=1,0` — enable DI1 trigger, disable DI2.

The downlink equivalents use type code `AA`: `AA 00 13 88 00 00 00 00 00 00` is `AT+AVLIM=5000,0,0,0`, and `AA 02 01 00` is `AT+DTRI=1,0`. Note the manual's parameter prose for `ACLIM` and `AVLIM` swaps the AC2/AV2 low/high labels — the examples and downlink byte order are the reliable part. `AT+ATDC=<minutes>` sets a minimum interval before another trigger is accepted; the manual says it must be **greater than 5 minutes**. `AT+DEBUG` shows trigger events on serial. The `AB 06` downlink requests a MOD6 status packet.

**The 11-byte MOD6 payload.** Byte 0 is **TRI\_A FLAG** (which thresholds are configured), byte 1 is **TRI\_A Status** (which fired), byte 2 is **TRI\_DI FLAG+STA**, bytes 3–8 are reserved, byte 9 is the ADDMOD6 enable state, and byte 10 is `06`.

| Bit        | 7        | 6         | 5        | 4         | 3           | 2         | 1           | 0         |
| ---------- | -------- | --------- | -------- | --------- | ----------- | --------- | ----------- | --------- |
| Byte 0 / 1 | AV1\_LOW | AV1\_HIGH | AV2\_LOW | AV2\_HIGH | AC1\_LOW    | AC1\_HIGH | AC2\_LOW    | AC2\_HIGH |
| Byte 2     | —        | —         | —        | —         | DI2\_STATUS | DI2\_FLAG | DI1\_STATUS | DI1\_FLAG |

The manual's examples: byte 0 `10100000` configures AV1\_LOW and AV2\_LOW; byte 1 `10000000` says the packet was caused by AV1\_LOW; byte 2 `00000111` says both DI1 and DI2 triggers are enabled and DI1 caused this packet; `00000101` says both are enabled. The decoder calls these `AV1L_flag` … `AC2H_status`, `DI1_flag`/`DI1_status`, and `Mode_status`. Byte 9's value is what the decoder reports as `Mode_status`; `AT+ADDMOD6=0` or downlink `0A 06 00` disables the add-on.

**What can go wrong.** A limit left at 0 is disabled, not "trigger at zero"; a limit pair of 0,0 on an unused channel must not be read as a fault. Confirmed trigger pairs cost airtime and downlink slots: each trigger produces two uplinks and two ACKs, so a noisy analog channel can drain a duty-cycle budget quickly. Set a sensible `AT+ATDC` and test with the periodic uplink disabled or lengthened.

### FPort 5: device status and the 0x26 01 query

Sending the downlink **`26 01`** makes the device reply on **FPort 5** with firmware version, frequency band, sub-band and the current TDC interval (§3.4.2.26). The manual shows a Things Stack screenshot (https://wiki.dragino.com/assets/images/image-20220823173929-8-bf94c6c295dd3d82c29696f0a1eb8c3d.png) rather than a field table; the field layout below is taken from Dragino's official decoder, which is the normative implementation for this reply.

| Field            | Bytes | Decoding                                                                                                                                                                     |
| ---------------- | ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Firmware version | 3     | nibble formula `(b2 & 0x0f).((b3>>4)&0x0f).(b3&0x0f)`; e.g. version 1.6.1                                                                                                    |
| Frequency band   | 1     | `01` EU868, `02` US915, `03` IN865, `04` AU915, `05` KZ865, `06` RU864, `07` AS923, `08`/`09`/`0A` AS923-1/2/3, `0B` CN470, `0C` EU433, `0D` KR920, `0E` MA869, `0F` AS923-4 |
| Sub-band         | 1     | **`FF` means NULL** (not used); otherwise the sub-band index                                                                                                                 |
| TDC              | 3     | uplink interval in seconds, big-endian (`00 00 1E` = 30 s)                                                                                                                   |

The example in IMG21 shows sub-band `FF`, which the decoder maps to `NULL`; on a single-channel or non-sub-banded plan that is normal. `AT+VER` on the serial console prints the image version and band directly (§4.2). If the status reply does not arrive, check that the downlink was sent on the right port and that the network server's queue actually transmitted it — Class C receives continuously, but a Class A device only opens its receive window after an uplink.

### Downlink and AT command reference

The shared DLWS-005 command set (uplink interval, join mode, ADR, data rate, RX windows, password, etc.) is documented on Dragino's general "End Device AT Commands and Downlink Command" page; the table below is the LT-22222-L-specific subset from §3.4.2 plus the commands that change behaviour in this manual. There is **no AT command** for the digital outputs, relays or trigger settings — those are downlink-only. Every successful downlink that changes an output causes the device to send an acknowledgement uplink.

### Uplink interval and mode

| Function                 | AT command                                  | Downlink                          | Notes                                                                                                                                                                                   |
| ------------------------ | ------------------------------------------- | --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Uplink interval          | `AT+TDC=<ms>`; `AT+TDC=?`                   | `01` + 3-byte seconds             | Default **10 minutes**; `01 00 00 1E` = 30 s. The manual's `AT+TDC=30000 sets 30 seconds` line is arithmetically wrong — 30000 ms is 30 s, but its downlink example is the one to copy. |
| Working mode             | `AT+MOD=1..5`; `AT+MOD=?`                   | `0A <mode>`                       | Takes effect after `ATZ`.                                                                                                                                                               |
| Request an uplink        | —                                           | `08 FF`                           | Sends the current mode's payload.                                                                                                                                                       |
| Enable trigger mode      | \`AT+ADDMOD6=1                              | 0\`                               | \`0A 06 01                                                                                                                                                                              |
| Poll MOD6 status         | —                                           | `AB 06`                           | Replies with the MOD6 payload.                                                                                                                                                          |
| Enable DI triggers       | `AT+DTRI=<DI1>,<DI2>`                       | `AA 02 <DI1><DI2>`                | 1 = enabled.                                                                                                                                                                            |
| Trigger edge/duration    | `AT+TRIG1=<mode>,<ms>` (`AT+TRIG2` for DI2) | `09 01 <mode><ms 2B>` / `09 02 …` | Mode 0 falling, 1 rising, 2 both (mode 2 only in MOD=1); minimum duration in ms.                                                                                                        |
| Current trigger limits   | `AT+ACLIM=<L1>,<H1>,<L2>,<H2>`              | `AA 01` + 4 × 2 bytes             | Microamps; 0 disables.                                                                                                                                                                  |
| Voltage trigger limits   | `AT+AVLIM=<L1>,<H1>,<L2>,<H2>`              | `AA 00` + 4 × 2 bytes             | Millivolts; 0 disables.                                                                                                                                                                 |
| Trigger minimum interval | `AT+ATDC=<min>`                             | `AC 00 <min>`                     | Must be **> 5 minutes**; default and bounds are not printed.                                                                                                                            |

### Outputs, relays and counting

| Function                | Downlink                            | Encoding                                                                                                                                                                                                                                                                                                        |
| ----------------------- | ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Set DO1/DO2             | `02 <DO1><DO2><DO3>`                | `01` low (on), `00` high/float, `11` no action. Ignore DO3 on this model: e.g. `02 01 00 11`.                                                                                                                                                                                                                   |
| Timed DO                | `A9 <inv><DO1><DO2><DO3><latch 4B>` | `inv=01` revert to prior state after timeout; `00` invert state after timeout. `A9 01 01 00 11 00 00 07 D0` = DO1 low for 2 s then revert. Firmware ≥1.6.0 accepts 4- or 2-byte latch; earlier only 2 bytes.                                                                                                    |
| Set relays              | `03 <RO1><RO2>`                     | `00` open, `01` closed, `11` no action. `03 01 11` closes RO1 only; `03 01 00` closes RO1 and opens RO2.                                                                                                                                                                                                        |
| Timed relays            | `05 <inv><ports><latch>`            | `inv=01` revert after timeout, `00` stay inverted. The port byte is a code table shown in IMG18: `05 01 11 07 D0` = both relays to their non-default state for 2 s then revert; `05 01 10 07 D0`, `05 00 01 07 D0` and `05 00 00 07 D0` are the other worked cases. Firmware ≥1.6.0 accepts 2- or 4-byte latch. |
| Voltage-threshold count | `A5 <mV 2B> [logic]`                | `logic 0` = count when below, `1` = when above. If blank, the AT command treats it as 0 but the downlink treats it as 1 — a manual contradiction; always send the logic byte.                                                                                                                                   |
| Preload counter         | `A8 <param><4B>`                    | param 1 = COUNT1, 2 = COUNT2, 3 = AVI1 count; e.g. `A8 01 00 00 00 0A` sets COUNT1 = 10.                                                                                                                                                                                                                        |
| Clear counters          | `A6 01`                             | —                                                                                                                                                                                                                                                                                                               |
| Save interval           | `A7 <3B seconds>`                   | Counter/RO/DO flash save interval; minimum 30 s. `A7 00 00 3C` = 60 s.                                                                                                                                                                                                                                          |
| Reset saved RO/DO       | `AD <state>`                        | `1` = close on join (default); `0` = restore saved state after reset in modes 2–5.                                                                                                                                                                                                                              |

**Other commands from §3.4.2.** `AT+DECRYPT=1` uploads the payload unencrypted (default 0 = encrypted), with no downlink form. `AT+GETSENSORVALUE=0` prints the current reading on serial, `=1` also uplinks it. `AT+DISFCNTCHECK=0` (default) stops accepting downlinks if the server's downlink counter is behind or jumps by more than 16,384; `=1` resynchronises the counter to the server. `AT+DISMACANS=0` (default) makes the node send a `00` payload on FPort 4 when MAC answers plus payload exceed the DR limit (11 bytes at US915 DR0, AS923 DR2, AU915 DR2); `=1` ignores MAC answers and sends the payload. Downlink `21 00 01` sets DISMACANS=1. `AT+RPL=5` echoes a received downlink back on FPort 100; downlink reply bytes start with `aa`, and the manual's "00 means YES" line is contradicted by its own screenshots, so treat the first byte as a validity indicator and test.

**AT console reference.** The serial console at 9600 baud exposes the usual Dragino set (§4.1–4.2): `ATZ`, `AT+FDR`, `AT+DEUI`, `AT+DADDR`, `AT+APPKEY`, `AT+NWKSKEY`, `AT+APPSKEY`, `AT+APPEUI`, `AT+ADR`, `AT+TXP`, `AT+DR`, `AT+DCS`, `AT+PNM`, `AT+RX2FQ`, `AT+RX2DR`, `AT+RX1DL`, `AT+RX2DL`, `AT+JN1DL`, `AT+JN2DL`, `AT+NJM`, `AT+NWKID`, `AT+FCU`, `AT+FCD`, `AT+CLASS`, `AT+JOIN`, `AT+NJS`, `AT+SENDB`, `AT+SEND`, `AT+RECVB`, `AT+RECV`, `AT+VER`, `AT+CFM`, `AT+CFS`, `AT+SNR`, `AT+RSSI`, `AT+TDC`, `AT+PORT`, `AT+DISAT`, `AT+PWORD`, `AT+CHS`, `AT+CHE`, `AT+CFG`. Type `AT+<CMD>=?` to read a value. Access is password-protected; the default is **`123456`**.

**A note on the manual's command prose.** Several parameter descriptions in §3.4.2 are copied from other models (the `ACLIM`/`AVLIM` low/high labels are swapped; `TRIG2` says "DI1 port"; the `AT+TDC` prose example says 30000 sets 30 seconds but equates 30 dec to `00 00 1E`). The payload tables, downlink byte formats and worked hex examples are consistent; verify any ambiguous command with `AT+<CMD>=?` or a test on a spare unit.

### AT console, ABP sequences and the 3.5 mm programming cable

**Connecting a PC.** §4.1: use a **USB-to-TTL adapter** and the included **3.5 mm program cable** (https://wiki.dragino.com/assets/images/usb-ttl-audio-jack-connection-0807c4eb64a276e80ee82c2aba264f48.jpg). Open PuTTY, SecureCRT or similar at **9600 baud**, press Enter and send the password (`123456` by default, IMG48). The console disables AT access until the password is accepted; `AT+DISAT` turns it off again and `AT+PWORD` changes the password (maximum 9 digits).

![USB-to-TTL adapter connected through the 3.5 mm programming cable](https://wiki.dragino.com/assets/images/usb-ttl-audio-jack-connection-0807c4eb64a276e80ee82c2aba264f48.jpg)

_The programming cable carries UART to the 3.5 mm jack; the same cable is used for configuration and for STM32 firmware download (§4.1, §6.1)._

**Multi-channel ABP (SX1301/LG308-class gateway).** If the device has not joined before: enter `123456`, send `AT+FDR` (factory defaults, keys preserved), enter `123456` again, `AT+NJM=0`, then `ATZ`. If it has joined before, `AT+NJM=0` then `ATZ` is enough (§4.3.1). The server side must be an ABP device with matching DevAddr, NwkSKey and AppSKey.

**Single-channel ABP (LG01/LG02-class gateway).** §4.3.2 gives the full sequence for an 868.4 MHz gateway:

```
123456
AT+FDR
123456
AT+CLASS=C
AT+NJM=0
AT+ADR=0
AT+DR=5
AT+TDC=60000
AT+CHS=868400000
AT+RX2FQ=868400000
AT+RX2DR=5
AT+DADDR=26 01 1A F1
ATZ
```

The notes in §4.3.2 are important: set ABP on the network server; make the gateway's RX frequency match `AT+CHS` exactly; match the gateway's SF/bandwidth to `AT+DR`; and set `AT+RX2FQ`/`AT+RX2DR` from the server's actual downlink parameters (the screenshot in IMG49 shows 868.4 MHz and DR5). For a US915 or AU915 single-channel gateway the manual's §6.3 example uses `AT+DR=3` instead of 5. The screenshot in IMG56 shows the full sequence in a terminal.

**Changing class.** To make a joined Class C device into Class A, send `AT+CLASS=A` and `ATZ` (§4.3.3). Do not leave the server and device in different classes: a Class C downlink sent at an arbitrary time is missed by a Class A device that is asleep.

**Factory reset and band.** `AT+FDR` restores parameters but preserves keys. To change frequency band, flash the image for the target band (§6.2); the band is not a software setting. `AT+CFG` dumps the whole configuration, which is the fastest way to capture a unit's state before a field change.

### ThingsEye.io, MQTT integration and multicast

§3.5 walks through an optional cloud dashboard: The Things Stack application's **MQTT** integration (generate an API key as the password, IMG22), then ThingsEye.io's **Integrations → Add integration**, choosing "The Things Stack Community", pasting the uplink and downlink JavaScript converters (IMG24–26) and entering the TTS cluster host, username and API key (https://wiki.dragino.com/assets/images/message-1-e1853017bc5c805f7f99ab21c73fc9b2.png). The connection check must report **Connected** before the Add button is used. ThingsEye is not self-registration at the time of writing: the manual says to email admin@thingseye.io for an account. Once connected, the Events tab shows uplinks (https://wiki.dragino.com/assets/images/thingseye-events-ece161a040a4e99a81d850943cb9ff19.png) and a dashboard can be built (https://wiki.dragino.com/assets/images/lt-22222-l-dashboard-8ba4d3d2de750b64399c2ce716e67829.png).

The uplink converter is a JavaScript function that receives the TTN MQTT message and calls the same decoder logic; the downlink converter builds the hex payloads for the output, relay and trigger commands. If your network server is ChirpStack or another broker, the same decoder can be used but the MQTT envelope differs — the manual's converter is TTS-specific.

**Multicast downlink (firmware v1.7 and later, §3.6).** To control several controllers as a group, configure the same multicast address with `AT+MULTDADDR`, multicast network session key with `AT+MULTNWKSKEY` and multicast application session key with `AT+MULTAPPSKEY` on every device, then set `AT+DISFCNTCHECK=1` so frame-counter mismatches are resynchronised, and configure the multicast group on the ChirpStack server. This is the only place in the manual that specifies multicast; a single-channel gateway or an older image will not have these commands.

**Point-to-point.** §6.6 says point-to-point communication is possible with a dedicated firmware image, linked from the product's download area. It is not part of the LoRaWAN firmware described here; if you need P2P, keep a separate image and document which one is loaded.

### Firmware update through the program port

§6.1 gives the wired procedure. You need the **3.5 mm programming cable**, a **USB-to-TTL adapter**, **STM32 Flash Loader** (the manual notes it has been replaced by STM32CubeProgrammer) and the firmware image for the target band from Dragino's LT-22222-L firmware folder. The latest image "as of this writing" is **v1.6.1** (§6.1); the device-repository record says v1.6.0, so check the version after flashing with `AT+VER`.

![The programming connector and the PRO/RST buttons](https://wiki.dragino.com/assets/images/image-20220524103407-12-c4c43e328183dfefd1925672f1d9a123.png)

_Firmware download mode: hold PRO, briefly press RST, and watch the DO1 LED change from OFF to ON before starting the STM32 loader (§6.1)._

**Entering download mode.** Hold the **PRO** button, briefly press **RST**, and release. The **DO1 LED changes from OFF to ON**; that is the indication that the STM32 bootloader is listening. In STM32 Flash Loader / CubeProgrammer choose the correct COM port and the downloaded `.bin` or `.hex` for the band. If the cube sees no target, check that DO1 is lit, the 3.5 mm plug is fully seated and the UART adapter is at the right port; the screenshots in IMG52–53 show the loader pages.

**Making a replacement cable.** IMG54 gives the pin mapping of the 3.5 mm plug to the UART signals. Dragino sells the E2-style breakout for several products; for the LT-22222-L the included cable plus a USB-TTL adapter is the supported route. Do not connect a 3.5 mm audio source to this jack.

**What flashing changes.** Dragino lists new features, bug fixes and frequency-band changes as the reasons to update. Band changes require the correct regional image, not an AT setting (§6.2). A failed flash can leave the unit in download mode; retry with DO1 lit. There is no OTA path described for this model in the manual — over-the-air updates are a feature of other Dragino lines, not this one.

### Commissioning checklist and acceptance testing

Use this checklist on the bench, then repeat the radio parts on site. It follows the manual's own sequence (§2, §3, §4) rather than adding undocumented steps.

1. **Record the label.** Write down DevEUI, AppEUI and AppKey from the sticker inside the box (§3.1). Confirm the band suffix on the unit matches the order.
2. **Fit the antenna** before applying power (§2.1).
3. **Register the device** on The Things Stack (repository or manual OTAA, LoRaWAN 1.0.3, RP001 1.0.3 rev A, Class C) while it is unpowered (§2.3, §3.2).
4. **Wire the supply** to VIN/GND (7–24 V DC). Check polarity with a meter before connecting.
5. **Verify DI wiring.** With a known dry contact or sensor, confirm the DI LED turns on when the input is active; measure the current through the series resistor if using 24 V or 220 V.
6. **Verify DO and relay circuits** with a resistive load or meter — not a live motor — and remember the relay is NO when unpowered.
7. **Power up and watch LEDs.** PWR steady; TX blinks five times at boot; TX stays on five seconds on a join accept.
8. **Check the first uplink** on FPort 2. Decode it with the device-repository formatter or the official JS decoder. Confirm the mode byte is `01` (default MOD1).
9. **Send a known downlink** (`26 01`) and check the FPort 5 reply and the RX LED.
10. **Exercise each output**: `03 01 11` close RO1, `03 00 11` open it; `02 01 11 11` pull DO1 low, `02 00 11 11` release. Confirm with the LED and a meter.
11. **Exercise an analog channel** with a known voltage or 4–20 mA source. Compare the decoded value with the meter at the terminal, not at the far end of the field cable.
12. **Test the chosen mode.** For counting, pulse DI1 and watch COUNT1 increment; for trigger mode, cross a threshold and verify the confirmed MOD6 packet plus the normal-mode packet.
13. **Test persistence.** For modes 2–5, set `AT+COUTIME` and `AT+RODORESET=0`, wait one save interval, cycle power and confirm the saved state returns.
14. **Set the production interval.** Default 10 minutes may be too fast for a battery-powered gateway or too slow for an alarm; record the chosen `AT+TDC` and the airtime budget.

**Acceptance table.** This is a bench test, not a certification. Record the date, firmware version (`AT+VER`), network server and gateway used.

| Test           | How                                                            | Pass criterion                                          |
| -------------- | -------------------------------------------------------------- | ------------------------------------------------------- |
| Join           | OTAA after registration, watch TX/RX LEDs and server console   | Join accepted; TX on 5 s                                |
| FPort 2 frame  | First periodic uplink                                          | 11 bytes; mode byte matches `AT+MOD=?`                  |
| AVI accuracy   | Apply 1.000 V, 5.000 V, 10.000 V                               | Decoded value within one 0.01 V LSB plus meter error    |
| ACI accuracy   | Apply 4.000 mA, 12.000 mA, 20.000 mA                           | Decoded value within 0.01 mA plus source error          |
| DI polarity    | Short/open with a dry contact or apply 12 V through a resistor | LED and bit agree; no false trigger at rest             |
| DO output      | `02` command with a 24 V / 100 mA load                         | Output pulls low when command is `01`; releases on `00` |
| Relay          | `03 01 11` and `03 00 11` into a resistive load                | Contact closes/opens; RO LED follows                    |
| Trigger mode   | Cross `AVLIM` threshold                                        | Two confirmed uplinks: MOD6 then current mode           |
| FPort 5        | Send `26 01`                                                   | Reply decodes firmware, band, sub-band, TDC             |
| Persistence    | Cycle power in MOD2 with `RODORESET=0`                         | Count and output state restored after save interval     |
| Downlink queue | Send several commands while awake                              | Each accepted command produces the expected uplink      |

### Troubleshooting

The manual has a short §7 plus FAQs §6.1–6.10. The table combines those with the failure modes that follow directly from the documented behaviour; each row names its source where the manual gives one.

| Symptom                                         | Likely cause                                                                           | Fix                                                                                                                                                               |
| ----------------------------------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No join at all                                  | Device not registered, wrong band image, no antenna, or gateway out of range           | Register before power-up (§2.3); check the band suffix; fit the antenna; verify gateway traffic                                                                   |
| Joins but no uplink for 10 minutes              | Default `AT+TDC` is 10 minutes                                                         | Wait, request an uplink with `08 FF`, or shorten `AT+TDC` for commissioning                                                                                       |
| No downlink works                               | Class mismatch, wrong RX2 frequency/DR, or frame-counter mismatch                      | Class C is default; for Class A send after an uplink; check `AT+RX2FQ`/`AT+RX2DR`; try `AT+DISFCNTCHECK=1` and resend (§7.4)                                      |
| Uplink works, downlink queues but never arrives | Gateway and node FCntDown differ (§7.4)                                                | Use the "reset downlink packet count" command or set `AT+DISFCNTCHECK=1`, then re-queue                                                                           |
| Cannot join on US915/AU915                      | Channel mapping / sub-band mismatch (§7.3)                                             | Use the correct frequency plan on the server or set `AT+CHE` for the sub-band; see the Dragino US915/AU915 guide                                                  |
| Device joins only on some gateways              | Antenna inside a metal DIN cabinet or wrong antenna band                               | Move the antenna outside the enclosure with a coax extension rated for the band; confirm the antenna label                                                        |
| Relay is open after power cycle                 | Relay is normally open when unpowered; state saving needs v1.6.0+ and `AT+RODORESET=0` | Update firmware, set `AT+COUTIME`, use `AT+RODORESET=0`; use an external NC relay for fail-safe loads (§6.7–6.9)                                                  |
| Relay never closes from a downlink              | `03` command not sent, wrong port, or output disabled by mode                          | Confirm `03 01 11` reaches the device; check the acknowledgement uplink; relay LED should light                                                                   |
| DO reads high when the payload says 1           | Payload `DO=1` means LOW, not high                                                     | Invert the field in the dashboard or use a pull-up to see the sink clearly                                                                                        |
| DO output floats with power off                 | NPN output is open-circuit when unpowered (§3.7.3)                                     | Add an external pull-down or relay; do not rely on DO for fail-safe                                                                                               |
| DI always reads HIGH                            | Floating input — `DI=1` includes "HIGH or floating"                                    | Fit a pull-down or wire a dry contact with an external supply (§3.7.2)                                                                                            |
| DI never changes with a dry contact             | Dry contact provides no voltage across DI+ and DI−                                     | Add an external excitation supply; see the reference circuit (https://wiki.dragino.com/assets/images/image-20230616235145-1-43d27763832c2a433b3fb77607545638.png) |
| AVI reads 15.585 V with nothing connected       | GND not connected or loose (§6.10)                                                     | Check the GND wire at the terminal and at the sensor                                                                                                              |
| ACI reading is offset or zero                   | Two-wire transmitter not loop-powered, or IN2 not wired as §3.7.4 expects              | Provide loop supply; verify wiring against the ACI diagram; measure the shunt voltage                                                                             |
| Counting misses pulses                          | Pulse shorter than `AT+TRIG` minimum, wrong edge, or mode not active after `ATZ`       | Set edge and minimum duration; send `ATZ` after `AT+MOD`; test with `AT+DEBUG`                                                                                    |
| AVI counting increments unexpectedly            | Threshold logic inverted or limit left blank                                           | Always send both voltage and logic (`AT+VOLMAX=20000,1`); check the 60 s sampling model                                                                           |
| MOD6 trigger fires repeatedly                   | Threshold noise or no minimum interval                                                 | Increase `AT+ATDC` (must be >5 min), add hysteresis in the analog signal, or widen limits                                                                         |
| No MOD6 packet after trigger                    | `AT+ADDMOD6` not enabled or lost by reset                                              | Set `AT+ADDMOD6=1`; the setting survives? verify with `AB 06`; re-enable after `ATZ` if needed                                                                    |
| FPort 5 reply shows sub-band `FF`               | Decoder maps `FF` to NULL                                                              | Normal for a single-channel/non-sub-banded plan (§3.3.7, decoder)                                                                                                 |
| Decoder does not match the manual               | Device-repository JS formatter has known differences                                   | Use Dragino's custom formatter from the decoder repository (§3.2.3)                                                                                               |
| Firmware updater cannot find the target         | Not in download mode or wrong COM port                                                 | Hold PRO, press RST, confirm DO1 LED ON; select the USB-TTL COM port (§6.1)                                                                                       |
| Firmware upload fails part-way                  | Cable/port problem or wrong image                                                      | Re-enter download mode, use a short USB-TTL cable, flash the correct band image; STM32 Loader or CubeProgrammer                                                   |
| Unit behaves like a 3-channel controller        | Decoder or firmware from LT-33222-L                                                    | Confirm the hardware label; the LT-22222-L has no valid DI3/DO3; use the matching decoder                                                                         |
| No OTA update option                            | This model updates through the 3.5 mm program port only                                | Use the wired §6.1 procedure; OTA is not in this manual                                                                                                           |

### Frequently asked questions

**How many inputs and outputs does the LT-22222-L really have?** §1.2 and every payload table say **2 digital inputs, 2 digital outputs, 2 relays, 2 voltage inputs, 2 current inputs**. §1.5's variant table says 3 DI and 3 DO. The connector block has two DI pairs and two DO terminals, and the text repeatedly says DI3/DO3 are invalid on this model. Treat 2 + 2 as the hardware.

**Can I use it with a 24 V supply?** Yes. VIN accepts **7–24 V DC** (§1.2, §2.3), so 24 V is at the top of the range. Keep the supply within the window including ripple, and remember that the relay contacts and NPN outputs switch their own external circuits.

**How do I turn a relay on and off?** There is no AT command. Send downlink `03 01 11` (close RO1, leave RO2), `03 00 11` (open RO1), `03 11 01` (close RO2) or `03 01 00` (RO1 closed, RO2 open). The device sends an uplink acknowledgement after a successful command. A timed pulse uses `05` and a latch time in milliseconds.

**What is `DIDORO`?** One byte in which bits 7–6 are relay states, bits 5–3 are digital inputs (bit 5 is `FIRST` in modes 2–5) and bits 2–0 are digital outputs. `RO=1` closed, `DI=1` high/floating, `DO=1` low.

**Why is the payload 11 bytes no matter what mode I pick?** The application payload is fixed at 11 bytes; the mode decides how those bytes are allocated. In MOD5 the count is only 16 bits because the two voltage fields and one current field have taken the space. `AT+MOD` takes effect after `ATZ`.

**What does `FIRST` mean?** In modes 2–5, bit 5 of the DIDORO byte is `FIRST`, set on the first packet after a join. It is not a DI3 state on this model. Decoders that ignore it still decode the counts correctly.

**How do I count pulses?** Use MOD2 (DI1 + DI2), MOD3 (DI1 plus two currents), MOD4 (DI1 plus AVI1 run-hours) or MOD5 (DI1 plus two voltages and one current). Set `AT+MOD`, `ATZ`, the trigger edge with `AT+TRIG1`/`AT+TRIG2` and the minimum pulse width. In MOD4 the AVI1 counter increments every 60 s based on `AT+VOLMAX`; it is not an edge counter.

**Can the relay be normally closed?** Not directly. §6.8 says the built-in relay is NO and an external relay can implement NC. When powered off the contacts are open (§3.7.5). Firmware v1.6.0+ can save the last closed state and `AT+RODORESET=0` restores it after reset in modes 2–5, but that is not the same as an NC contact during a power failure.

**Is the LT-22222-L battery powered?** No. It requires a **7–24 V DC** supply (§1.2). Idle 4 mA and transmit 34 mA at 12 V. A 12 V sealed battery with a charger can back it, but the manual gives no battery pack or charging circuit.

**What are the relay contact ratings?** **5 A at 250 V AC or 30 V DC** per relay (§1.2). These are contact ratings, not a statement that the terminal block is suitable for a particular installation; enclosure, fusing and creepage remain the system designer's responsibility.

**How do I read the 0–20 mA channel?** Wire the sensor output to ACIx and its supply as the sensor requires; the ACI circuit measures current through an internal shunt. The decoder returns milliamps with 0.001 mA resolution in the JavaScript (payload is 0.01 mA). A two-wire 4–20 mA sensor needs an external loop supply.

**What is `AT+VOLMAX` logic 0 versus 1?** `0` counts when the voltage is **below** the threshold, `1` counts when **above**. Leaving the logic blank means 0 in the AT command but 1 in the downlink example — send the byte explicitly.

**Can I see the device on the serial console after deployment?** Yes, through the 3.5 mm jack and a USB-TTL adapter at 9600 baud, password `123456` by default. `AT+CFG` prints all settings, `AT+DEBUG` prints counting/trigger events, `AT+GETSENSORVALUE=1` requests an uplink. Keep the cable in the panel if field access is likely.

**How do I update firmware?** Use the 3.5 mm cable and STM32 Flash Loader / STM32CubeProgrammer (§6.1). Hold PRO, press RST, confirm DO1 LED on, then flash the correct regional image. The latest version quoted is v1.6.1; the device-repository entry says v1.6.0.

**Where are the ThingsEye steps?** §3.5 and IMG22–33: create a TTS MQTT integration, add ThingsEye with the TSS Community type, paste the uplink and downlink converters, enter cluster host, MQTT username and API key, and check the connection before saving.

**Does it support multicast?** Only with firmware v1.7 or later and a ChirpStack multicast group (§3.6). Set `AT+MULTDADDR`, `AT+MULTNWKSKEY`, `AT+MULTAPPSKEY` and `AT+DISFCNTCHECK=1` on each device.

### Downloads and technical documents

| Resource                          | Link                                                                                                                                                                                                                                                                                                                                  | Purpose                                                                          |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| LT-22222-L documentation          | [https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/lt-22222-l/](https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/lt-22222-l/)                                                                                                                                                      | Official manual: specifications, modes, wiring, AT/downlink reference, FAQ       |
| LT-22222-L product page           | [https://www.dragino.com/products/lora-lorawan-end-node/item/156-lt-22222-l.html](https://www.dragino.com/products/lora-lorawan-end-node/item/156-lt-22222-l.html)                                                                                                                                                                    | Official product page and ordering information                                   |
| Official decoder (TTN/ChirpStack) | [https://github.com/dragino/dragino-end-node-decoder/tree/main/LT22222-L](https://github.com/dragino/dragino-end-node-decoder/tree/main/LT22222-L)                                                                                                                                                                                    | Dragino end-node decoder for FPort 2/5, including the hardware/mode nibble logic |
| Firmware releases                 | [https://github.com/dragino/LT-22222-L/releases](https://github.com/dragino/LT-22222-L/releases)                                                                                                                                                                                                                                      | Firmware images and changelog (v1.6.1 referenced in §6.1)                        |
| Firmware Dropbox folder           | [https://www.dropbox.com/sh/g99v0fxcltn9r1y/AACrbrDN0AqLHbBat0ViWx5Da/LT-22222-L/Firmware?dl=0\&subfolder\_nav\_tracking=1](https://www.dropbox.com/sh/g99v0fxcltn9r1y/AACrbrDN0AqLHbBat0ViWx5Da/LT-22222-L/Firmware?dl=0\&subfolder_nav_tracking=1)                                                                                  | Dragino firmware archive for the LT-22222-L                                      |
| ThingsEye uplink converter        | [https://raw.githubusercontent.com/ThingsEye-io/te-platform/refs/heads/main/Data%20Converters/The\_Things\_Network\_MQTT\_Uplink\_Converter.js](https://raw.githubusercontent.com/ThingsEye-io/te-platform/refs/heads/main/Data%20Converters/The_Things_Network_MQTT_Uplink_Converter.js)                                             | JavaScript converter used in §3.5                                                |
| ThingsEye downlink converter      | [https://raw.githubusercontent.com/ThingsEye-io/te-platform/refs/heads/main/Data%20Converters/The\_Things\_Network\_MQTT\_Downlink\_Converter.js](https://raw.githubusercontent.com/ThingsEye-io/te-platform/refs/heads/main/Data%20Converters/The_Things_Network_MQTT_Downlink_Converter.js)                                         | JavaScript downlink builder used in §3.5                                         |
| STM32 Flash Loader                | [https://www.st.com/content/st\_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/flasher-stm32.html](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/flasher-stm32.html) | ST firmware flashing tool (CubeProgrammer is the current replacement)            |
| Dragino LPS8N gateway             | [https://www.dragino.com/products/lora-lorawan-gateway/item/200-lps8n.html](https://www.dragino.com/products/lora-lorawan-gateway/item/200-lps8n.html)                                                                                                                                                                                | The gateway used in the manual’s LoRaWAN example                                 |
| AT commands and downlinks         | [https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/](https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/)                                                                                                                                                                                                          | Shared DLWS-005 AT command and downlink documentation                            |
| Firmware update guide             | [https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/](https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/)                                                                                                                                                                                                                      | General Dragino firmware-update instructions                                     |
| Troubleshooting index             | [https://wiki.dragino.com/docs/LoRaWAN-Trouble-Shootings/](https://wiki.dragino.com/docs/LoRaWAN-Trouble-Shootings/)                                                                                                                                                                                                                  | Shared Dragino troubleshooting articles (downlink, image upload, US915 join)     |
| LoRaWAN server guide              | [https://wiki.dragino.com/docs/LoRaWAN-Server/](https://wiki.dragino.com/docs/LoRaWAN-Server/)                                                                                                                                                                                                                                        | Server-side registration instructions referenced by §3                           |

### References and validation

**Sources read on 26 December 2026:** the official Dragino documentation page `https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/lt-22222-l/`, sections §1–§11, including the LT-33222-L notice and the shared manual; the Dragino `LT22222-L` decoder in `github.com/dragino/dragino-end-node-decoder`; the OpenELAB retailer workbook row 279 for prices as of 18 December 2026. No hardware testing was performed.

**What was checked:** the terminal tables against §2.2 and the wiring diagrams; the 11-byte layout and bit tables for MOD1–MOD5 against the examples and the decoder; the MOD6 bit masks against the decoder; the downlink byte formats and sample payloads; the FPort 5 field layout against the decoder; the relay and DO polarity against §3.7 and §3.8; the order-code list against §1.3 and §8; the price and SKU columns against the workbook.

**Conflicts and gaps in the official manual, flagged for the reader:**

1. **Channel count** — §1.2 and all payload tables say **2 × DI + 2 × DO**; §1.5's variant table says **3 × DI + 3 × DO + 1 counting port**. §3.7.1 mentions "DI1/DI2/DI3 (For LT-33222-L)" and the LT-33222-L notice explains the shared manual; the LT-22222-L tables say DI3/DO3 are not valid.
2. **Ordering bands** — §1.3 lists CN470, EU433, KR920, US915, EU868, AS923, AU915, RU864, IN865 and MA869; §8 lists EU433, EU868, KR920, CN470, AS923, AU915, US915, IN865 and CN779. NEITHER list contains all the other's bands.
3. **MOD5 byte count** — §3.3.5's note says "four bytes FFFF (hex) = 65535"; 0xFFFF is **two** bytes, and the table and decoder are two bytes.
4. **`AT+VOLMAX` blank logic** — §3.4.2.16 says leaving the logic parameter blank is "considered 0" in the AT table but "considered 1" in the downlink table.
5. **Trigger parameter prose** — §3.4.2.9 and .10 swap the AC2/AV2 low/high labels in the parameter descriptions; the examples and byte layouts are correct.
6. **`AT+TRIG2` description** — §3.4.2.8 says "Set the DI1 port" in the parameter text while the heading/example address DI2.
7. **`AT+RPL` reply byte** — the manual text says "aa indicates whether the configuration has changed: 00 means YES, and 01 means NO", while the screenshot of an invalid configuration returns `00 …`; treat the first byte as an example-specific flag and test.
8. **`AT+TDC` prose** — the AT example "AT+TDC=30000 sets the uplink interval to 30 seconds (30000 milliseconds)" is arithmetically 30 s, but the same row's downlink conversion says 30 dec = `00 00 1E`, which is correct; the child note conflates the units.
9. **Firmware versions** — device-repository entry says **v1.6.0**; §6.1 says the latest image is **v1.6.1**; §3.4.1 cites v1.5.4 for common commands, §3.4.2.13/15 cite v1.6.0 for 4-byte latch/saved state, and §3.6 cites v1.7 for multicast.
10. **Non-standard band names** — decoder uses KZ865, AS923\_1/2/3/4 and MA869; §8 uses CN779. Regional plans differ; confirm the image.
11. **FPort 5** — the manual only shows a screenshot; the field table above comes from the decoder, which should be stated as such.
12. **`AT+DISMACANS`** — the 2-byte state encoding in the downlink description (`21 00 01`) does not match the 1-byte `AT+DISMACANS=<state>` command; the example sets state 1 with two bytes.
13. **No OTA path** — §6 describes firmware update only through the 3.5 mm programming port, unlike sibling products.
14. **Packing data** — package size/weight are printed (§9), but device dimensions and terminal pitch are not.

**Disclaimer.** No hardware testing was performed; values were transcribed from the official documentation and should be confirmed against the current Dragino manual before procurement or deployment.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino LSN50v2 sensor node](dragino-lsn50v2-sensor-node.md) · [Dragino LC04 control cable](dragino-lc04-control-cable.md) · [Dragino LTC1 temperature controller](dragino-ltc1-ltc2-pt100-transmitter.md) · [Dragino LCC01 LoRaWAN controller](dragino-lcc01-lb-ls-load-cell-converter.md) · [Dragino RS485 converter](dragino-rs485-lb-rs485-ln-lorawan-converter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md) · [OpenELAB Wiki home](../../)
