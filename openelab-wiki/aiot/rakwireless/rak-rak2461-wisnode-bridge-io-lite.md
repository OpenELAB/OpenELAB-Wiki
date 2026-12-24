---
keywords:
  - RAK2461 WisNode Bridge IO Lite
  - RAK2461 RS485-DIx4-DOx1
  - RAK2461 RS485-DOx4
  - RAK2461 IO.Box setup
  - RAK2461 Modbus polling
  - RAK2461 payload decoder
  - RAK2461 FPort 10 downlink
  - RAK2461 transparent mode
  - RAK2461 wiring diagram
  - RAK2461 firmware update
  - RAK2461 relay output
  - RAK2461 digital input
  - RAK2461 RS485 gateway
  - WisNode Bridge IO Lite
  - RAK2461 troubleshooting
description: >-
  RAK2461 WisNode Bridge IO Lite guide: RS485-DIx4-DOx1 and RS485-DOx4 variants,
  terminal wiring, IO.Box configuration, LoRaWAN FPorts, Modbus polling,
  transparent modes, downlinks, firmware recovery an
---

# RAK2461 WisNode Bridge IO Lite: RS485, Relay and DI Wiring, IO.Box Setup and LoRaWAN Payloads

{% hint style="info" %}
**Exact model:** RAK2461 WisNode Bridge IO Lite, an industrial LoRaWAN Class C bridge sold in two hardware variants: **RS485-DIx4-DOx1** (one RS485 port, four digital inputs and one relay output; also written `RAK2461-X11`) and **RS485-DOx4** (one RS485 port and four relay outputs; `RAK2461-X01`). The manufacturer store listing uses SKU **214011**. An exact OpenELAB.io SKU, delivered variant and installed firmware were not available for inspection here, so identify the enclosure label and IO.Box Device Type before applying a wiring or channel-specific procedure.

Several RAKwireless sources disagree on small details: the overview lists LoRaWAN 1.0.3/RP001-1.0.3 and 20 dBm while the current datasheet lists 1.0.4/RP002-1.0.3 and 22 dBm; the datasheet frequency list omits CN470 although the overview, store and IO.Box release notes include it; the datasheet says the RS485 port runs at 9600 baud while the store advertises 2,400–115,200 baud and “up to 200” devices against a 32-device datasheet limit. Treat the shipped label, firmware release notes and measured interface as authoritative and verify any exact variant claim before deployment.
{% endhint %}

### Product overview

The **RAK2461 WisNode Bridge IO Lite** is a metal-cased field interface that puts legacy industrial signals onto LoRaWAN. Instead of replacing an RS485 sensor, PLC, relay or dry-contact switch, it connects to the existing wiring, reads or controls the interface locally, and exchanges structured tasks or raw frames with a LoRaWAN network server. It is built around the **RAK3172-T** LoRaWAN module and operates as a **Class C** device, so its receive window remains open whenever it is not transmitting. That makes network-initiated relay changes and remote configuration practical, at the cost of continuous receive-power draw.

![RAK2461 WisNode Bridge IO Lite metal enclosure with terminal blocks and antenna connector](https://images.docs.rakwireless.com/wisnode/rak2461/datasheet/rak2461.png)

_RAK2461 WisNode Bridge IO Lite. The metal enclosure carries two banks of pluggable terminals, a USB Type-C configuration port, Reset control, PWR and Data LEDs, and an RP-SMA LoRa antenna connector. Source: RAKwireless official datasheet._

The product is intentionally narrower than a full PLC or an industrial cellular router:

* It has **one RS485 master port**, not two isolated buses. Up to 32 Modbus devices are documented and wiring practice recommends keeping the bus to **30 m when more than five devices** are attached.
* It provides **four digital inputs and one relay** or **four relays**, depending on variant. A `DOx4` unit cannot be converted into a `DIx4-DOx1` unit by software: the pins do not exist, even though shared firmware allocates channel IDs for both channel types.
* It has **no on-board temperature, analog or pulse inputs**, no Wi-Fi/cellular backhaul and no local control logic editor. Automation and decisions belong in the LoRaWAN application server or a local RS485 master.
* It is a **Class C LoRaWAN end device**, not a gateway. A separate LoRaWAN gateway and network server (TTN, ChirpStack or another LNS) are required.
* It is rated **IP31** for use inside an enclosure or protected cabinet. It is not an outdoor enclosure despite its industrial terminals and wide supply range.

The shortest mental model is: **RS485 Modbus master + four DI and one relay, or four relays + LoRaWAN Class C radio**, configured over USB Type-C with the **IO.Box** desktop application. IO.Box is also the onboarding and codec generator for The Things Stack v3 and ChirpStack v4.

#### What the two hardware variants contain

| Variant marking   | Ordering shorthand | Physical interfaces                                                                                                                  | Best fit                                                                                                                            | Key limit                                                                                                                      |
| ----------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `RS485-DIx4-DOx1` | `RAK2461-X11`      | 1× RS485 master; 4× photocoupler DI; 1× changeover relay (NO/COM/NC); 12 V/500 mA and 5 V/500 mA auxiliary outputs; Vout passthrough | Modbus sensors plus dry-contact alarms, switches, gate status or PIR contacts, with one relay for a siren, valve, contactor or lock | One relay only; DI is dry-contact by default; no isolation rating for field-to-logic beyond the published photocoupler wording |
| `RS485-DOx4`      | `RAK2461-X01`      | 1× RS485 master; 4× changeover relays (NO/COM/NC); 12 V/500 mA auxiliary output; Vout passthrough                                    | Four remotely switched loads, two-wire valve/contactor banks, irrigation zones or relay-only retrofits                              | No physical DI terminals; relay contact ratings and load type still apply                                                      |

![RAK2461 package contents including device, antenna, power adapter, USB cable and terminal blocks](https://images.docs.rakwireless.com/wisnode/rak2461/quickstart/package-inclusions1.png)

_RAK2461 wall-mount package contents: one Bridge IO Lite, LoRa antenna, power adapter, USB Type-C cable, screw kit, one 4-pin and two 8-pin terminal blocks. The DIN-rail package substitutes a DIN mounting kit for the screw kit. Source: RAKwireless quick start guide._

The wall-mount box includes the antenna, power adapter, USB cable, screw kit and pluggable terminal blocks. The DIN-rail option includes a DIN mounting kit instead of the wall screw kit. Confirm that the delivered box has the terminal blocks and region-correct antenna; the power adapter's plug type and input voltage may vary by destination, and a 9–24 VDC field supply is recommended whenever sensors must be powered during bench work.

### Applications and design intent

| Deployment problem                                                                 | RAK2461 role                                                                                                                                    | What must be verified                                                                                                                     |
| ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Read a Modbus RTU temperature, humidity, soil, flow, power or water-quality sensor | Poll by address/function/register and publish parsed values on LoRaWAN                                                                          | Exact 9600-baud support, register map, byte order, scaling, data type and sensor code; CRC and bus termination                            |
| Link an existing RS485 PLC or controller to a remote application server            | Use **Polling Transparent Mode** to preserve the original Modbus response, or **Passive Transparent Mode** to become a raw bidirectional bridge | Which side is Modbus master; frame timing; maximum LoRaWAN payload; fragmentation and server-side parser                                  |
| Report a dry-contact door, float, PIR, relay or machine state                      | Enable DI channels, set debounce and reporting interval, decode channel/state uplinks                                                           | Contact wet/dry compatibility, COM polarity, 5 V maximum input, whether an external supply is used                                        |
| Switch a contactor, lock, light, valve or alarm                                    | Drive the relay through IO.Box, FPort 1 or the generated downlink codec                                                                         | Relay contact rating, inrush, inductive suppression, fail-open/fail-closed wiring, whether the auxiliary power output can source the load |
| Add remote control to an otherwise unconnected asset                               | Pair with a RAK LoRaWAN gateway and TTN v3, ChirpStack v4 or private LNS; deploy one-click onboarded codecs                                     | Gateway band and sub-band, network server coverage, downlink scheduling, Class C power budget                                             |
| Replicate a proven installation across many cabinets                               | Save an IO.Box **Profile**, export/import polling-task files and onboard devices in bulk                                                        | Only identical models with identical interface and connected sensor types can share a profile                                             |

The RAK2461 is not a substitute for safety-rated interlocks, explosion-proof barriers, surge-rated process I/O or a hard-wired emergency stop. A relay command over LoRaWAN is subject to network latency, queueing, downlink duty-cycle limits and RF loss. Use it for supervisory control where a defined safe state is acceptable during communications loss, and retain independent fail-safe protection for anything that can injure people or damage equipment.

![RAK2461 top view showing power, RS485, digital input and output terminal locations](https://images.docs.rakwireless.com/wisnode/rak2461/datasheet/rak2461_top.png)

_RAK2461 top-side terminal layout. Wire only with power isolated, confirm variant-specific pin labels on the enclosure and use the pluggable blocks supplied for the delivered model. Source: RAKwireless datasheet._

### Family position and related RAKwireless products

RAKwireless groups the RAK2461 with the **WisNode Bridge IO** family and with the **RAK2470 WisNode Bridge Serial Prime**. Product-level documentation is shared for RS485 transparent transmission and remote downlink commands, but interface availability differs by model. The RAK2470 is an RS485-only bridge; the RAK2462 is a broader analog/RTD family described as coming soon in the reviewed remote-configuration page and should not be assumed to share mechanical or channel details with the RAK2461. Functional profiles and generated codecs may look similar across the family, so verify the Device Type before applying any downloaded payload script.

### Exact hardware, electrical and environmental specifications

The RAK2461 datasheet is the main source for the following figures. Where the store, overview, quick start or release notes disagree, the relevant correction is stated with the value instead of combining incompatible claims.

| Parameter               | RAK2461 documented value                                                                                                            | Practical implication                                                                                                                             |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Core module             | RAK3172-T                                                                                                                           | Same RAK3172 family used across many RAK LoRaWAN nodes; firmware update for the complete IOBox image, not a bare RAK3172 module                   |
| Protocol                | LoRaWAN 1.0.4, RP002-1.0.3 per current datasheet; overview says 1.0.3/RP001-1.0.3                                                   | Use the datasheet/IO.Box release note for firmware-specific behaviour and confirm the LNS regional parameters revision                            |
| LoRaWAN class           | Class C                                                                                                                             | Continuous receive window; network downlinks can be queued when device is powered and joined, but power draw is continuous                        |
| Regional bands          | EU868, IN865, RU864, US915, AU915, KR920, AS923-1/2/3/4 in datasheet; CN470 also listed in overview, store and v2.3.3 release notes | Match the exact firmware and IO.Box band selector; never infer regional support from a generic “all bands” marketing line                         |
| Transmit power          | 22 dBm maximum per datasheet; overview/store marketing lists 20 dBm                                                                 | Local EIRP rules, antenna gain and cable loss determine permitted settings; do not drive a 22 dBm claim into a regulatory limit                   |
| Antenna                 | One external omnidirectional LoRa antenna on RP-SMA                                                                                 | Use the supplied band-correct antenna or an equivalent; check connector torque and weather-shelter clearance                                      |
| RS485                   | One master port, 9600 baud per datasheet; carrying capacity up to 32 devices; 30 m recommended above five devices                   | Datasheet is authoritative for firmware/port limits; store's 2,400–115,200 baud and “200 devices” claims need confirmation in the installed build |
| RS485 protection        | 18 kV HBM, 13 kV IEC 61000-4-2 contact discharge, 4 kV IEC 61000-4-4 EFT                                                            | Protects the transceiver from specified transient tests, not from a direct lightning strike or field mis-wiring                                   |
| Power input             | 9–24 VDC stable supply on Vin/GND; USB Type-C 5 V for configuration                                                                 | USB can run the controller and radio for setup but **does not power sensors connected to Vout**; connect field supply for sensor tests            |
| Vout passthrough        | 9–24 V depending on Vin; MCU-controlled                                                                                             | This is not a regulated output; its voltage follows the input and must match the connected sensor                                                 |
| Fixed auxiliary outputs | 12 V / 500 mA on both variants; 5 V / 500 mA on the DIx4-DOx1 variant                                                               | Enable the correct output in IO.Box System before powering the load; these are small auxiliary rails, not contact outputs                         |
| Relay contacts          | 1 changeover relay on DIx4-DOx1 or 4 on DOx4, each NO/COM/NC; datasheet ratings DC 30 V / 3 A and AC 250 V / 3 A                    | Datasheet summary also says “maximum voltage 240 V”; use 250 V only where the detailed contact rating and local standard permit                   |
| Digital inputs          | Four photocoupler inputs on DIx4-DOx1; **dry contact by default**; maximum input 5 V; COM to negative pole; wet contact on request  | Do not apply 12 V or 24 V directly to a dry-contact input; a wet-contact build or an external interface is required                               |
| Rated power             | DI variant 1 W; DO relay variant 2 W (device-only values)                                                                           | Add sensor/load current and power-adapter losses when sizing the 9–24 V supply                                                                    |
| Enclosure               | Metal; 93.6 × 100.3 × 24 mm; IP31; wall or DIN-rail mounting                                                                        | Use a protected cabinet; IP31 is not dust-tight or water-immersion rated                                                                          |
| Environment             | Operating and storage −20 to +70 °C; 0–90% non-condensing humidity                                                                  | Keep below dew point, provide cabinet ventilation and avoid direct solar heating                                                                  |
| Configuration interface | USB Type-C                                                                                                                          | Use a data-capable USB cable and no competing serial application                                                                                  |
| Indicators and reset    | PWR LED steady when system works; Data LED flickers during transfer; physical Reset button                                          | PWR is MCU-controlled, so a dead supply and a halted controller can look different only after measurements                                        |
| Configuration software  | IO.Box for Windows and macOS; Linux listed as not yet available in the reviewed pages                                               | Use IO.Box for LoRaWAN, RS485 tasks, DI/DO, codec generation and firmware update                                                                  |

#### Source conflicts you must resolve before relying on a number

| Topic                                 | What the sources say                                                                                                               | Safe engineering reading                                                                                                            |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| LoRaWAN stack and regional parameters | Overview: 1.0.3 and RP001-1.0.3. Datasheet: 1.0.4 and RP002-1.0.3.                                                                 | Use the current datasheet and installed firmware version. Set the LNS device profile to match the firmware, not the older overview. |
| Maximum TX power                      | Datasheet: 22 dBm. Overview/store: 20 dBm.                                                                                         | Treat 22 dBm as the module capability only; set power for local EIRP limits and antenna configuration.                              |
| CN470                                 | Present in overview/store and IO.Box v2.3.3 release note; absent from datasheet frequency list.                                    | Confirm CN470 on the exact unit and firmware before ordering or designing a CN470 deployment.                                       |
| RS485 baud and node count             | Datasheet: 9600 baud, 32 devices. Store: 2,400–115,200 baud and “up to 200 Modbus devices.”                                        | Design to 9600/32 unless RAK confirms a newer build. Test the physical bus and packet timing at 32 nodes before expanding.          |
| Relay maximum voltage                 | Detailed contact rating: AC 250 V / 3 A. Summary line: “maximum voltage is 240 V.”                                                 | Use 240 V as the conservative summary limit for mains planning and 250 V only where the detailed rating is permitted.               |
| DI example label                      | DI guide text says “After enabling DI2” while the wiring and later quick start use DI4.                                            | Treat the wording as an editorial error; enable the physical channel wired on your unit.                                            |
| Store onboarding wording              | Store advertises one-click ChirpStack onboarding with other platforms planned; current IO.Box docs cover ChirpStack v4 and TTN v3. | The software feature set may be newer than the product page; read the IO.Box version and release notes.                             |

### Hardware layout, terminals and power architecture

The RAK2461 has two separated electrical domains that must not be confused: the logic/sensor interface and the relay contacts. The RS485 bus, digital inputs, auxiliary DC outputs and supply input are low-voltage interface circuits. The `NO`, `COM` and `NC` relay terminals are dry contacts that can switch a separate load circuit within their published rating. A relay contact does not source voltage by itself, and enabling a DO channel in software does not energise a load unless the external circuit is correctly wired through the contact.

![RAK2461 top view showing indicators, USB Type-C console, Reset button, power terminals and antenna connector](https://images.docs.rakwireless.com/wisnode/rak2461/datasheet/rak2461_top.png)

_RAK2461 top view: console USB Type-C, Reset button, status LEDs, supply terminals and RP-SMA antenna connector. Source: RAKwireless official datasheet._

#### Terminal map and variant-specific wiring

| Function                 | `RS485-DIx4-DOx1` (`RAK2461-X11`)                 | `RS485-DOx4` (`RAK2461-X01`)                      | Wiring rule                                                                                 |
| ------------------------ | ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| LoRa antenna             | `ANT` / RP-SMA                                    | `ANT` / RP-SMA                                    | Fit the correct-band antenna before power-up and torque the connector hand-tight            |
| Supply input             | `Vin`, `GND`                                      | `Vin`, `GND`                                      | Regulated 9–24 VDC; observe polarity and current headroom                                   |
| Controlled sensor supply | `Vout`, `GND`                                     | `Vout`, `GND`                                     | Pass-through of `Vin`, MCU-switched; never assume regulation                                |
| Fixed 12 V rail          | `12V_Out`, `GND`                                  | `12V_Out`, `GND`                                  | 12 V / 500 mA maximum; enable in IO.Box → System                                            |
| Fixed 5 V rail           | `5V_Out`, `GND`                                   | Not present                                       | 5 V / 500 mA maximum; only on the DIx4-DOx1 hardware                                        |
| RS485 bus                | `RS485_A`, `RS485_B` plus signal ground reference | `RS485_A`, `RS485_B` plus signal ground reference | A to A/D+, B to B/D−; verify the sensor's naming convention and add common reference ground |
| Digital inputs           | `DI1`–`DI4`: each `IN` and `COM`                  | Not present                                       | Dry contact by default; maximum 5 V; `COM` to the negative reference                        |
| Relay outputs            | One `DO`: `NO`, `COM`, `NC`                       | Four `DO`: `DO1`–`DO4`, each `NO`, `COM`, `NC`    | Dry changeover contacts; use only within the contact rating                                 |
| Console                  | USB Type-C                                        | USB Type-C                                        | Data-capable cable; configuration power only, not a field supply                            |

![RAK2461 bottom terminal view for the RS485-DOx4 variant](https://images.docs.rakwireless.com/wisnode/rak2461/datasheet/rak2461_bottom_1.png)

_RAK2461 `RS485-DOx4` bottom interfaces: one RS485 port, four relay changeover contacts, 12 V auxiliary output, supply and ground. Source: RAKwireless official datasheet._

![RAK2461 bottom terminal view for the RS485-DIx4-DOx1 variant](https://images.docs.rakwireless.com/wisnode/rak2461/datasheet/rak2461_bottom_2.png)

_RAK2461 `RS485-DIx4-DOx1` bottom interfaces: one RS485 port, four photocoupler digital inputs, one relay, 5 V and 12 V auxiliary outputs, supply and ground. Source: RAKwireless official datasheet._

The diagrams and labels on the physical unit are authoritative for terminal order. The two variants share an enclosure and firmware image but expose different terminal blocks. The four relays on the `DOx4` variant occupy the terminal positions that carry the digital inputs and single relay on the `DIx4-DOx1` variant. Never land a field wire by assuming the same terminal number means the same signal across both models.

#### Mounting, enclosure and environmental constraints

The unit is designed for wall or DIN-rail installation:

![RAK2461 wall-mount dimensions and screw positions](https://images.docs.rakwireless.com/wisnode/rak2461/quickstart/mounting_wall_1.png)

_Wall mounting uses two screws through the enclosure flanges. Source: RAKwireless quick start guide._

![RAK2461 DIN-rail clip installation](https://images.docs.rakwireless.com/wisnode/rak2461/quickstart/mounting_din_3.png)

_DIN-rail installation: attach the clip with two M3 × 6 countersunk screws, then clip the unit to the rail. Source: RAKwireless quick start guide._

The enclosure is metal and **IP31**. That rating is suitable for a clean control cabinet, not a wash-down area, outdoor pole or dusty factory floor without an additional protective enclosure. Keep at least the connector and antenna clearance needed for the RP-SMA bend radius, route field wiring through cable glands into an IP-rated cabinet, and maintain separation between mains relay wiring and the RS485/low-voltage harness. The operating range is −20 to +70 °C at 0–90% non-condensing humidity; solar loading inside a sealed cabinet can push the unit well above ambient, so measure interior temperature rather than relying on the outdoor forecast.

The USB Type-C port is for configuration. It can power the MCU and radio during bench work, but it does **not** power sensors on `Vout`. A sensor that requires field power needs a stable 9–24 V supply on `Vin`, with the voltage chosen to match both the sensor and any auxiliary output being used. `Vout` tracks `Vin`; if the supply is set to 24 V, `Vout` is approximately 24 V when enabled, regardless of the load's stated 12 V requirement. The fixed 5 V and 12 V outputs are independent auxiliary rails with a 500 mA ceiling each and must be enabled explicitly in the System tab.

#### Power budgeting and safe load switching

The RAK2461 itself is documented at roughly 1 W for the DI variant and 2 W for the DO relay variant. That is not the whole supply requirement. Add the current drawn by every sensor from `Vout`, `5V_Out` and `12V_Out`, all enabled relays' coil/control overhead, adapter inefficiency and a margin for startup and simultaneous relay changes. The 500 mA auxiliary ratings are maxima, not a recommendation to run at 100% continuously in a hot cabinet.

A relay contact is a switch, not a power source. For a DC load, wire the source through the load and the `COM`–`NO` (or `COM`–`NC`) path so that the common and the chosen throw complete the circuit. For an AC load, interrupt the live conductor through the contact and keep the protective earth continuous. The published contact rating is **30 VDC / 3 A and 250 VAC / 3 A** in the detailed interface table, while a summary line says "maximum 240 V." Treat 240 VAC as the conservative planning ceiling where local standards and the detailed rating permit it. Inductive loads such as solenoids, contactors and motors can create arcing and voltage spikes; use a suitably rated external snubber or flyback network, and do not exceed the contact rating. A relay rated 3 A does not mean a 3 A inductive motor can be started directly.

### Install IO.Box and establish the local session

IO.Box is RAKwireless's Windows/macOS desktop tool for the WisNode Bridge family. It discovers the device on USB, edits interfaces and LoRaWAN settings, creates codecs, onboards to supported network servers and performs firmware maintenance. Linux support is listed as "coming soon" in the reviewed RAK2461 quick start, so do not plan a native Linux configuration station yet.

![IO.Box download page layout for the RAK2461](https://images.docs.rakwireless.com/wisnode/rak2461/quickstart/iobox-get-started.png)

_IO.Box get-started view. Connect the RAK2461 over USB Type-C, click **Connect Device**, then choose the discovered unit by model and EUI. Source: RAKwireless quick start guide._

#### Install, connect and identify the unit

1. Download IO.Box from the [official download page](https://docs.rakwireless.com/product-categories/software-tools/io-box/download-io-box) or install the Microsoft Store/macOS App Store build linked in the downloads section below.
2. Power the RAK2461 with a stable 9–24 VDC supply for any test that needs `Vout` or field I/O, or use USB Type-C for a configuration-only bench session.
3. Connect a data-capable USB Type-C cable. Close serial terminals, Arduino monitors and any other program holding the COM port.
4. Open IO.Box and click **Connect Device**. The dashboard should list the model and EUI; click **Connect** next to the intended RAK2461.
5. Confirm the model/variant shown in the device information matches the enclosure label. IO.Box may display a base RAK2461 model while the hardware capability is reported through ATC+CAP; channel availability is the reliable indicator.
6. Record the Device EUI, hardware version, firmware version and serial number before changing settings.

If IO.Box reports **No device detected**, first change the USB cable (charge-only cables are common), try another USB port, and confirm the correct COM port appears. Check that the RAK2461 is actually powered: the PWR LED is MCU-controlled, so on a USB-powered unit it should be steady. If another program holds the port, close it and reconnect. The v2.3.3 IO.Box release adds clearer connection-failure guidance for exactly this step.

#### Understand profiles, codecs and the console

The **Integration** page can onboard a device to ChirpStack v4 or The Things Stack and generate JavaScript uplink decoders and downlink encoders. A critical operational rule is that the generated decoder is tied to the current task and channel configuration. It must be updated whenever you switch between Parsing Mode and Polling Transparent Mode, rename or change a task's sensor type/unit, add a task or delete a task. Use **Update Decoder** after those edits and paste the regenerated script into the network server. A stale decoder will still receive bytes but will label or scale them incorrectly.

**Profiles** save a verified device configuration for deployment to additional identical units. The documentation explicitly limits bulk deployment to identical Bridge IO models, identical interface types and identical connected sensor types. Do not export a `DOx4` profile and apply it to a `DIx4-DOx1`, or apply a Modbus task set built for one sensor family to a different register map. Use profiles as a controlled template, not as a substitute for commissioning each site.

The **Console** and serial log are the fastest way to confirm a reboot, downlink reception or task error. A confirmed LoRaWAN downlink only proves MAC-layer reception; it does not prove that a relay changed, a Modbus write succeeded or a task was accepted. Always verify execution by reading the state back or observing a response uplink.

### Onboard RAK2461 to LoRaWAN

The RAK2461 is a **Class C** end device. Class C keeps the receive window open except while transmitting, so downlinks are available without waiting for a Class A uplink slot. This is necessary for remote relay control and configuration but increases idle power draw. The device still needs a LoRaWAN gateway and a network server; it has no gateway function.

![RAK2461 LoRaWAN configuration tab in IO.Box](https://images.docs.rakwireless.com/wisnode/rak2461/quickstart/lorawan-tab1.png)

_IO.Box LoRaWAN Configuration tab: status, Device EUI, region, sub-band, activation mode, Application EUI, Application Key, Class C, confirmed mode and ADR. Source: RAKwireless quick start guide._

#### Choose region, activation mode and radio settings

| Setting             | Recommended starting point                                                                                                 | What to check                                                                                                                                       |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Region              | Exact deployment band and country plan                                                                                     | Do not select a band because the hardware is "global"; select the permitted regional plan and verify the antenna band                               |
| Sub-band            | Match the gateway and network server exactly                                                                               | US915/AU915 use sub-band selection; a mismatch produces join requests on channels the gateway does not serve                                        |
| Public Network Mode | ON for TTN, ChirpStack and other public/standard networks; OFF only for a private LoRaWAN network using private sync words | Follow the network server's sync-word and public-network requirements                                                                               |
| Join Mode           | OTAA for normal deployment; ABP only where session-key provisioning is controlled                                          | OTAA derives fresh session keys; ABP skips the join exchange and needs DevAddr/NwkSKey/AppSKey                                                      |
| Class               | Class C                                                                                                                    | Required for the documented remote-control workflow                                                                                                 |
| Confirmed Mode      | OFF initially; ON only when acknowledgment and retry traffic are acceptable                                                | Confirmed uplinks consume airtime and can trigger retries and downlink congestion                                                                   |
| ADR                 | ON for stationary, well-covered installations; OFF for field testing or rapidly changing links                             | With ADR ON, IO.Box automatically uses two tasks per uplink; with ADR OFF, set DataRate, Tx Power Level and Max Number of Tasks per Uplink manually |
| LBT                 | Enable where required by KR920 or AS923 deployments                                                                        | Configure RSSI threshold and scan time; LBT is not a substitute for regional duty-cycle compliance                                                  |
| DataRate / Tx Power | Automatic under ADR; manual only when ADR is OFF                                                                           | A lower Tx Power Level number means higher power; level 0 is maximum permitted power                                                                |

OTAA needs a **JoinEUI/Application EUI**, **DevEUI** and **AppKey**. Copy them exactly; one wrong character yields a JoinRequest with no JoinAccept. ABP bypasses the join but requires matching **DevAddr**, **NwkSKey** and **AppSKey** on the device and network server, and frame counters must be managed consistently. For a production fleet, prefer OTAA and a per-device AppKey.

The installed firmware version matters. Current RAK2461 firmware is documented on LoRaWAN 1.0.4 and RP002-1.0.3, while the older overview still mentions 1.0.3/RP001-1.0.3. Set the network server's MAC version and regional-parameters revision to match the firmware build, not the oldest web page. The RAK2461 is not a RAK2470: the v2.3.3 notes list a RAK2470 stack downgrade to 1.0.3 while keeping RAK2461 on its own compatibility lane.

#### One-click onboarding to TTN v3 and ChirpStack v4

The Integration page automates server-side device registration and codec installation. It needs a gateway already connected to the same LNS and using the same regional band. Prepare an API key with the permissions required to create an application and register a device; the key is shown once by the network server and should be stored in a password manager.

For **The Things Stack / TTN v3**:

1. Open **Integration → The Things Stack** and click **Onboard to The Things Stack Server**.
2. Create a new server entry if needed. Enter a display name, the regional server address (the documentation example is `eu1.cloud.thethings.network`), default port `1884`, your user ID and a personal API key.
3. Select the server, create an application, then confirm the device-registration dialog with the RAK2461's DevEUI and AppKey already populated.
4. Apply the configuration to the device so it starts joining. The device should appear under the application's end devices.
5. If automatic codec installation is not used, open **Copy Uplink Decode Script** and **Copy Downlink Encode Script**, then paste them into the device's **Payload formatters → Custom JavaScript formatter**. Save changes.
6. After modifying polling tasks or transmission mode, return to IO.Box and click **Update Decoder** so the TTN formatter matches the new payload definitions.

For **ChirpStack v4**:

1. Open **Integration → ChirpStack v4** and choose **Onboard to ChirpStack Server**.
2. Add the server address, default port `9480`, authentication method (API key is the documented example), the API key and tenant name.
3. Create the application, register the RAK2461, and confirm that the DevEUI and keys match.
4. If a codec is required manually, use **Copy Encode/Decode Script**, open the device profile's **Codec** tab, choose **JavaScript functions**, paste the script and submit.
5. Use **Update Decoder** after every RS485 task, sensor-type or transmission-mode change.

The store page still says ChirpStack onboarding is available and other platforms are planned, while the current IO.Box documentation covers both ChirpStack v4 and TTN v3. Treat the installed IO.Box version and the Integration menu as the actual feature set.

#### Manual registration and first-join verification

Manual registration is straightforward but less error-prone when you record the exact values first:

1. In IO.Box, set the region, sub-band, OTAA/ABP mode, Class C and Public Network Mode, then save.
2. In the LNS, create or select the application and add an end device with the RAK2461 DevEUI, JoinEUI and AppKey. Choose LoRaWAN 1.0.4/RP002-1.0.3 for current firmware and Class C.
3. Set the gateway and device to the same regional sub-band. For US915/AU915, confirm the sub-band number, not merely the band name.
4. Power the device near the gateway and wait for a JoinRequest. A successful join appears in both the LNS and IO.Box's LoRaWAN status.
5. Watch for the **FPort 3 instant configuration uplink** immediately after activation, then enable a simple DI or RS485 task and verify a normal application uplink on FPort 1.
6. Send a harmless read-only downlink, such as an FPort 10 configuration read, and confirm a response before testing relay switching or Modbus writes.

#### Decode the instant configuration uplink on FPort 3

After an OTAA Join Accept or ABP initialisation, RAK2461 automatically sends an 11-byte configuration summary on **FPort 3**. It is separate from normal application data and does not wait for the first polling interval. This is the quickest way to confirm which band and how many channels are enabled.

Example payload: `12 01 01 00 00 24 6F 05 03 00 00`.

| Byte | Value         | Meaning                                                                                                                  |
| ---- | ------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 0    | `0x12`        | Protocol vendor identifier                                                                                               |
| 1    | `0x01`        | Protocol version                                                                                                         |
| 2    | `0x01`        | Configuration-uplink message type                                                                                        |
| 3–6  | `00 00 24 6F` | Last four bytes of the DevEUI                                                                                            |
| 7    | `0x05`        | Region code: 1 CN470, 2 RU864, 3 IN865, 4 EU868, 5 US915, 6 AU915, 7 KR920, 8 AS923-1, 9 AS923-2, 10 AS923-3, 11 AS923-4 |
| 8    | `0x03`        | Number of enabled Modbus polling tasks                                                                                   |
| 9    | `0x00`        | Number of enabled DI channels                                                                                            |
| 10   | `0x00`        | Number of enabled DO channels                                                                                            |

The example therefore says: RAK2461, region US915, three Modbus tasks enabled, no DI and no DO enabled. If the byte count is not 11 or byte 2 is not `01`, check that the decoder is reading FPort 3 and not a normal FPort 1 task payload. The instant uplink reports counts, not the full register map; for configuration values use the FPort 10 read commands described below.

### RS485 and Modbus RTU configuration

The RS485 port is a single Modbus RTU master. It can poll sensors, energy meters, PLC I/O and other Modbus slaves, or pass raw frames in transparent modes. It is not a Modbus gateway with multiple independent buses and it does not perform protocol conversion beyond the documented parsing layouts.

![RK520-02 soil sensor connected to RAK2461 with independent sensor power](https://images.docs.rakwireless.com/wisnode/rak2461/rs485-device-configuration-guide/rs485-wiring-diagram1.png)

_RS485 wiring with an independently powered sensor: A/B differential pair to `RS485_A`/`RS485_B`, sensor supply from its own source. Source: RAKwireless RS485 configuration guide._

![RK520-02 sensor powered from the RAK2461 Vout with external Vin supply](https://images.docs.rakwireless.com/wisnode/rak2461/rs485-device-configuration-guide/rs485-wiring-diagram2.png)

_RS485 wiring with the sensor powered from `Vout`: connect the external 9–24 V supply to `Vin` and enable `DC Vout Output` in IO.Box. Source: RAKwireless RS485 configuration guide._

#### Bus wiring, topology and practical limits

Use twisted-pair cable for A/B, keep the pair together, and connect a common signal reference where the sensor provides one. Match the sensor's naming: some devices call the pair `A/B`, others `D+/D−` or `DATA+/DATA−`. Reversed A/B is the most common cause of "no response." Add surge/ESD protection at the cabinet boundary if the cable leaves the building, and keep RS485 away from mains and relay-switched loads.

The datasheet specifies **9600 baud** and up to **32 devices**, with a recommended maximum bus length of **30 m when more than five devices are connected**. The store page advertises 2,400–115,200 baud and "up to 200 Modbus devices," but those figures are not in the reviewed datasheet. For a conservative design, start at 9600 baud, use a single daisy-chained trunk (no star), fit 120 Ω termination at both physical ends when the cable is long or the baud rate is high, and keep the node count within 32 until RAK confirms the higher claim for the exact build. Many sensors have their own termination jumper; having three terminations on a short bus is as problematic as having none.

The RAK2461's transceiver has published protection of 18 kV HBM, 13 kV IEC 61000-4-2 contact discharge and 4 kV IEC 61000-4-4 electrical fast transient. Those are component-level immunity figures, not a licence to route unshielded RS485 alongside VFDs or lightning conductors. Shield, separate and bond at the cabinet entrance.

#### Configure the RS485 interface

1. Connect the RAK2461 to IO.Box.
2. Open **RS485** and set **Baudrate**, **Databits** (7 or 8), **Stopbits** (1 or 2) and **Parity** (None/Even/Odd) to match the slave exactly.
3. Choose **Transmission Mode**. Parsing Mode is the default for structured sensor uplinks; Polling Transparent Mode sends raw poll responses; Passive Transparent Mode forwards unsolicited RS485 data.
4. Observe **Max Payload Size (byte)**. It is read-only and calculated from the regional data rate; it applies only to the transparent modes. Frames larger than this limit are discarded or, in Passive Transparent Mode, may be split by the bridge.
5. Click **Save**. A serial setting change does not rewrite the sensor's configuration; it only changes how the RAK2461 talks to it.

![IO.Box RS485 interface configuration panel](https://images.docs.rakwireless.com/software-tools/io-box/rs485interfaceconfiguration.png)

_IO.Box RS485 interface panel: serial parameters, transmission mode and read-only maximum payload size. Source: RAKwireless IO.Box documentation._

The **Use Reference Address** switch changes how register addresses are entered. When ON, IO.Box accepts the PLC-style reference notation from the sensor manual; when OFF, it uses the zero-based Modbus offset. Get this wrong by one and a sensor appears dead or returns the adjacent register. The v2.3.3 release fixed an edge case where setting the register address to 0 under this option refreshed to 65536, so update IO.Box before commissioning zero-based register maps.

#### Add a parsed polling task

A polling task describes one Modbus request and one decoded value. In **Modbus Poll Task**, click **+ Add** and fill:

| Field            | What to enter                                                                                                       | Example                         |
| ---------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| Channel ID       | User-assigned identifier included in the uplink                                                                     | `01` or a project-specific code |
| Name             | 4–15 characters, human-readable                                                                                     | `SoilTemp`                      |
| Device Address   | Modbus slave address 1–254, entered in decimal even if the manual shows hex                                         | `1`                             |
| Function Code    | Read Holding (0x03), Read Input (0x04), Read Coil (0x01), Read Discrete Input (0x02), or a supported write function | `0x03`                          |
| Register Address | Target register in the selected reference convention                                                                | `0x0000`                        |
| Quantity         | Number of registers/coils; for standard numeric types this follows the data type                                    | 1 or 2                          |
| Data Type        | Endianness/format, e.g. INT16\_BE, UINT16\_BE, FLOAT (ABCD/CDAB/DCBA), Bit Values or Modbus ADU                     | `INT16_BE`                      |
| Scale            | Multiplier applied to the raw value; only in Parsing Mode                                                           | `0.1`, `1`, `1000`              |
| Sensor Type      | Unit/category used for interpretation and decoder generation                                                        | `Temperature`                   |
| Interval         | Polling period, 5–86,400 s                                                                                          | `60`                            |
| Enable           | Activate the task                                                                                                   | ON                              |

The exact data-type choices in IO.Box include signed and unsigned 16/32-bit integers in big-endian, little-endian and mixed word order, three IEEE-754 float byte orders, bit values and `Modbus ADU` for raw binary. A Modbus register is 16 bits. A 32-bit value normally occupies two registers; a float is four bytes/four characters and can be ordered ABCD, CDAB or DCBA. Do not use host endianness assumptions. If a temperature reads 2.05 instead of 20.5 or 5120 instead of 20.5, suspect scale and word order before suspecting the sensor.

For function codes `0x03` and `0x04`, the device can set Quantity automatically from the data type: 16-bit values use one register, 32-bit integers and floats use two. For coils and discrete inputs, use a bit-oriented data type and set quantity manually. Bit-level packing is implementation-dependent in the generic table, so confirm the actual response against the datasheet rather than packing unrelated coils blindly.

Click **Check** before saving. IO.Box shows the generated **Read Request**, the slave's **Read Response**, the parsed **Read Value** and the **Uplink Data** that will be sent. If the request appears but no response comes back, the RS485 electrical layer, slave address, baud/parity or wiring is wrong. If a response appears but the value is wrong, the register, quantity, data type, word order or scale is wrong. Save only after the displayed value matches an independent reference (the sensor's display, another Modbus master or a known test value).

For a raw binary task, choose `Modbus ADU` and the `Raw Data in Binary (Modbus ADU)` sensor type. This is useful when the application server should decode a proprietary frame while the RAK2461 still initiates polling. If you need every byte of the full Modbus response instead of the parsed value, consider **Polling Transparent Mode** instead; it is purpose-built for that use and avoids forcing a binary ADU through the Parsing Mode value encoder.

#### Expected parsed uplinks and a practical decoder

The official example shows three parsed sensor uplinks for the RK520-02:

| Task                    | Bytes in the documented example | Raw value           | Scaled/interpreted value      |
| ----------------------- | ------------------------------- | ------------------- | ----------------------------- |
| Temperature             | `01 67 00 CB`                   | 0x00CB = 203        | 20.5 °C with scale 0.1        |
| Relative humidity       | `02 70 01 24`                   | 0x0124 = 292        | 29.2% with scale 0.1          |
| Electrical conductivity | `03 7F 00 00 DE A8`             | 0x0000DEA8 = 57,000 | 57.000 µS/cm with scale 0.001 |

The layout is `[Channel ID][Sensor Type][Value...]`. The value width depends on the selected data type and sensor type; the generated IO.Box decoder is the authoritative mapping for your task configuration. Do not hard-code the example byte lengths across unrelated sensors. A simple manual decoder for the three 16-bit/32-bit examples would read the first byte as the task channel, the second as the sensor type, and the remaining bytes as a big-endian integer divided by the task's scale. Preserve the default scale of 1 when no scaling is required.

![RAK2461 LoRaWAN uplink poll task overview](https://images.docs.rakwireless.com/wisnode/rak2461/rs485-device-configuration-guide/lorawan-poll-tasks.png)

_IO.Box poll-task overview and generated uplink preview. Validate each task with **Check** before saving. Source: RAKwireless RS485 configuration guide._

One subtlety: the IO.Box decoder generator depends on the task's name, sensor type, unit, enabled state and transmission mode. If you rename `SoilTemp` or change its sensor type, the uplink bytes may not change but the network server's label and unit will. Re-generate and redistribute the decoder after any such edit.

### Transparent transmission modes

Transparent modes preserve the sensor's protocol for an application server that wants to parse the original Modbus or proprietary RS485 frame. They do not add CRC for polling responses; in Polling Transparent Mode the RAK2461 is still the Modbus master and builds the request. In Passive Transparent Mode the RAK2461 does not poll at all and simply forwards bytes in both directions.

![Polling Transparent Mode settings in IO.Box](https://images.docs.rakwireless.com/wisnode/rak2461/rs485-device-configuration-guide/polling-transparent-mode.png)

_Polling Transparent Mode: the RAK2461 polls with configured tasks and sends the raw Modbus response. Max Payload Size is read-only. Source: RAKwireless RS485 transparent transmission guide._

![Passive Transparent Mode settings in IO.Box](https://images.docs.rakwireless.com/wisnode/rak2461/rs485-device-configuration-guide/passive-transparent-mode.png)

_Passive Transparent Mode: no polling task is required; RS485 frames are forwarded in both directions. Source: RAKwireless RS485 transparent transmission guide._

#### Polling Transparent Mode

Use this when the device should initiate the Modbus request but the server wants the unmodified response, including function code, byte count, register bytes and CRC. Configure the serial parameters and transmission mode, create at least one polling task so the bridge knows what to ask, and save. The task's data type and scale are not used to parse the returned value in this mode, but task enable, slave address, function code, register and quantity still define the request.

Uplink behavior: for each enabled task, the RAK2461 sends the Modbus request, receives the response and transmits the raw response on LoRaWAN. The transport does not add a task header to the uplink; the application server sees the slave's Modbus frame. Downlink behavior uses **FPort 130**: send a Modbus request without CRC, e.g. `01 03 00 00 00 01` for slave 1, function 03, register 0, quantity 1. The bridge appends the CRC and forwards the complete frame. The response is uplinked on **FPort 1**; for this path the response is documented as the raw RS485 response after removing a 3-byte header (channel ID, sensor type and payload length). This unusual port mapping — FPort 130 down, FPort 1 up — is the one to configure in the LNS decoder.

#### Passive Transparent Mode

Use this when an external RS485 master or a sensor that emits unsolicited frames is already driving the bus, and the RAK2461 should act as a radio bridge rather than a Modbus master. No polling task is required. Set the serial parameters and choose Passive Transparent Mode.

Uplink behavior: when RS485 data arrives, the bridge collects the frame and sends it raw over LoRaWAN. Downlink behavior uses **FPort 131** and forwards the payload without modifying a byte. For Modbus RTU, the sender must supply the complete frame including CRC. A valid example is `01 02 02 00 00 01 B8 72` for slave 1, function 02, starting address 0x0200, quantity 1. The response or any subsequently received RS485 data is uplinked on **FPort 1**; data exceeding the current data-rate payload limit may be split across multiple LoRaWAN frames in Bridge Mode, so the application server must reassemble by frame boundaries and cannot assume one LoRaWAN packet equals one complete RS485 transaction.

#### Choosing the right mode

| Need                                                         | Mode                     | LoRaWAN downlink port                      | Main trade-off                                                                        |
| ------------------------------------------------------------ | ------------------------ | ------------------------------------------ | ------------------------------------------------------------------------------------- |
| Structured sensor values generated by IO.Box                 | Parsing Mode             | FPort 1 for DO; FPort 10 for configuration | Simplest dashboards/codecs; limited to supported data types and sensor semantics      |
| RAK2461 polls but server parses the complete Modbus response | Polling Transparent Mode | FPort 130 (request without CRC)            | Full protocol fidelity; one polling task per wanted request; server must parse frames |
| External master or unsolicited RS485 traffic                 | Passive Transparent Mode | FPort 131 (complete frame with CRC)        | No polling; bridge does not initiate requests; server must handle framing/reassembly  |

Only one mode can operate at a time. Changing mode invalidates the previous decoder assumptions; regenerate the codec and verify both uplink and downlink paths. In both transparent modes, the documented maximum payload is read-only and depends on region and data rate. Large responses may be truncated, rejected or split depending on mode; design polling quantity so a single response fits the smallest data rate you intend to use, especially under ADR at the cell edge.

### Digital input and relay output

The `RS485-DIx4-DOx1` variant provides four dry-contact digital inputs and one changeover relay. The `RS485-DOx4` variant provides four relays and no digital inputs. Shared firmware reserves channel numbers for both families, but a missing pin cannot be enabled into existence. The remote-configuration guide explicitly warns that absent DI or DO channels remain unavailable even though their IDs appear in the firmware map.

![DI wiring example using an active PIR receiver's alarm contact on DI4](https://images.docs.rakwireless.com/wisnode/rak2461/di-device-configuration-guide/sensor-wiring.png)

_DI wiring example: the PIR receiver's alarm output closes the circuit between `DI4 COM` and `DI4 IN`, while its power comes from the appropriate DC output. Source: RAKwireless DI configuration guide._

#### Digital input wiring and configuration

The DI inputs are photocoupler inputs rated for dry contacts by default, with a maximum input of 5 V and `COM` tied to the negative reference. A dry contact is a floating switch; the RAK2461 supplies the sensing current. Do not apply 12 V or 24 V directly to a dry-contact input. A wet-contact (voltage-driven) signal requires a RAK-supported wet-contact build or an external interface/relay that converts it to a floating contact. If a sensor output is open-collector, verify its sink current, polarity and permitted voltage before connecting; a series resistor or opto-isolator may be required.

The wiring example is easy to misread because it uses `Vout` and `12V_Out` for two separate devices. The transmitter is powered from `Vout` and `GND`; the receiver is powered from `12V_Out` and `GND`; the receiver's alarm contact connects to `DI4 COM` and `DI4 IN`. Those power rails must be enabled in the System tab, and the external 9–24 V supply must be present because USB Type-C alone does not power `Vout`. The example's receiver is a powered PIR unit whose alarm output is a dry contact; it is not applying 12 V to the DI input.

In IO.Box:

1. Open **DI/DO → Digital Input**.
2. Enable the physical channel wired on the unit. The official screenshot shows DI2 enabled while the wiring example uses DI4; use the channel that matches your terminals, not the text's editorial typo.
3. Set **Debounce** between 50 and 2,000 ms. Start near 50 ms for a clean electronic contact; increase for mechanical switches, vibration or long cable ringing.
4. Set **Interval (s)** between 5 and 86,400 seconds. Default is 60 s. This is a reporting cadence, not a guarantee that every transient shorter than the interval is sent as an event; debounce and polling behavior determine what is captured.
5. Enable the channel, save, then trigger the input and confirm **Input State** changes before testing over LoRaWAN.

Channel IDs are auto-assigned and not editable. In the documented UI, DI1–DI4 map to channels **201–204** (`0xC9`–`0xCC`); the DI example uses channel 202 (`0xCA`). The reported state is `0x0000` for low/open and `0x0001` for high/closed in the 16-bit representation. Confirm the actual uplink bytes and length in the LNS because generated codecs may vary with firmware and task configuration.

#### Relay output wiring and configuration

The DO channels are relay changeover contacts. The official example switches a 5 V bulb using the RAK2461's own `5V_Out`:

![RAK2461 DO wiring example: 5V\_Out to bulb to COM, NO to GND](https://images.docs.rakwireless.com/wisnode/rak2461/do-device-configuration-guide/do-wiring-diagram1.png)

_DO example: `5V_Out → bulb → COM → NO → GND`; when the output is ON, the relay closes COM–NO and current flows. Source: RAKwireless DO configuration guide._

In that example, `5V_Out` must be enabled in **System → Power Output** first. When the DO is enabled, the relay closes `COM`–`NO` and the bulb lights. When disabled, `COM`–`NO` opens and the bulb goes off. The relay's `NC` contact does the opposite: it is closed when the relay is de-energised and opens when energised. Choose `NO` for fail-open loads and `NC` for fail-safe/continuity loads, then verify the de-energised state at commissioning.

In IO.Box:

1. Open **DI/DO → Digital Output**.
2. Enable the channel. If it remains disabled, the **Output State** command will not take effect.
3. Set the initial **Output State** to the safe state for the load, save, and observe the relay and load.
4. Set **Interval (s)** from 5 to 86,400 seconds to control how often the output state is reported. The interval does not change the relay state; it schedules state uplinks.
5. Record the auto-assigned Channel ID. The documented DO map begins at channel **209** (`0xD1`) and continues through 216 for the shared Bridge IO family; the `DOx4` variant exposes the first four physical outputs.

![IO.Box digital output state control](https://images.docs.rakwireless.com/wisnode/rak2461/do-device-configuration-guide/output-state.png)

_IO.Box output-state control: enable the channel, set the safe state, then save. Source: RAKwireless DO configuration guide._

For remote control on **FPort 1**, the payload is `[Channel ID][0x01][state]`: `D1 01 01` turns DO channel 209 ON, and `D1 01 00` turns it OFF. The corresponding output-state uplink encodes `0x0100` for OFF and `0x0101` for ON. A confirmed downlink only confirms that the LoRaWAN frame reached the device; confirm the relay actually changed by reading the DO state or observing the load. Do not use a relay to switch a load that exceeds its contact rating, and never switch mains on a bench with the enclosure open or USB connected to a mains-referenced circuit.

#### Channel map and state ambiguity

The firmware reserves DI channels 201–208 and DO channels 209–216 across the Bridge IO family. On a `DIx4-DOx1` unit only channels 201–204 and 209 exist physically; on a `DOx4` unit only channels 209–212 exist. Enabling a reserved but absent channel in a config file or downlink will not create a terminal. The diagnostics are therefore: (1) does this hardware variant physically have the interface, (2) is the channel enabled, (3) is the relay contact wired to the intended load, and (4) did the LoRaWAN downlink reach the device?

Also separate three concepts that sound similar: **channel enable** makes the firmware act on the channel; **output state** energises/de-energises the relay; and **auxiliary power-output enable** turns on `5V_Out`, `12V_Out` or `Vout`. A DO can be "enabled" while its output state is OFF, and an auxiliary supply can be disabled so the external circuit has no voltage even though the relay contact closes. Confirm all three in the commissioning record.

### Remote configuration, control and diagnostics over downlinks

LoRaWAN downlinks make the RAK2461 useful in cabinets that are hard to visit. The protocol is byte-oriented and deliberately small. Before sending any command, confirm the device is online, the correct DevEUI is selected, the model and hardware variant physically support the channel, and the FPort matches the operation. Hex payloads do **not** include the FPort; enter the FPort in the network server's FPort field.

![RAK2461 power-output control page in IO.Box System tab](https://images.docs.rakwireless.com/wisnode/rak2461/maintenance-and-firmware-upgrade/power-output.png)

_IO.Box System → Power Output: `DC Vout Output` follows Vin, `DC 12V Output` supplies 12 V/0.5 A and `DC 5V Output` supplies 5 V/0.5 A on the variant that has it. Source: RAKwireless maintenance guide._

#### FPort allocation

| FPort | Function                                       | Payload form                                                                            | Typical use                                                 | Verification                                                                              |
| ----- | ---------------------------------------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `1`   | Remote control / raw response uplink           | `[Channel][SensorType][Value]` for DO control; raw RS485 responses may also appear here | Toggle a relay; receive transparent-mode response           | Read DO state or inspect the FPort 1 payload                                              |
| `3`   | Instant configuration uplink (device → server) | 11 bytes, starting `12 01 01`                                                           | Confirm band and enabled task counts immediately after join | Decode with the table above                                                               |
| `10`  | Remote configuration                           | `[Channel][Command][Payload]`                                                           | Read or write DI, DO and Modbus parameters                  | Expect a response on FPort 10; no response for an invalid channel type or parameter index |
| `11`  | System command                                 | `FF FF FF`                                                                              | Reboot the device                                           | Wait for reconnect and the next uplink; no application-layer ACK                          |
| `130` | Polling Transparent Mode downlink              | Modbus request **without** CRC                                                          | Let the RAK2461 append CRC and poll a slave                 | Response is uplinked on FPort 1; verify the slave response                                |
| `131` | Passive Transparent Mode downlink              | Complete raw RS485 frame, including CRC for Modbus RTU                                  | Forward a pre-built frame unchanged                         | Response or data is uplinked on FPort 1; large frames may split                           |

A confirmed downlink is a MAC-level receipt. It does not mean the RAK2461 accepted the configuration, executed a relay change or reached the Modbus slave. The remote-configuration documentation repeats this warning for a reason: always close the loop with a read-back, a response uplink or a physical output check.

#### Build and decode the FPort 10 command byte

The FPort 10 payload begins with the channel ID and a command byte. The command byte packs four fields:

| Bits | Field              | Encoding                                                                                   |
| ---- | ------------------ | ------------------------------------------------------------------------------------------ |
| 7    | Operation          | `0` read, `1` write                                                                        |
| 6–3  | Channel type       | 0 DI, 1 DO, 2 AI, 3 AO, 4 PT100/PT1000, 5 DS18B20, 6 pulse counter (unsupported), 7 Modbus |
| 2    | Channel enable     | `0` disable, `1` enable                                                                    |
| 1–0  | Configuration mode | `00` combined, `01` individual                                                             |

Common command bytes are:

| Operation                       | Binary      | Hex  |
| ------------------------------- | ----------- | ---- |
| Modbus combined read            | `0011 1000` | `38` |
| Modbus combined write, enable   | `1011 1100` | `BC` |
| Modbus individual write, enable | `1011 1101` | `BD` |
| DI combined write, enable       | `1000 0100` | `84` |
| DO combined write, enable       | `1000 1100` | `8C` |
| DI individual write, enable     | `1000 0101` | `85` |
| DO individual write, enable     | `1000 1101` | `8D` |

The channel ID is not the same thing as the Modbus slave address. DI channel 202 is `CA`, DO channel 209 is `D1`, and Modbus task channel 1 is `01`. For a `DOx4` unit, only the first four physical DO channels are available even though the firmware reserves 209–216.

#### Combined reads and writes

Combined mode reads or writes every documented parameter for a channel in one payload. The order is fixed:

| Channel                     | Parameter order                                                                                                                                   | Combined read | Combined write, enable                    |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- | ----------------------------------------- |
| DI                          | Debounce (`u32`), Interval (`u32`)                                                                                                                | `CA 00`       | `CA 84` + debounce (4 B) + interval (4 B) |
| DO                          | Interval (`u32`)                                                                                                                                  | `D1 08`       | `D1 8C` + interval (4 B)                  |
| Modbus                      | Device address (`u8`), function (`u8`), register (`u16`), quantity (`u16`), data type (`u8`), scale (`f32`), sensor type (`u8`), interval (`u32`) | `01 38`       | `01 BC` + fields in that order            |
| AI (other Bridge models)    | Sensor type (`u8`), min (`f32`), max (`f32`), offset (`f32`), interval (`u32`)                                                                    | `D9 10`       | `D9 94` + fields                          |
| AO (other Bridge models)    | Same as AI                                                                                                                                        | `E1 18`       | `E1 9C` + fields                          |
| PT100/PT1000 (other models) | Offset (`f32`), interval (`u32`)                                                                                                                  | `ED 20`       | `ED A4` + fields                          |
| DS18B20 (RAK2462)           | Offset (`f32`), interval (`u32`)                                                                                                                  | `E9 28`       | `E9 AC` + fields                          |

The response to a valid FPort 10 request is an uplink on FPort 10 using the same structure. Bit 2 of the command byte reflects the channel's current enable state; the other bits mirror the request. For example, a DI read of channel 202 may return `CA 04 00 00 01 F4 00 00 02 58`: command `04` is a DI read with the enable bit set, debounce 500 ms and interval 600 s. No response is sent when the channel type is wrong or the parameter index is out of range, so a silent response is itself a diagnostic clue.

**Example A — configure DI channel 202.** Set debounce to 500 ms and interval to 600 s, and enable the channel:

* Channel: `CA` (202)
* Command: `84` (write, DI, enable, combined)
* Debounce: `00 00 01 F4` = 500
* Interval: `00 00 02 58` = 600
* Full payload: `CA 84 00 00 01 F4 00 00 02 58`

**Example B — configure DO channel 209.** Set interval to 600 s and enable:

* Channel: `D1` (209)
* Command: `8C` (write, DO, enable, combined)
* Interval: `00 00 02 58` = 600
* Full payload: `D1 8C 00 00 02 58`

**Example C — configure Modbus channel 1.** Enable the task and set address 1, function 03, register 0x0000, quantity 1, data type `INT16_BE` (code `04`), scale `0.1`, sensor type Temperature (`0x67`) and interval 60 s:

| Field          | Bytes         | Value                           |
| -------------- | ------------- | ------------------------------- |
| Channel        | `01`          | Modbus task 1                   |
| Command        | `BC`          | Write, Modbus, enable, combined |
| Device address | `01`          | Slave 1                         |
| Function code  | `03`          | Read Holding Registers          |
| Register       | `00 00`       | 0x0000                          |
| Quantity       | `00 01`       | One register                    |
| Data type      | `04`          | INT16 big-endian                |
| Scale          | `3D CC CC CD` | IEEE-754 float 0.1              |
| Sensor type    | `67`          | Temperature (103)               |
| Interval       | `00 00 00 3C` | 60 s                            |

Full payload: `01 BC 01 03 00 00 00 01 04 3D CC CC CD 67 00 00 00 3C`.

The scale field is a 32-bit IEEE-754 float, not ASCII digits. Useful values are `3F 80 00 00` for ×1, `3D CC CC CD` for ×0.1, `3C 23 D7 0A` for ×0.01 and `44 7A 00 00` for ×1000. The official guide's AO example also warns that the AO write command byte is `9C`, while `94` belongs to AI. That kind of bit-position typo is exactly why read-back is mandatory.

#### Individual parameter writes

Individual mode changes one parameter and leaves the rest untouched. The payload is `[channel][command][index][value]` for a write. Examples:

| Channel  | Operation             | Payload                | Meaning                                                      |
| -------- | --------------------- | ---------------------- | ------------------------------------------------------------ |
| DI 202   | Set interval to 600 s | `CA 85 01 00 00 02 58` | `85` = write/DI/enable/individual; index `01` = interval     |
| DO 209   | Set interval to 600 s | `D1 8D 00 00 00 02 58` | `8D` = write/DO/enable/individual; index `00` = interval     |
| Modbus 1 | Set interval to 600 s | `01 BD 07 00 00 02 58` | `BD` = write/Modbus/enable/individual; index `07` = interval |

Confirmed parameter indexes are DI 0 debounce, DI 1 interval; DO 0 interval; Modbus 0 device address, 1 function code, 2 register address, 3 quantity, 4 data type, 5 scale, 6 sensor type and 7 interval. Do not guess indexes outside this table; the documentation explicitly says to use the model/firmware definitions.

#### Modbus data-type and scale quick reference

| Data type        | Code    | Registers | Notes                                        |
| ---------------- | ------- | --------- | -------------------------------------------- |
| INT16 BE         | 4       | 1         | Signed 16-bit big-endian                     |
| INT16 LE         | 5       | 1         | Signed 16-bit little-endian                  |
| UINT16 BE        | 6       | 1         | Unsigned 16-bit big-endian                   |
| UINT16 LE        | 7       | 1         | Unsigned 16-bit little-endian                |
| INT32 BE (ABCD)  | 8       | 2         | Signed 32-bit                                |
| INT32 LE (DCBA)  | 9       | 2         | Signed 32-bit                                |
| UINT32 BE (ABCD) | 10      | 2         | Unsigned 32-bit                              |
| UINT32 LE (DCBA) | 11      | 2         | Unsigned 32-bit                              |
| FLOAT BE (ABCD)  | 12      | 2         | IEEE-754                                     |
| FLOAT LE (DCBA)  | 13      | 2         | IEEE-754                                     |
| INT32 (CDAB)     | 15      | 2         | Mixed word order                             |
| UINT32 (CDAB)    | 16      | 2         | Mixed word order                             |
| FLOAT (CDAB)     | 17      | 2         | Mixed word order                             |
| INT8 / UINT8     | 2 / 3   | 1         | 8-bit values in a register/byte context      |
| Binary / String  | 14 / 18 | Variable  | Length depends on the device                 |
| Modbus ADU       | —       | Variable  | Raw binary frame; use a task-specific parser |

For function codes `0x03` and `0x04`, the firmware overrides Quantity from the selected data type (one register for 16-bit, two for 32-bit/float). For other function codes, the explicit Quantity remains in force. Sensor type codes are enumerated separately; common examples are Temperature 103 (`0x67`), Presence 102, Illuminance 101, Moisture 188, Precision EC 192, pH 194, Generic Float32 245, Generic Int32 246, Generic Uint32 247 and raw binary categories 241/243/244/248. Use IO.Box's generated task and codec where the exact interpretation matters.

#### DO control, reboot and transparent downlinks

For direct relay control, use **FPort 1** with `[D1][01][state]`. ON is `D1 01 01`; OFF is `D1 01 00`. Change `D1` to the actual DO Channel ID for other physical relays. This is not the same as the FPort 10 DO configuration write: FPort 1 changes the output state; FPort 10 changes interval/enable settings for a DO channel.

To reboot, send **FPort 11** with `FF FF FF`. The device restarts immediately and sends no application-level acknowledgement. The serial console may log `+EVT:DOWNLINK REBOOT`. Wait for the device to rejoin and send its next uplink before assuming success; a reboot deliberately drops the LoRaWAN session state and can create a short outage.

For transparent polling, use **FPort 130** with a request without CRC. Example: `01 03 00 00 00 01`. The bridge appends the Modbus CRC and transmits the complete frame on RS485. The response is uplinked on FPort 1 after the 3-byte response header is removed. For passive transparent mode, use **FPort 131** with the complete frame including CRC, e.g. `01 02 02 00 00 01 B8 72`. The bridge forwards it unchanged, and any RS485 data returns on FPort 1. Do not put CRC on FPort 130 and do not omit it on FPort 131.

The Modbus CRC in `01 02 02 00 00 01 B8 72` was checked locally against the standard Modbus CRC-16/MODBUS algorithm (initial value `0xFFFF`, reflected polynomial `0xA001`). That validates the example arithmetic; it does not validate the RS485 transceiver or a physical slave. The guide also contains a typographical oddity where FPort 130's example mentions the generated CRC `B8 72`; the port 130 wire payload must remain CRC-free even though the device calculates that CRC internally for the transmitted frame.

### Firmware, recovery and maintenance

The RAK2461 application firmware is updated through IO.Box, not through the network server. The current download link is the RAKwireless firmware ZIP; the current 2.3.3 build's `IOBox_rak2461-stm32-app.bin` has local MD5 `91c4ac93b8e2d3640a5004589909b435`, matching the v2.3.3 release-note checksum. Always verify the MD5 of the extracted `.bin` before flashing.

![RAK2461 device information panel in IO.Box](https://images.docs.rakwireless.com/wisnode/rak2461/maintenance-and-firmware-upgrade/device-info.png)

_IO.Box device information: hardware version, firmware version, Device EUI, model, serial number, device type and frequency band. Record these before changing configuration. Source: RAKwireless maintenance guide._

#### Firmware release history that affects behavior

| Release | Date        | RAK2461-relevant changes                                                                                                                                                                                                                                                             |
| ------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| v2.3.1  | 13 Feb 2026 | Migrated RAK2461 to LoRaWAN 1.0.4 aligned with RUI3; added remote downlinks, individual task interval configuration and FPort 11 reboot; fixed US915/AU915 all-channel join behavior, DO control state retention, unconfirmed logs and sensor-type cleanup                           |
| v2.3.2  | 15 Apr 2026 | Added transparent modes, device-information upload after join and instant uplinks; fixed frame-counter start, simultaneous DI/DO/RS485 task counting, ADR/max-task display and TTN integration issues                                                                                |
| v2.3.3  | 8 Jun 2026  | Added ATC+CAP capability query support and improved connection/configuration guidance; fixed Bridge IO memory handling, `Use Reference Address` zero-register issue, CN470 onboarding to ChirpStack/TTN, transmission-mode display after downgrade and CN470 ABP max-payload display |

The release notes also carry checksums for intermediate builds. Those are useful only if you intentionally install that exact version. The online "latest" ZIP and the release-note page can move independently, so verify both the version shown in IO.Box after flashing and the MD5 of the file you used.

#### Upgrade procedure and rollback caution

1. Power the unit from a stable supply and connect it to IO.Box. Do not upgrade through a marginal USB hub.
2. Download and extract `RAK2461_Latest_Firmware.zip`. Record the MD5 of `IOBox_rak2461-stm32-app.bin` and compare it with the release-note checksum for the version being installed.
3. Open **System → Firmware Upgrade**, select the `.bin`, confirm the displayed version and click **Upgrade**.
4. Do not disconnect USB or remove power during the write. Wait for the success dialog and let the device reboot.
5. After reconnection, confirm the new firmware version, the Device EUI and the frequency band in the device-information panel. Re-check the LoRaWAN status and send a read-only DI or RS485 uplink.
6. If a downgrade is required because a feature behaves differently, confirm that the desired version supports the hardware/firmware features you rely on. Transparent mode, for example, is documented as requiring firmware v2.1.7 or later where enabled.

#### Reboot, factory reset and recovery

**Reboot** restarts the device without erasing settings. Use it after a configuration change that does not take effect or after a remote reboot command. IO.Box will disconnect while the MCU restarts.

**Reset to Factory** erases user configuration, including LoRaWAN credentials, tasks, channel settings and profiles stored on the device. It cannot be undone. Export a verified profile first if you need to restore a known configuration. After a factory reset, the device is not merely offline; it may also have lost its keys and will need to be re-provisioned.

If a unit is unresponsive over USB, first check the supply, USB cable and whether another process holds the COM port. The PWR LED is MCU-controlled: steady means the controller is running, not merely that Vin is present. The Data LED flickers during transfer. A physical Reset press restarts the unit. If the controller is boot-looping or has a corrupt application image, there is no documented consumer "hold a button to unbrick" sequence in the RAK2461 pages; contact RAKwireless support before attempting an undocumented bootloader path.

### Commissioning, deployment and troubleshooting

A RAK2461 that joins the network but produces no useful data is usually misconfigured at the interface boundary, not failed at the radio. Commission in layers and record each layer:

| Stage          | Evidence to record                                                                       | Pass criterion                                                                                 |
| -------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Power          | `Vin` voltage, adapter current limit, enabled auxiliary rails                            | Stable 9–24 VDC, no brownout when relays switch, sensor rail within its rating                 |
| USB/IO.Box     | Cable type, COM port, hardware/firmware version, Device EUI, variant                     | Device discovered and connected; model/variant matches label                                   |
| LoRaWAN        | Region, sub-band, OTAA/ABP, Class C, JoinEUI/DevEUI/AppKey, MAC/regional revision        | Join Accept visible in LNS and green status in IO.Box                                          |
| Instant uplink | FPort 3 11-byte payload                                                                  | Region code and task counts match configuration                                                |
| RS485 physical | A/B polarity, ground reference, baud/data/stop/parity, termination, node count           | `Check` sees a valid Modbus response from the intended slave                                   |
| RS485 task     | Slave address, function, register, quantity, endianness, scale, sensor type, interval    | Displayed value and generated uplink are correct                                               |
| DI/DO          | Channel ID, enable state, debounce/interval, relay safe state, external load wiring      | Physical state changes and the matching state uplink is received                               |
| Downlink       | FPort, payload length, command byte, channel, parameter index/value                      | FPort 10 response or observable state change confirms execution                                |
| Deployment     | Antenna band, mount, cable glands, enclosure IP, temperature, grounding/surge protection | No exposed low-voltage wiring, IP31 protection inside a suitable cabinet, stable RF and supply |

#### Troubleshooting by symptom

| Symptom                                                       | Likely cause and ordered checks                                                                                                                                                                                                                                                                       |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| IO.Box shows **No device detected**                           | Try a data-capable USB cable and another port; close other serial terminals; confirm the RAK2461 is powered and the COM port appears; update IO.Box. A charge-only USB cable is the most common bench fault.                                                                                          |
| IO.Box cannot keep the port open                              | Another serial monitor, driver or prior crashed session may hold the COM port. Close all terminal programs, unplug/replug, and reboot IO.Box. On macOS, check for a stale USB serial device.                                                                                                          |
| Device never joins; no JoinRequest at gateway                 | Region/sub-band mismatch, wrong antenna band, gateway not on the same network, Public Network Mode wrong, or wrong regional parameters. Check the gateway's live frames first, then verify DevEUI/JoinEUI/AppKey character by character.                                                              |
| JoinRequest arrives, no JoinAccept                            | AppKey/JoinEUI mismatch, gateway downlink path broken, LNS device profile MAC/regional revision mismatch, or DevEUI registered on another application. Confirm the exact JoinEUI in the request and compare with the profile.                                                                         |
| Joined, but no application uplinks                            | No polling task or DI/DO channel is enabled; task interval is still long; device is in Polling/Passive Transparent mode rather than Parsing Mode; decoder is attached to the wrong FPort; or `Max Number of Tasks per Uplink` is too low for the number of enabled tasks.                             |
| FPort 3 instant uplink is missing                             | Firmware earlier than v2.3.2, or the device did not complete activation. The feature is documented as sent after OTAA Join Accept or ABP initialisation; wait for the join to complete and check the LNS event log.                                                                                   |
| RS485 task sees no response                                   | A/B reversed, no common ground, wrong baud/parity/data/stop bits, wrong slave address, wrong register/reference convention, slave not powered, terminated incorrectly, or RS485 wiring fault. Use **Check** and inspect the generated request before changing parser settings.                        |
| RS485 returns bytes but the value is wrong                    | Wrong register, quantity, data type/word order or scale. A 32-bit value sent as two 16-bit registers or a CDAB float read as ABCD will look like nonsense. Compare against the sensor display.                                                                                                        |
| Modbus task shows data in IO.Box but the LNS decoder is wrong | Regenerate the IO.Box codec after any task/name/sensor-type/transmission-mode change and update it in TTN/ChirpStack. Confirm the decoder is on FPort 1 and the task's channel ID matches.                                                                                                            |
| Polling Transparent Mode returns garbled data                 | The server is trying to parse a raw Modbus frame as the Parsing Mode value layout. In transparent mode the uplink is the slave's response; parse it with a Modbus-aware codec.                                                                                                                        |
| FPort 130 downlink causes no slave response                   | Check that Polling Transparent Mode is active, firmware is v2.1.7 or later where required, the payload excludes CRC, and the slave address/serial settings/register are correct. The response returns on FPort 1, not FPort 130.                                                                      |
| FPort 131 downlink is ignored                                 | Passive Transparent Mode must be active; the frame must include a valid Modbus CRC (for Modbus RTU) and every byte; RS485 serial settings must match the slave. Large frames may be fragmented on uplink.                                                                                             |
| DI state does not change                                      | Confirm this is a DIx4 variant, the physical channel is enabled, `COM` is at the negative reference, the contact is dry (or use a wet-contact interface), and the input does not exceed 5 V. Increase debounce for bounce; check Input State in IO.Box before blaming LoRaWAN.                        |
| DI state is inverted or always closed                         | Wiring may use `NC` rather than `NO`, or the external sensor's alarm output is active-low/open-collector rather than a floating contact. Verify the sensor's output type and the `COM`/`IN` polarity.                                                                                                 |
| Relay clicks but the load does not run                        | The relay is a dry contact. Check external loop power, `COM`–`NO`/`NC` selection, auxiliary output enable, load rating and fuse. The Channel ID enable bit and Output State are separate from auxiliary power.                                                                                        |
| Relay turns off immediately or resets                         | Supply brownout when the load switches, inductive kickback, or a channel disabled by configuration. Use a suitably sized supply, snubber/flyback and verify the DO channel is enabled and its state is being written.                                                                                 |
| FPort 10 configuration has no effect                          | Wrong channel ID, command byte, enable bit, parameter index or byte length. The response on FPort 10 indicates acceptance; absence of a response means the channel type/index may be invalid. Read the configuration back.                                                                            |
| Confirmed downlink is ACKed but nothing happens               | The device received the frame at MAC layer; execution can still fail. Check the FPort, channel availability on this variant, payload byte order/length and the target slave's own response.                                                                                                           |
| Device goes offline after FPort 11                            | Expected: the command reboots the device. Wait for restart, rejoin and the next uplink. Repeated reboot commands will create a reconnect loop.                                                                                                                                                        |
| Firmware upgrade fails or device does not reconnect           | Power/USB instability, wrong `.bin`, corrupt download or interrupted flash. Recheck MD5, use a stable supply and direct USB port, and retry. If the unit no longer enumerates, contact RAK support rather than guessing at bootloader pins.                                                           |
| Unit is hot to the touch or resets in the cabinet             | Relay coil/load heat, poor ventilation, supply overload or direct solar heating. Measure cabinet internal temperature; the rated upper limit is +70 °C for the device, and high-current loads add heat inside the enclosure.                                                                          |
| RSSI is acceptable but packets are lost                       | Interference, antenna mismatch, sub-band/gateway mismatch, ADR oscillation or LoRaWAN duty-cycle congestion. Check gateway noise floor, antenna VSWR/band, confirmed-mode retry traffic and task interval. The RAK915282 filter is relevant only after the basic RF chain and frequency are verified. |

#### Frequently asked questions

**Does the RAK2461 include a LoRaWAN gateway?** No. It is a Class C end device. You need a separate gateway and a network server such as TTN, ChirpStack or a WisGate built-in LNS.

**Can I use USB Type-C to power the sensors?** No. USB Type-C can power the RAK2461 for configuration, but `Vout` does not supply power in that mode. Use a stable 9–24 VDC supply on `Vin` when the sensor draws from `Vout`.

**Is `Vout` regulated to 12 V?** No. `Vout` follows `Vin`. If the input is 24 V, `Vout` is approximately 24 V when enabled. The fixed `12V_Out` and `5V_Out` rails are separate, current-limited auxiliary outputs.

**Can I connect a 24 V PNP sensor directly to a DI input?** Not to a standard dry-contact input. The documented DI input is dry contact by default, with a 5 V maximum and `COM` to negative. A wet-contact build or an external interface is required for a voltage-driven sensor.

**Can a `DOx4` unit be changed to four DI plus one relay in software?** No. The physical input pins do not exist. The firmware reserves channel IDs for the family, but only installed hardware can be enabled.

**How many RS485 devices can I connect, and at what speed?** The datasheet says 9600 baud and up to 32 devices, with 30 m recommended above five devices. The store claims 2,400–115,200 baud and up to 200 devices. Design conservatively to the datasheet until RAK confirms the higher figures for the exact firmware/hardware revision.

**Why does my FPort 10 write get a response but the relay does not change?** FPort 10 configures the channel (enable/interval), while FPort 1 changes the DO output state. Use `D1 01 01` or `D1 01 00` on FPort 1 for the documented channel 209, then read the state back. Also confirm the relay contact is wired to the intended external loop.

**Why is the decoded RS485 temperature off by a factor of ten?** The scale field is a separate multiplier. A raw 203 with scale 0.1 is 20.5; with scale 1 it is 203. Check the task's scale, the generated decoder, and whether a 32-bit value was split into two 16-bit registers.

**Can I make two polling tasks share one uplink?** IO.Box has a **Max Number of Tasks per Uplink** setting when ADR is off; with ADR on it automatically uses two tasks per uplink. The practical answer is governed by payload size and DataRate. Keep individual task uplinks and the generated decoder in sync.

**What happens if I change a task but do not update the decoder?** The bytes still arrive, but the LNS formatter may hide, mislabel or scale them incorrectly. Use **Update Decoder** and redeploy the generated script. This is especially important when switching between Parsing Mode and Polling Transparent Mode.

**Is `Confirmed Mode` recommended for every uplink?** No. Confirmed uplinks consume downlink capacity and cause retries when the network cannot acknowledge. Use unconfirmed uplinks for routine telemetry and reserve confirmed downlinks/uplinks for control actions where the application needs evidence of MAC delivery.

#### Downloads and technical documents

| Resource                          | Link / purpose                                                                                                                                                                                                                 |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| RAK2461 overview                  | [RAKwireless product overview](https://docs.rakwireless.com/product-categories/wisnode/rak2461/overview/)                                                                                                                      |
| RAK2461 quick start               | [Hardware preparation and IO.Box setup](https://docs.rakwireless.com/product-categories/wisnode/rak2461/quickstart/)                                                                                                           |
| RAK2461 datasheet                 | [Electrical, interface, RF and mechanical specifications](https://docs.rakwireless.com/product-categories/wisnode/rak2461/datasheet/)                                                                                          |
| RS485 configuration guide         | [Wiring, Modbus tasks and LNS uplink](https://docs.rakwireless.com/product-categories/wisnode/rak2461/rs485-device-configuration-guide/)                                                                                       |
| DI configuration guide            | [DI wiring, debounce, interval and uplink](https://docs.rakwireless.com/product-categories/wisnode/rak2461/di-device-configuration-guide/)                                                                                     |
| DO configuration guide            | [Relay wiring, output state and uplink](https://docs.rakwireless.com/product-categories/wisnode/rak2461/do-device-configuration-guide/)                                                                                        |
| RS485 transparent transmission    | [Polling and passive transparent modes](https://docs.rakwireless.com/product-categories/wisnode/rak2461/rs485-transparent-transmission/)                                                                                       |
| Instant configuration uplink      | [FPort 3 payload definition](https://docs.rakwireless.com/product-categories/wisnode/rak2461/instant-configuration-uplink/)                                                                                                    |
| Remote configuration via downlink | [FPorts 1, 10, 11, 130, 131 and command reference](https://docs.rakwireless.com/product-categories/wisnode/rak2461/remote-device-configuration-via-lorawan-downlink/)                                                          |
| Maintenance and firmware upgrade  | [Firmware, reboot, factory reset and power output](https://docs.rakwireless.com/product-categories/wisnode/rak2461/maintenance-and-firmware-upgrade/)                                                                          |
| IO.Box documentation              | [Download, connect, LoRaWAN, RS485, DI/DO, Integration, System, Console](https://docs.rakwireless.com/product-categories/software-tools/io-box/)                                                                               |
| IO.Box Windows Store              | [Microsoft Store listing](https://apps.microsoft.com/detail/9nbxvlt622bs?hl=en-US\&gl=US)                                                                                                                                      |
| IO.Box macOS App Store            | [Mac App Store listing](https://apps.apple.com/us/app/io-box/id6472883259?mt=12)                                                                                                                                               |
| IO.Box Windows installer          | [IO.Box\_Windows.exe](https://downloads.rakwireless.com/IO.Box/IO.Box_Windows.exe)                                                                                                                                             |
| RAK2461 firmware package          | [RAK2461\_Latest\_Firmware.zip](https://downloads.rakwireless.com/LoRa/RAK2461/Firmware/RAK2461_Latest_Firmware.zip)                                                                                                           |
| IO.Box release notes              | [v2.3.1](https://docs.rakwireless.com/release-notes/io-box/2026/v2.3.1/) · [v2.3.2](https://docs.rakwireless.com/release-notes/io-box/2026/v2.3.2/) · [v2.3.3](https://docs.rakwireless.com/release-notes/io-box/2026/v2.3.3/) |
| RAKwireless store                 | [RAK2461 WisNode Bridge IO Lite, SKU 214011](https://store.rakwireless.com/products/rak2461-wisnode-bridge-io-lite)                                                                                                            |
| Regional frequency plans          | [LoRa Alliance LoRaWAN for developers](https://lora-alliance.org/lorawan-for-developers)                                                                                                                                       |
| Related RAK2470 page              | [WisNode Bridge Serial Prime](https://docs.rakwireless.com/product-categories/wisnode/rak2470/overview/)                                                                                                                       |

Binary firmware and executable installers are linked from RAKwireless. They were not executed, flashed or installed as part of this documentation review. Verify checksums and obtain vendor approval before production deployment.

### References and validation

This guide was compiled from the RAK2461 overview, quick start, datasheet, RS485 device configuration guide, DI and DO configuration guides, RS485 transparent transmission guide, instant configuration uplink guide, remote configuration via LoRaWAN downlink guide, maintenance and firmware upgrade guide, the IO.Box connection, LoRaWAN, RS485, DI/DO, integration, system-settings and console pages, IO.Box v2.3.1–v2.3.3 release notes, the current firmware archive and checksum, and the RAKwireless store listing. The remote-configuration payload examples and the Modbus CRC `B8 72` were checked locally against the documented byte layout and the standard Modbus CRC-16/MODBUS algorithm.

Source comparison found the following discrepancies, each scoped above rather than silently resolved: the overview states LoRaWAN 1.0.3/RP001-1.0.3 and 20 dBm while the current datasheet and v2.3.1 release note state 1.0.4/RP002-1.0.3 and 22 dBm; the datasheet frequency list omits CN470 although the overview, store and v2.3.3 release note include it; the datasheet specifies 9600 baud/32 devices while the store advertises 2,400–115,200 baud and up to 200 devices; the DI guide's text says "after enabling DI2" while its figure and wiring use DI4; the relay rating summary says 240 V while the detailed contact table says 250 VAC; and the store's onboarding wording is older than the TTN v3/ChirpStack v4 features documented for current IO.Box. The remote-configuration guide's FPort 130 example also mentions a generated CRC while correctly requiring the downlink payload to exclude it; the distinction between the wire payload and the internally generated CRC is retained here.

All examples use placeholder or illustrative credentials. No physical RAK2461 was handled, powered, wired, joined, polled, switched or flashed during preparation. The Modbus CRC and payload arithmetic were validated locally only; IO.Box, TTN, ChirpStack, the relay contacts, RS485 transceiver and firmware were not hardware-tested. An exact OpenELAB.io SKU and delivered variant were not inspected. **Source review date: 25 December 2026.**

**Related OpenELAB guides:** [RAKwireless hub](./) · [RAK2470 WisNode Bridge Serial Prime](rak-rak215030-outdoor-rs485-modbus-to-lorawan-converter.md) · [RAK7289V2 outdoor LoRaWAN gateway](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK4631 Arduino Core](rak-rak4631-wisblock-lpwan-module-arduino.md) · [RAK7201 WisNode button](rak-rak7201-wisnode-iot-button-4k.md) · [RAK10700 WisBlock GNSS tracker](rak-rak10700-lorawan-outdoor-tracker-with-solar-panel.md) · [RAK7590 coverage and field tester](rak-rak7590-lorawan-field-tester-tablet.md)
