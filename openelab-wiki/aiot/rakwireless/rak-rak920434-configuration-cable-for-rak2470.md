---
keywords:
  - RAK920434 Configuration Cable
  - RAK920434
  - RAK2470 configuration cable
  - RAK2470 IO.Box setup
  - WisNode Bridge Serial Prime
  - RAK2470 pinout
  - RAK2470 RS485 wiring
  - RAK2470 T-type conversion cable
  - RAK2470 USB configuration
  - RAK2470 quick start
  - RAK2470 LoRaWAN configuration
  - RAK2470 troubleshooting
  - RAK2470 Class C device
  - RAK2470 RS485 to LoRaWAN
  - RAK920434 wiring diagram
description: >-
  RAK920434 Configuration Cable for RAK2470 guide: SKU 920434 specifications,
  M12-4 and T-type cable connections, IO.Box installation, RS485 polling and
  LoRaWAN setup, Configuration Mode timing, install
---

# RAK920434 Configuration Cable for RAK2470: M12-4 Pinout, IO.Box Setup and Troubleshooting

{% hint style="info" %}
**Exact model and SKU:** The RAKwireless store lists the **Configuration Cable for WisNode Bridge Serial Prime RAK2470**, SKU **920434**, at USD 18.00. This page documents that cable and the commissioning workflow it enables for the **RAK2470 WisNode Bridge Serial Prime**. The cable has a **1,000 mm main line**, a **150 mm branch line**, **one male and one female M12-4 connector**, and a **USB Type-A** connector. It connects the RAK2470 and its T-type conversion cable to a computer running **IO.Box Desktop**.

RAKwireless publishes detailed specifications for the RAK2470 and the T-type conversion cable but **no standalone datasheet, manual, pin-level schematic or ingress-protection rating for SKU 920434 itself**. The connector count, lengths and required use come from the RAKwireless product listing and RAK2470 quick start. The cable is a dedicated commissioning accessory for the RAK2470 plus T-cable plus IO.Box workflow, not a general-purpose USB-to-RS485 adapter. It is also a **temporary configuration connection**: after commissioning, remove it and restore the documented field wiring unless RAKwireless explicitly directs otherwise. The package list for the RAK2470 includes a T-type conversion cable but not this configuration cable, so the cable must be ordered separately.
{% endhint %}

### Product overview

The **RAK2470 WisNode Bridge Serial Prime** is an outdoor RS485-to-LoRaWAN converter for up to 32 RS485 devices. Its field interface is a threaded **M12-4 connector** carrying power and serial data. A supplied **T-type conversion cable** breaks that interface out to a DC socket and an L20-4 sensor port. The RAK2470 has no exposed USB service socket: configuration is performed in **IO.Box Desktop**, and the **RAK920434 configuration cable** is the physical bridge between a Windows or macOS computer and the RAK2470/T-cable assembly. RAKwireless states that at least one configuration cable is required.

![RAK2470 WisNode Bridge Serial Prime with antenna and M12 connector](https://store.rakwireless.com/cdn/shop/files/rak2470-3_1200x1200.png?v=1722328338)

_RAK2470 WisNode Bridge Serial Prime. The sealed enclosure carries an integrated fiberglass LoRa antenna and an M12-4 field interface; the RAK920434 cable is the separate USB commissioning accessory, not the antenna or sensor cable shown here. Source: RAKwireless store listing._

The working model is **laptop + IO.Box → RAK920434 USB configuration cable → RAK2470 M12-4 interface and T-type cable → RS485 sensor and power**. Do not confuse the accessories: the T-type cable is supplied for field wiring, while SKU 920434 is an additional commissioning item used to reach the configuration port. A generic USB-to-RS485 converter is not a documented substitute because it does not implement the RAK2470 configuration-port and IO.Box discovery workflow. The 920434 cable normally belongs in the technician's kit, not permanently installed at every RAK2470.

### Why this cable is required

The RAK2470 multiplexes its M12 interface between commissioning and normal serial operation. After a successful network join and expiry of the configuration window, the configuration port closes and the serial port switches to RS485. Re-entry requires a power cycle and reconnection through IO.Box, so the RAK920434 cable supplies the physical path needed to reach that port during the allowed window.

Plan the cable as part of the commissioning kit: bring it to every unconfigured unit, use it at a dry bench or protected location, and do not assume it is weatherproof because the RAK2470 is IP67. No ingress-protection rating is published for SKU 920434. After setup, remove the laptop path and restore the documented field connection unless RAKwireless explicitly instructs otherwise for a special test.

### SKU, ordering and package scope

| Item                                             | RAK920434 configuration cable             | RAK2470 main unit                         | T-type conversion cable                                             |
| ------------------------------------------------ | ----------------------------------------- | ----------------------------------------- | ------------------------------------------------------------------- |
| Role                                             | Temporary PC-to-device configuration path | RS485-to-LoRaWAN converter and LoRa radio | Field breakout for DC power and an L20-4 sensor                     |
| Included with RAK2470 package                    | **No**                                    | Yes                                       | Yes, one 1 m cable                                                  |
| Required separately                              | Yes, at least one for IO.Box setup        | Main product                              | Included, but confirm before ordering replacements                  |
| Field permanence                                 | Commissioning accessory; remove after use | Permanent field device                    | Permanent field wiring accessory                                    |
| Published length                                 | 1,000 mm main line; 150 mm branch         | Device: 30 mm × 215 mm                    | 1 m per branch                                                      |
| Published connectors                             | 1× USB Type-A; M12-4 male and female      | M12-4 circular connector                  | DC port; L20-4; M12-4 female-pin port                               |
| Outdoor/IP specification published for this item | **None found**                            | IP67 enclosure                            | Not stated as an independently rated part in the reviewed datasheet |

RAKwireless's product title uses the full name **“Configuration Cable for WisNode Bridge Serial Prime RAK2470.”** The SKU is unequivocally **920434** on the manufacturer store page. Some distributors shorten the title to “configuration cable” or omit “920434,” so purchase orders should include both the full product name and the SKU. A generic “M12 cable” order is not adequate because connector gender, pin count, branch wiring and the USB Type-A service lead are specific to this accessory.

A single configuration cable can service many RAK2470 units sequentially. It does **not** need to be installed in every enclosure. For a commissioning team, a sensible sparing rule is one cable per active technician or bench, plus at least one spare for the team. For a small pilot, one cable is the documented minimum; for a multi-day roll-out, losing the only cable can stop every remaining configuration visit, so a spare is operationally important even though the hardware bill is small compared with the radios and sensors.

### System architecture and connection model

The quick start orders the work as follows: prepare the RS485 device, connect it through the T-type cable, power the RAK2470, then connect the computer using the USB configuration cable and launch IO.Box. The service cable therefore sits between a standard computer and the sealed industrial interface.

![RAK2470 package contents and T-type conversion cable](https://images.docs.rakwireless.com/wisnode/rak2470/quickstart/2.package-contents.png)

_Official quick-start package image: RAK2470, mounting kit, T-type conversion cable and power adapter. The RAK920434 configuration cable is an additional requirement and is not in this package. Source: RAKwireless RAK2470 Quick Start Guide._

RAKwireless describes SKU 920434 as connecting to “the RAK2470 and the T connector cable on one end” and to the computer with a USB Type-A connector on the other. Its one male and one female M12-4 connector are therefore used as an inline service connection; the public documentation does not publish an internal schematic, so do not assign extra signal functions or re-pin the assembly. Treat it as a molded, application-specific cable.

![RS485 sensor connected through the RAK2470 T-type conversion cable](https://images.docs.rakwireless.com/wisnode/rak2470/quickstart/connecting-the-sensor-to-the-t-type-conversion.png)

_Official quick-start image showing the RS485 sensor connection to the T-type conversion cable. The L20-4 side carries sensor power and the RS485 pair; the M12-4 side mates with the RAK2470. Source: RAKwireless RAK2470 Quick Start Guide._

Keep the bench arrangement simple: inspect every connector for dirt, moisture or bent pins; match M12 gender and keying; hand-start the threaded couplings; connect the sensor to the L20-4 port with power removed; then attach the USB Type-A lead through a data-capable port. Support the cable so the coupling does not carry the laptop's weight. A USB-C-only computer needs a reputable data adapter; a charge-only adapter will not create the service path.

![RAK2470 connected to its DC power adapter](https://images.docs.rakwireless.com/wisnode/rak2470/quickstart/device-with-power-supply.png)

_Official quick-start image showing the RAK2470 power connection. The device accepts 5–12 VDC and requires a stable supply; this is separate from the USB Type-A configuration lead on SKU 920434. Source: RAKwireless RAK2470 Quick Start Guide._

Power and data remain separate. The M12/T-cable path supplies 5–12 VDC to the RAK2470 and sensor, while the 920434 cable provides the IO.Box service connection. USB is not an alternative field-power design. If a non-supplied adapter is used, verify voltage, polarity and connector compatibility with the seller before energizing the assembly.

### Connector and pin reference

The configuration cable's exact internal mapping has not been published beyond its connector types and stated system role. The **RAK2470** and **T-type cable** pinouts are published and must be followed when landing the RS485 sensor or checking a failed harness.

#### RAK2470 M12-4 connector

| Pin | Signal   | Direction / function   | Commissioning check                                                                            |
| --: | -------- | ---------------------- | ---------------------------------------------------------------------------------------------- |
|   1 | VCC      | Power input, 5–12 VDC  | Measure with a meter before connecting a sensor; verify polarity and stable voltage under load |
|   2 | RS485\_A | Bidirectional RS485 A+ | Continuity to T-cable path; no short to B, VCC or GND                                          |
|   3 | RS485\_B | Bidirectional RS485 B− | Continuity to T-cable path; no short to A, VCC or GND                                          |
|   4 | GND      | Power ground           | Confirm common ground and absence of unintended earth loops                                    |

#### T-type conversion cable L20-4 sensor port

| Pin | Signal    | Connects to                            | Caution                                                            |
| --: | --------- | -------------------------------------- | ------------------------------------------------------------------ |
|   1 | Sensor V+ | Positive terminal of sensor power lead | Confirm the sensor's allowed supply equals the DC port voltage     |
|   2 | RS485-A   | Sensor RS485 A                         | Maintain A-to-A polarity; do not guess from wire colour            |
|   3 | RS485-B   | Sensor RS485 B                         | Maintain B-to-B polarity; reversed A/B commonly causes silence     |
|   4 | Sensor V− | Negative terminal of sensor power lead | Use the same ground reference required by the sensor documentation |

The RAK2470's M12-4 interface is documented as carrying both power and data. The T-type cable's M12-4 female-pin port repeats pin 1 power, pin 2 RS485 A+, pin 3 RS485 B− and pin 4 GND. The L20-4 side then exposes sensor power and serial data on pins 1–4. When the RAK920434 cable is inserted for configuration, all field connections must remain within the voltage and current capability of the supply and the RAK2470. Measure **after disconnecting power**, inspect for stray strands and make sure a wire cannot bridge V+ to RS485 or GND.

#### Signal integrity and grounding checklist

Before energizing the bus, verify A-to-A and B-to-B continuity with the sensor isolated, confirm that the sensor supply is within its own rating, and check that no strand bridges V+, RS485 and GND. Follow the sensor manual for shielding and grounding; the reviewed RAK2470 and RAK920434 pages do not prescribe one universal shield-bonding scheme. Keep power wiring separated from the RS485 pair where practical, avoid sharp bends and strain on the L20-4 terminals, attach only one RS485 master, and check for ground-potential differences when the sensor has a separate supply.

### RAK2470 platform specifications relevant to commissioning

The configuration cable is an accessory, so its behavior is inseparable from the RAK2470 configuration it unlocks. The following tables reproduce the specifications that affect connection, polling, radio planning and installation.

#### Radio and LoRaWAN

| Parameter           | Documented value                                       | Commissioning implication                                                                              |
| ------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| Protocol            | LoRaWAN 1.0.3                                          | Set the network-server device profile to LoRaWAN 1.0.3                                                 |
| Regional parameters | RP001-1.0.3                                            | Match the regional-parameters revision in the LNS                                                      |
| Device class        | Class C                                                | Receive windows are available for downlinks; plan power accordingly                                    |
| Supported bands     | EU868, IN865, RU864, US915, AU915, KR920, AS923, CN470 | Select the legal region and sub-band; a gateway must serve that plan                                   |
| Transmit power      | Up to 22 dBm                                           | Regional limits and network settings can reduce the effective value                                    |
| Antenna             | Built-in fiberglass antenna                            | No external antenna connector is listed in the reviewed specifications                                 |
| Antenna range       | 863–928 MHz                                            | Confirm the operating band lies within this range                                                      |
| Antenna VSWR        | Less than 2                                            | A matched integrated antenna is part of the mechanical design; do not open the housing to “improve” it |
| Antenna efficiency  | Greater than 80%                                       | Efficiency enters link-budget calculations, but site loss and noise dominate field range               |
| Maximum gain        | 3 dBi                                                  | Use this value when estimating EIRP only for the applicable band and with legal limits applied         |

#### Serial, power, mechanical and environmental

| Parameter             | Documented value     | Commissioning implication                                                                                       |
| --------------------- | -------------------- | --------------------------------------------------------------------------------------------------------------- |
| RS485 data rates      | 9600 and 115200 baud | Choose one of the documented rates; do not assume unsupported intermediate rates                                |
| Bus capacity          | Up to 32 devices     | Address each sensor uniquely and confirm sensor-specific electrical loading                                     |
| Power input           | 5–12 VDC             | Verify voltage at the connector under load; an unloaded adapter reading can be misleading                       |
| Enclosure material    | Fiberglass           | Inspect for cracks, moisture ingress and damaged threads                                                        |
| Dimensions            | 30 mm × 215 mm       | Plan enclosure or pole clearance and bending radius                                                             |
| Protection            | IP67                 | Protect connectors and seals during assembly; IP67 is not a reason to assemble in wet conditions                |
| Operating temperature | −40 to +85 °C        | Confirm the cable and sensor limits for the actual site; the joint-system limit is the lowest applicable rating |
| Storage temperature   | −40 to +85 °C        | Avoid prolonged storage in condensing or chemically aggressive environments                                     |
| Mounting              | Pole                 | Supplied steel strips support 55–80 mm poles                                                                    |
| Fixing                | 4× M4×20 screws      | Use the supplied mounting kit and verify fastener engagement                                                    |
| Certifications        | CE, RoHS, FCC, ISED  | Keep the declaration and model label with the asset record                                                      |

The RAK2470 datasheet describes a typical industrial topology in which an RS485 network is converted into LoRaWAN and forwarded by a gateway to a cloud server. That is a long-range, low-power architecture rather than a high-throughput streaming link. The configuration process should therefore be designed around **periodic polling and report intervals**, not continuous serial streaming. If an application needs sub-second control, the RAK2470 may not be the right transport; verify the requested latency against IO.Box, network-server and LoRaWAN airtime limits before promising it.

### What IO.Box controls

IO.Box Desktop is the official configuration application for the RAK2470. The quick start lists Windows and macOS builds; Linux support was marked as coming soon at the time reviewed. The application discovers a RAK2470 over the USB configuration connection and presents device model and EUI information before opening the configuration session.

| IO.Box area            | Typical settings or status                                                             | Practical meaning                                                             |
| ---------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Device connection      | Connect Device, model, EUI, Connect                                                    | Selects the intended RAK2470 before editing its configuration                 |
| RS485 interface        | Interface and polling configuration                                                    | Defines baud, bus behavior and the sensor requests the RAK2470 will issue     |
| LoRaWAN                | Device EUI, region, join mode, class, application EUI, application key                 | Establishes how the device identifies itself and joins the network            |
| Confirm Mode           | Per-uplink confirmation request                                                        | Increases downlink traffic and retry risk; use only where needed              |
| ADR                    | Network-controlled data rate                                                           | Usually desirable for stable, stationary links; coordinate with field testing |
| DataRate               | Manual radio data rate                                                                 | Lower rates increase range and time on air; confirm regional rules            |
| TX Power Level         | 0 is the maximum allowed for the selected region; each increment lowers power by 2 dBm | Do not interpret “0” as radio off                                             |
| Data Collection Period | 60–86400 seconds                                                                       | Sets the global report interval; check network-server and power implications  |
| LoRaWAN Status         | Join and network activity                                                              | Confirms whether configuration has produced a working join                    |

The RAK2470 is configured for **Class C** in the documented workflow. That matters during commissioning because a Class C device has a receive path available after uplink and is intended for applications where a gateway-to-device control path is useful. It does not mean the RAK2470 should be used as a continuous circuit-switched modem. Uplinks, acknowledgements, data collection intervals and downlink checks must still respect regional duty-cycle, dwell-time and fair-use constraints.

### Prerequisites and bill of materials

Before touching the hardware, assemble and verify every item below. A short pre-flight check prevents most “IO.Box cannot find my device” failures.

| Item                                | Required condition                                                    | Verification                                                             |
| ----------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| RAK2470 WisNode Bridge Serial Prime | Model label matches and device is not visibly damaged                 | Compare label with order and IO.Box Device EUI                           |
| RAK920434 configuration cable       | SKU 920434; USB-A and M12-4 ends intact                               | Inspect connectors, continuity of molded assemblies and PC USB detection |
| T-type conversion cable             | Supplied 1 m branch, connectors clean                                 | Confirm L20-4 and M12-4 ends match the installation                      |
| Compatible RS485 sensor(s)          | Voltage, current, baud, parity and protocol confirmed                 | Read sensor manual; do not power from an unknown source                  |
| DC power source or supplied adapter | Stable 5–12 VDC at RAK2470 input                                      | Measure before connecting; verify connector polarity                     |
| Windows or macOS computer           | Enough USB-A/USB-C ports; data-capable adapter if needed              | Confirm USB port supplies data, not charge only                          |
| IO.Box Desktop                      | Installed from the official RAKwireless store link                    | Check version and release notes                                          |
| LoRaWAN gateway                     | Serves the intended region and sub-band                               | Verify gateway is online before the join attempt                         |
| LoRaWAN network server application  | Device profile and credentials prepared                               | Confirm LoRaWAN 1.0.3, regional plan and Class C                         |
| Network credentials                 | DevEUI, JoinEUI/AppEUI and AppKey or ABP keys ready                   | Store in a password manager; never paste secrets into a ticket           |
| Mechanical kit                      | Mounting bracket, 4× M4×20 screws, two steel strips                   | Confirm pole diameter is 55–80 mm                                        |
| Tools                               | Metric tools, multimeter, dry cloth, connector caps                   | Use insulated tools; no powered rewiring                                 |
| Records                             | Asset ID, gateway ID, sensor address map, firmware and IO.Box version | Record before and after the change                                       |

Do not power an unverified sensor from the RAK2470 DC path just because the connector fits. The T cable exposes sensor V+ on pin 1 and V− on pin 4, while the RAK2470's DC port supplies the assembly. If the sensor expects 5 V, 12 V or a current beyond the supply, the result may be damage or an unstable bus. Check the sensor label, the DC source and the T-cable wiring against the sensor manual.

### Step-by-step connection and IO.Box configuration

The following procedure follows the published RAK2470 quick start and adds safe field-documentation checkpoints. Exact IO.Box labels can change slightly between releases; where a label differs, use the function rather than memorizing a screenshot.

#### Step 1 — Prepare the work area and identify the exact hardware

Work on a dry, non-conductive bench. Record the RAK2470 label or DevEUI, cable SKU, sensor model, DC supply rating and IO.Box version. Confirm the computer has a free USB Type-A port or a data-capable USB-C adapter, install IO.Box from the official link and verify that the application opens before connecting power.

#### Step 2 — Connect the RS485 sensor to the T-type cable

With power removed, connect the sensor leads to the T cable's L20-4 port according to the sensor manual and the T-cable pinout:

* Pin 1: sensor V+
* Pin 2: sensor RS485-A
* Pin 3: sensor RS485-B
* Pin 4: sensor V−

Use ferrules or terminals appropriate to the connector and wire gauge. Tug each conductor gently to confirm it is captured. Verify that no strand bridges adjacent pins. If the sensor has a shield or drain wire, follow its installation manual and the site's grounding standard rather than assuming the shield belongs on a particular T-cable pin.

#### Step 3 — Insert the RAK920434 configuration cable

Inspect and connect the RAK920434 cable's male and female M12-4 ends between the RAK2470 and the T-type cable as directed by the current quick start. The store describes one end as connecting to the RAK2470 and the T connector cable and the other as a USB Type-A connection to the computer. Do not bend, cut or adapt the M12 shells. Thread the locking nuts by hand until seated; a loose M12 coupling can make IO.Box discovery intermittent.

Keep the cable service loop unstressed. The 1,000 mm main line is intended for a bench or protected commissioning position, not as a permanent overhead drop. Support the cable so the M12 coupling does not carry the laptop or adapter weight.

#### Step 4 — Connect power and verify before opening IO.Box

Connect a stable 5–12 VDC supply to the RAK2470 through the documented T-type cable DC port or supplied power adapter. Confirm polarity and voltage at the correct point before energizing a sensor. If the supply has no current limit, use a suitable bench supply or fused source for first power-up so that reverse wiring cannot deliver unlimited current.

Power the RAK2470 and allow it to stabilize. Observe whether the device becomes visible to the computer. If the computer does not report a USB connection, stop and inspect the RAK920434 cable, USB adapter and M12 seating before changing any configuration.

#### Step 5 — Discover the RAK2470 in IO.Box

Launch **IO.Box Desktop** and allow the operating system to recognize the configuration cable. Click **Connect Device**. The dashboard should present the connected device list with model and EUI information. Compare the displayed model and EUI with the label or asset record. Select the intended RAK2470 with **Connect**.

If multiple devices are attached, choose by EUI rather than by list position. If no device appears, check the Configuration Mode rule before assuming a hardware fault: the RAK2470 may have left its configuration window. Power-cycle it and reconnect through IO.Box as described by RAKwireless.

#### Step 6 — Configure the RS485 interface and polling

Open the RS485 configuration area. Select the documented interface settings for the sensor network. The RAK2470's published host baud rates are **9600** and **115200**; verify the selected rate against the sensor manual and the actual bus. Configure each polling task using the sensor's manual: slave address, function/register map, data type, scaling and timeout. Do not enable polling of addresses that are absent if that causes the bus to spend most of its time waiting for timeouts.

The RAK2470 supports up to **32 RS485 devices**. Address assignment is the commissioning technician's responsibility; two sensors with the same address will collide, and two masters on one pair will corrupt traffic. Before adding many devices, test one sensor at a time and record:

* Sensor model, serial number or asset tag
* RS485 address
* Baud rate and serial framing required by the sensor
* Polled register or command
* Scale factor and engineering unit
* Expected normal response length
* Physical branch, junction or daisy-chain position
* Pass/fail result at the RAK2470 connector
* Pass/fail result in IO.Box
* Pass/fail result at the network server

If IO.Box offers an interface test or polling view, use it to confirm a request and response before moving on. The public RAK2470 quick start does not prescribe one universal register map for all sensors; the sensor manufacturer's register table is authoritative.

#### Step 7 — Set the LoRaWAN parameters

Open **LoRaWAN** in the left menu. Enter or verify the fields shown by the installed IO.Box version:

| Field                     | What to enter                                                           | Notes                                                            |
| ------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Device EUI                | The RAK2470's unique identifier                                         | Read from the device label and confirm in IO.Box                 |
| Region                    | The legal regional band for the site                                    | Gateway and network server must use the same band and sub-band   |
| Join Mode                 | OTAA for normal deployments; ABP only when operationally justified      | OTAA requires JoinEUI/AppEUI, DevEUI and AppKey                  |
| Class                     | Class C                                                                 | Documented operating class for RAK2470                           |
| Application EUI / JoinEUI | From the network-server application                                     | Do not reuse another device's key                                |
| Application Key / AppKey  | Secret generated for this device                                        | Store securely; never include in public screenshots              |
| Confirm Mode              | Usually off unless acknowledgements are needed                          | Confirmed uplinks add downlink traffic and retries               |
| ADR                       | On for stationary, well-covered sites unless testing                    | ADR lets the network manage data rate; follow regional rules     |
| DataRate                  | Manual setting only when appropriate                                    | Lower rate = longer airtime and usually greater range            |
| TX Power Level            | 0 is maximum allowed for the selected region; each step lowers by 2 dBm | “0” is not off                                                   |
| Data Collection Period    | 60–86400 seconds                                                        | Global report period; choose from process and power requirements |
| LoRaWAN Status            | Observe join and activity                                               | Use as one piece of commissioning evidence                       |

A clean way to provision OTAA is to create the LNS application and device profile first, copy the JoinEUI, DevEUI and AppKey exactly, then enter the same values in IO.Box. Confirm there are no leading or trailing spaces. For ABP, the device address and session keys must match the LNS; a mismatch can look like a radio fault even when the hardware is good.

#### Step 8 — Register the device and join the network

In the LoRaWAN network server, register the RAK2470 with the same region, regional-parameters revision and activation mode. The RAK2470 overview specifies LoRaWAN 1.0.3 and RP001-1.0.3, so use those values unless the shipped firmware documentation specifically states otherwise. Set the profile to Class C. Verify that the gateway is connected to the same network and frequency plan.

Trigger the join from IO.Box according to the installed interface. Watch both the IO.Box status and the LNS live data. A successful join is not the same as successful sensor telemetry: it proves network authentication, not RS485 wiring. After join, confirm that an uplink contains a plausible polled value and that the network-server decoder, if any, scales it correctly.

#### Step 9 — Observe Configuration Mode timing

The default configuration window is **30 seconds**; configuration actions extend it to a maximum of **30 minutes**. If the join fails inside the window, the device remains in Configuration Mode so settings can be corrected. After a successful join, expiry closes the configuration port and switches the serial port to RS485. “IO.Box cannot find the device” after a successful join may therefore be expected behavior: power-cycle the RAK2470 and reconnect through IO.Box before declaring a hardware fault.

#### Step 10 — Verify application data and remove the service cable

When the device has joined and the expected sensor value is visible at the LNS, record the complete commissioning state: firmware, IO.Box version, DevEUI, region, join mode, polling tasks, report period, sensor readings and RSSI/SNR. If the site requires permanent logging of serial traffic, use the documented remote configuration or diagnostic features, not an exposed laptop.

For normal deployment, disconnect the computer and remove the RAK920434 cable. Restore the RAK2470-to-T-cable connection exactly as required for field service. Confirm that the M12 coupling is fully seated and tightened, that the DC blanking or connection is protected, and that the cable is not left as a rain-catching loop. The configuration cable belongs in the technician's kit unless RAKwireless specifically requires it for a test procedure.

### Configuration Mode and session management

The 30-second default window is short. A technician who launches IO.Box, updates the laptop or searches for a password can easily let the window expire. To avoid unnecessary power cycles:

1. Open IO.Box and confirm the application is ready before powering the RAK2470.
2. Have the DevEUI, JoinEUI, AppKey, region, polling map and sensor register table available offline.
3. Connect and select the device promptly after power-up.
4. Make a configuration change or read status while the session is open; actions extend the window, up to 30 minutes.
5. Save settings deliberately, then check the join status. Do not close the laptop lid or let the computer sleep during a critical write.
6. If the device joins and the window expires, treat that as the documented transition to RS485 operation. If further configuration is needed, power-cycle and reconnect.

The configuration session should be treated as a change-control window. On a production device, record the before-and-after values, especially the LoRaWAN region, DevEUI, AppKey rotation, polling map and report period. On a multi-tenant LoRaWAN network, a wrong AppKey or DevEUI is not merely a local typo: it can cause a join storm, duplicate device identity or weeks of silent data loss.

### Installation and mechanical deployment

The RAK2470 is designed for pole mounting. The supplied mounting kit uses four M4×20 screws and two steel strips for poles from **55 mm to 80 mm** in diameter. The device is IP67, but that rating applies only when the enclosure and mating connectors are correctly assembled and undamaged. The configuration cable is a temporary service part and should not be used as the final weatherproof closure.

![RAK2470 fixed to its mounting bracket](https://images.docs.rakwireless.com/wisnode/rak2470/quickstart/5.fixing-the-device-to-the-mounting-kit.png)

_Official quick-start image showing the RAK2470 fixed to the mounting kit with four M4×20 screws. Source: RAKwireless RAK2470 Quick Start Guide._

A repeatable field sequence is:

1. **Site survey before mounting.** Confirm LoRaWAN coverage at the pole with the intended gateway and region. Check that the antenna is not enclosed in a metal cabinet, buried behind a large metal structure or placed where snow, ice, vegetation or flooding can block it.
2. **Mount the bracket.** Use the four M4×20 screws and verify that the RAK2470 is secure but not compressed. Select a pole within the 55–80 mm range. If the pole is outside that range, obtain a RAKwireless-approved alternative rather than over-tightening the strips.
3. **Keep service access safe.** The RAK2470 is a sealed cylindrical unit with an M12 connection. Route the T cable so its connector is not under tension and water cannot run down the cable into a horizontal connector. Provide a drip loop where the site standard requires one.
4. **Land the sensor cable.** Use the T-cable L20-4 port and the sensor's documented wiring. Protect exposed connections in a suitable junction box if they are not part of the RAK2470/T-cable sealed assembly.
5. **Protect the DC supply.** Use the intended adapter or a stable 5–12 VDC field supply. Confirm that any external adapter, solar controller or battery system is protected against overcurrent, reverse polarity and surge for the site's environment.
6. **Restore the normal connector configuration.** After removing the RAK920434 service cable, mate the RAK2470 and T cable directly as documented. Confirm threads, gaskets and torque by hand; never leave an open M12 port.
7. **Label the asset.** Record the RAK2470 DevEUI, device name, sensor address, gateway, application, antenna orientation and commissioning date on a weather-resistant label or in the site register.
8. **Recheck telemetry after closing.** Close the enclosure or cabinet, then verify that the next scheduled uplink still arrives. A value that was present only while the laptop was connected is not proof of autonomous operation.

The mechanical integration should also consider the sensor. A RAK2470 mounted high on a pole may be convenient for radio coverage but a poor location for an RS485 sensor that must sit near a tank, pump or conveyer. Use the T cable as intended by the documented lengths and plan a protected junction or extension only when the sensor's electrical and environmental requirements permit it. Do not assume that any 4-core cable can replace the T-type conversion cable without verifying pinout, voltage drop, shielding and connector rating.

### Commissioning acceptance test

A RAK2470 can appear “working” merely because the computer sees a device. A proper acceptance test proves four separate layers: power, local configuration, sensor serial communication and LoRaWAN delivery. Use the following checklist.

| Layer            | Test                                              | Pass criterion                                                        | Evidence                            |
| ---------------- | ------------------------------------------------- | --------------------------------------------------------------------- | ----------------------------------- |
| Power            | Measure the DC input under load                   | Within 5–12 VDC and stable; connector and polarity correct            | Meter reading and photo of label    |
| Physical         | Inspect M12, L20-4 and USB connections            | No bent pins, moisture, strain or loose coupling                      | Installation photo                  |
| IO.Box discovery | Open IO.Box and select the device                 | Model and EUI match the asset record                                  | IO.Box screenshot without secrets   |
| RS485            | Poll one known sensor and observe response        | Valid frame or plausible value; no timeouts                           | Poll result and expected payload    |
| LoRaWAN join     | Trigger or observe OTAA/ABP session               | Join accepted by the intended application                             | LNS event with DevEUI               |
| Telemetry        | Receive a scheduled uplink with sensor data       | Plausible engineering value at the expected interval                  | Uplink log with timestamp           |
| Recovery         | Power-cycle and reconnect if needed               | Device returns to expected state; config window behaves as documented | Brief test note                     |
| Final state      | Remove service cable and restore field connection | Next uplink arrives without laptop                                    | Final LNS screenshot and site photo |

The exact payload format depends on the IO.Box configuration and the connected sensor. Do not invent a decoder before confirming the actual task or payload definition. If a network server displays raw bytes, preserve the raw uplink and the corresponding sensor reading at the same timestamp; that pair lets you verify scaling later without another site visit.

### Worked calculation 1: serial polling time

RS485 polling time affects how many devices can be read in one collection period and whether a slow sensor causes timeouts. The calculation below is illustrative because the actual request and response lengths depend on the sensor's protocol.

Assume an **8N1** UART frame, which uses 1 start bit, 8 data bits and 1 stop bit, or **10 bits per character**. Suppose a Modbus-style request is 8 bytes and a response is 25 bytes, with a 50 ms sensor turnaround/gap. Ignore bus propagation delay for a short bench run and treat the calculation as a planning estimate.

At **9,600 baud**, one character takes:

> 10 bits ÷ 9,600 bits/s = **1.0417 ms**

The 33 characters in the request plus response take:

> 33 × 1.0417 ms = **34.38 ms**

Adding the assumed 50 ms turnaround gives:

> 34.38 ms + 50 ms = **84.38 ms per poll**

For 32 devices, ignoring additional Modbus inter-frame delays, the burst would take:

> 32 × 84.38 ms = **2,700 ms = 2.70 s**

At **115,200 baud**, the same 33 characters take:

> 33 × 10 bits ÷ 115,200 bits/s = **2.86 ms**

With the same 50 ms turnaround, one poll is about **52.86 ms**, and 32 polls are about **1.69 s**. These numbers show only the serial-time component. They do not include retries, sensor processing waits, bad addresses, long register reads or time spent waiting for a network report. If the device has many sensors with longer responses, calculate the actual request and response length from each sensor manual and add margin of at least 20–30% for retries and scheduling jitter.

A second useful check is whether the session can hold all tasks within the chosen Data Collection Period. If the Data Collection Period is 60 seconds and the estimated worst-case polling burst is 10 seconds, there is ample serial headroom; if it is 55 seconds, the margin is only about 9%, which is fragile. The exact relationship between polling tasks, report aggregation and uplink scheduling must be confirmed in the installed IO.Box version and sensor guide; do not assume that “one poll” equals “one LoRaWAN uplink.”

### Worked calculation 2: current and battery budget

RAKwireless's reviewed RAK2470 datasheet gives the supply range (5–12 VDC) but does **not** publish a guaranteed current-consumption figure for the RAK2470 or for an arbitrary sensor. A battery calculation must therefore start with measured current or a conservative vendor figure; the numbers below are **worked assumptions**, not product specifications.

Assume a bench measurement at 12 V gives:

* RAK2470 average current: **70 mA**
* Connected sensor average current: **130 mA**
* Total average current: **200 mA = 0.20 A**

Average power is:

> 12 V × 0.20 A = **2.40 W**

For a 12 V, 7 Ah lead-acid battery with an assumed 50% depth of discharge:

> usable charge = 7 Ah × 0.50 = **3.5 Ah**\
> ideal runtime = 3.5 Ah ÷ 0.20 A = **17.5 hours**

Apply an assumed 80% usable-capacity factor for temperature, aging and converter/inverter losses if one is present:

> practical estimate = 17.5 h × 0.80 ≈ **14.0 hours**

This is why a Class C device with an external sensor should normally be treated as a mains- or solar-backed installation unless the measured duty cycle and energy plan prove otherwise. A solar estimate uses the same measured average power:

> daily energy = 2.40 W × 24 h = **57.6 Wh/day**

If the site has only 5 equivalent peak-sun hours, the panel must provide at least:

> 57.6 Wh ÷ 5 h = **11.52 W** before system losses

At an assumed 70% charge-path efficiency:

> panel sizing ≈ 11.52 W ÷ 0.70 ≈ **16.5 W**

The result is illustrative and deliberately conservative. Measure the actual current in several states: power-up, idle, Class C receive, join attempts, uplink and sensor polling. A 5-minute multimeter reading may miss a 25 mA background draw or a periodic heater, modem or sensor current spike. The sensor manufacturer's peak current and the DC supply's surge capability matter as much as the average.

### Worked calculation 3: airtime and reporting policy

The RAK2470's LoRaWAN side is a low-throughput control and telemetry link. The Data Collection Period range in IO.Box is 60–86,400 seconds. To estimate the maximum number of report periods per day if the device sends once per period:

> reports per day = 86,400 s ÷ Data Collection Period

Examples:

| Data Collection Period | Proposed reports per day | Planning note                                                          |
| ---------------------: | -----------------------: | ---------------------------------------------------------------------- |
|                   60 s |                    1,440 | High activity for Class C; check regional duty cycle and back-end load |
|                  300 s |                      288 | Suitable for fast-changing process values where the network permits    |
|                  900 s |                       96 | A common compromise for industrial monitoring                          |
|                3,600 s |                       24 | Good for slowly changing temperatures, levels or energy totals         |
|               86,400 s |                        1 | Daily logging; confirm that alarms or event reporting exist separately |

These are period counts, not guaranteed uplink counts. Confirmed uplinks, failed joins, retries, downlink responses, network-server duplicates and multiple report tasks can change the actual traffic. Before committing to a 60-second interval on a public network, review regional duty cycle, dwell-time and fair-use policies. On a private network, check gateway capacity and the application's real need for freshness.

### Maintenance, firmware and service access

The RAK2470 has no user-serviceable antenna or internal components in the reviewed documentation. Maintenance is mainly inspection, connector care, supply verification and configuration control. After storms and seasonal extremes, look for water in the T-cable connector, cracked jackets, corrosion, vegetation contact or a loose bracket; never open the sealed housing. Disconnect power before cleaning an M12 or L20-4 interface, replace damaged seals or connectors, and verify DC voltage under load during a polling burst.

Review telemetry trends such as timeouts, missing reports and declining SNR for early signs of water ingress, connector movement, antenna obstruction or network changes. Update firmware only with RAKwireless packages and instructions, recording old and new versions, the date and the matching LNS profile. Back up the IO.Box and network-server settings securely, keep AppKeys out of shared files, and store the RAK920434 cable capped and dry. Because one cable can serve many units, damage during travel can block an entire commissioning day, so include a spare for field teams.

### Troubleshooting

| Symptom                                                     | Likely cause                                                                                                                      | Check                                                                                    | Corrective action                                                                                                            |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| IO.Box does not list the RAK2470                            | Device has exited Configuration Mode, cable is loose, USB adapter is charge-only, driver/application issue or device is unpowered | Confirm power, cable seating, USB data adapter and device status; power-cycle and retry  | Reconnect the RAK920434 cable, use a data-capable port, restart IO.Box, power-cycle RAK2470 and retry during the 30 s window |
| Device appears but cannot be selected                       | Multiple devices in the list or wrong EUI selected                                                                                | Compare the displayed model/EUI with the asset label                                     | Disconnect other devices, select the exact EUI and confirm                                                                   |
| IO.Box disconnects after a successful join                  | Documented transition after the configuration window expires                                                                      | Check whether join succeeded and whether 30 minutes have elapsed                         | Power-cycle the device and reconnect through IO.Box; do not assume hardware failure                                          |
| Join requests are visible but no JoinAccept                 | Region/sub-band mismatch, wrong DevEUI/JoinEUI/AppKey, gateway offline or LNS profile mismatch                                    | Confirm gateway, LNS live log, band and credentials                                      | Correct the regional plan, device profile or keys; retry OTAA                                                                |
| Join succeeds but no sensor readings                        | RS485 A/B reversed, sensor address or baud mismatch, sensor unpowered, wrong poll map or decoder                                  | Test one sensor at the T-cable L20-4 port; inspect IO.Box poll result and raw uplink     | Correct wiring, address, baud or task; verify the network-server decoder                                                     |
| Sensor works on a bench converter but not on RAK2470        | Bench converter settings differ; bus contention; power/ground problem                                                             | Compare baud, parity, address, termination and supply; test with one sensor only         | Match the sensor manual, remove other masters, verify T-cable pinout and supply                                              |
| RS485 timeouts increase with more sensors                   | Address collision, excessive bus load, long turnaround or polling too fast                                                        | Disable all but one task; check addresses and response times; inspect power              | Assign unique addresses, reduce poll rate, fix one fault at a time and re-enable tasks                                       |
| RAK2470 reboots when a sensor is attached                   | DC supply sag, sensor inrush, reversed polarity or connector short                                                                | Measure supply during sensor power-up with a current-limited source                      | Use a supply with adequate surge capability, correct polarity and replace damaged cable                                      |
| USB port cannot see the cable at all                        | Damaged SKU 920434 cable, USB hub/adapter or computer port                                                                        | Try a known-good data port and compare with a second computer; inspect connector pins    | Replace the cable; do not cut or rewire it; verify you have a genuine SKU 920434 accessory                                   |
| Device is found, but IO.Box displays no RS485 data          | IO.Box is connected only for service; the field port may still be in configuration mode or polling is not started                 | Check the active tab, task enable state and Configuration Mode status                    | Complete polling settings, save, join and allow the documented transition to RS485 operation                                 |
| Device joins, but the network server shows incorrect values | Polling task reads the wrong register, byte order is wrong or decoder scale differs                                               | Compare raw bytes with the sensor display and register table                             | Correct the task definition and decoder; re-test with a known value                                                          |
| A previously working unit is silent after service           | T cable was not restored, M12 coupling is loose, water entered or the device was left in a test profile                           | Inspect physical connection and IO.Box status; check power and telemetry after reconnect | Restore the documented T-cable connection, dry and reseat, correct the profile and confirm the next scheduled uplink         |
| Configuration changes are lost or inconsistent              | Session timeout, power interruption or wrong device selected in a multi-device list                                               | Review IO.Box save state, device EUI and timestamps                                      | Reconnect during the window, save again, confirm status and retain a configuration record                                    |

When troubleshooting, change one variable at a time. A simultaneous cable swap, region change, AppKey edit and firmware update makes the result impossible to interpret. Start at the physical layer: DC voltage, connector seating, sensor continuity and one known-good sensor. Then move to IO.Box discovery, serial polling, LoRaWAN join and application decoding.

### Security and operational practices

The configuration cable is an administrative access path. Keep AppKeys and session keys in a password manager or vault, use a patched and encrypted commissioning laptop, and mask secrets in any evidence screenshot. Download IO.Box and firmware only from RAKwireless-controlled links and verify release notes or checksums where provided. Remove SKU 920434 after commissioning; the cable does not authenticate a user, so physical and change-control discipline remain the real protection against unauthorized configuration.

### Procurement, spares and field-kit design

The documented minimum is **one RAK920434 configuration cable**. A single pilot should hold at least one cable and preferably a spare if the schedule is fixed. Each active installation team or bench needs its own cable, plus a team spare, because units are serviced sequentially and a damaged accessory stops the remaining work. Volume deployments can pool and tag cables rather than leave one outdoors at every device.

Neither a spare RAK2470 nor a generic USB-to-RS485 converter replaces the accessory for the documented IO.Box setup. Keep a known-good sensor and test lead in the kit to separate sensor faults from RAK2470 faults. Because SKU 920434 has no published ingress-protection, bend-radius or tensile table, do not treat it as a permanent outdoor diagnostic port; request a RAKwireless-approved design if such a port is required.

### Frequently asked questions

**Is the RAK920434 cable included with the RAK2470?** No. The RAK2470 package includes the RAK2470, mounting kit, one T-type conversion cable and power adapter. The configuration cable is listed as an additional requirement and must be ordered separately.

**Can I configure the RAK2470 without this cable?** RAKwireless states that at least one configuration cable is required to set up and configure the RAK2470 with IO.Box. A generic USB-serial converter is not documented as an equivalent path.

**Can one cable configure several RAK2470 units?** Yes. The cable is a temporary service accessory, so it can be moved from one unit to another after each configuration session, provided connectors are clean, dry and undamaged and the device is powered safely.

**Does the cable stay connected in normal operation?** No, not as a normal field installation. Use it for commissioning, then remove it and restore the documented RAK2470/T-cable connection. If a special diagnostic procedure requires it to remain connected, follow that procedure explicitly and protect the assembly from weather and strain.

**Why does IO.Box stop seeing the device after a successful join?** The configuration window is 30 seconds by default, can be extended to 30 minutes by configuration actions, and closes after a successful join and expiry. The serial port then switches to RS485 communication. Power-cycle the RAK2470 and reconnect through IO.Box to re-enter Configuration Mode.

**What are the cable lengths and connectors?** The store lists a 1,000 mm main line, a 150 mm branch line, two M12-4 connectors (one male and one female) and a USB Type-A connector.

**Is the configuration cable waterproof?** RAKwireless does not publish an ingress-protection rating for this accessory on the reviewed product page. Treat it as a dry commissioning cable and do not leave it exposed outdoors. The RAK2470 itself is rated IP67 when properly assembled.

**Can I use a USB-C hub or desktop USB port?** Use a data-capable USB path and a reliable port. A charge-only adapter, unreliable hub or damaged port can prevent IO.Box from detecting the device. If the computer has only USB-C, use a reputable data adapter and test the cable before travelling to site.

**Which LoRaWAN settings should I start with?** Start with the region and regional plan required by the country and gateway, LoRaWAN 1.0.3/RP001-1.0.3 for the reviewed RAK2470 documentation, Class C, OTAA for a normal deployment, and a Data Collection Period matched to the process. Verify every value against the current LNS and firmware instructions.

**Why is TX Power Level 0 the maximum?** IO.Box documents 0 as the maximum allowed transmit power for the selected region, and each increment of 1 reduces power by 2 dBm. Do not read 0 as “disabled” or “minimum.”

**What is the RS485 A/B pinout?** On the RAK2470 M12-4 connector, pin 1 is VCC (5–12 VDC), pin 2 is RS485\_A, pin 3 is RS485\_B and pin 4 is GND. The T-cable L20-4 port maps pin 1 to sensor V+, pin 2 to RS485-A, pin 3 to RS485-B and pin 4 to sensor V−.

**Can I power a 24 V sensor from the T cable?** Do not assume so. The RAK2470 input range is 5–12 VDC, and the T-cable sensor supply follows the DC arrangement. Confirm the exact sensor voltage and current with the seller and use an appropriately rated external supply if required.

**How many RS485 devices can I attach?** The datasheet states up to 32 devices and lists 9600 and 115200 baud host rates. Actual capacity also depends on sensor electrical loading, response times, polling schedule and bus wiring.

**What should I check before leaving site?** Confirm the device joins, a sensor value arrives at the LNS without the laptop, the RAK920434 cable is removed, the M12/T-cable connection is sealed, the pole mount is secure and the asset record includes the DevEUI, settings and firmware.

### Downloads and technical documents

| Resource                                                                                                                                                               | Use                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| [RAK920434 configuration cable — RAKwireless store](https://store.rakwireless.com/products/configuration-cable-for-wisnode-bridge-serial-prime-rak2470)                | SKU 920434, price, connector count, lengths and stated requirement                   |
| [RAK2470 product overview](https://docs.rakwireless.com/product-categories/wisnode/rak2470/overview/)                                                                  | Product description, features, bands and typical network application                 |
| [RAK2470 quick start guide](https://docs.rakwireless.com/product-categories/wisnode/rak2470/quickstart/)                                                               | Package contents, hardware assembly, IO.Box connection and Configuration Mode timing |
| [RAK2470 datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak2470/datasheet/)                                                                        | Mechanical, electrical, radio, M12-4 and T-cable pin specifications                  |
| [RAK2470 RS485 device configuration guide](https://docs.rakwireless.com/product-categories/wisnode/rak2470/rs485-device-configuration-guide/)                          | RS485 interface and polling configuration, plus network-server connection            |
| [RAK2470 instant configuration uplink](https://docs.rakwireless.com/product-categories/wisnode/rak2470/instant-configuration-uplink/)                                  | Initial configuration report behavior after network activation                       |
| [RAK2470 remote configuration via LoRaWAN downlink](https://docs.rakwireless.com/product-categories/wisnode/rak2470/remote-device-configuration-via-lorawan-downlink/) | Supported remote reads and writes                                                    |
| [RAK2470 maintenance and firmware upgrade](https://docs.rakwireless.com/product-categories/wisnode/rak2470/maintenance-and-firmware-upgrade/)                          | Maintenance, reboot and firmware guidance                                            |
| [IO.Box documentation](https://docs.rakwireless.com/product-categories/software-tools/io-box/)                                                                         | Application installation, connection, LoRaWAN, RS485 and system pages                |
| [IO.Box for Windows](https://apps.microsoft.com/detail/9nbxvlt622bs?hl=en-US\&gl=US)                                                                                   | Official Windows distribution listing                                                |
| [IO.Box for macOS](https://apps.apple.com/us/app/io-box/id6472883259?mt=12)                                                                                            | Official Mac App Store listing                                                       |
| [RAKwireless support](https://www.rakwireless.com/en-us/contact-us)                                                                                                    | Firmware, connector, sensor-compatibility and custom-cable questions                 |
| [LoRa Alliance developer resources](https://lora-alliance.org/lorawan-for-developers)                                                                                  | LoRaWAN specification and regional-parameter background                              |

The reviewed RAK920434 store page does not provide a separate PDF datasheet or downloadable pin schematic. Do not substitute an unofficial wiring diagram for the manufacturer's connector instructions. If a custom cable is needed, obtain written confirmation from RAKwireless before altering the M12 or T-cable arrangement.

### References and validation

This guide was compiled from the RAKwireless **Configuration Cable for WisNode Bridge Serial Prime RAK2470** store page (SKU 920434), the **RAK2470 product overview**, the **RAK2470 quick start guide** and the **RAK2470 datasheet**, plus the IO.Box links cited by the quick start. Connector lengths and types, the RAK2470 radio and serial specifications, M12-4 and L20-4 pinouts, and the 30-second/30-minute Configuration Mode behavior come from those sources. The serial-timing, battery and solar calculations are labelled illustrative: they use stated assumptions, not measured RAK2470 current consumption. No numeric RAK2470 current draw is published in the reviewed specifications, and SKU 920434 has no standalone datasheet, published internal schematic or ingress-protection rating.

Scope limitations must be carried into procurement: the cable is required for IO.Box commissioning but is not included with the RAK2470; RAKwireless describes its system role but publishes no pin-by-pin USB-to-M12 schematic; the reviewed RAK2470 values are 5–12 VDC, LoRaWAN 1.0.3/RP001-1.0.3, Class C, 9600/115200 baud and up to 32 devices, which the LNS and sensor design must match; and no RAK920434, RAK2470, sensor, supply or IO.Box session was physically tested for this review. Replace illustrative assumptions with measurements and the exact sensor manual before deployment.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current RAKwireless documentation before procurement or deployment.

**Related OpenELAB guides:** [RAK2470 WisNode Bridge Serial Prime](rak-rak215030-outdoor-rs485-modbus-to-lorawan-converter.md) · [RAKwireless hub](./) · [RAK2461 WisNode Bridge IO Lite](rak-rak2461-wisnode-bridge-io-lite.md) · [RAK7289V2 WisGate Edge Pro gateway](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md) · [RAK7268CV2 WisGate Edge Lite 2](rak-rak7268cv2-lorawan-wisgate-edge-lite-2-indoor-gateway.md) · [RAK4631 Arduino Core](rak-rak4631-wisblock-lpwan-module-arduino.md) · [RAK7590 coverage and field tester](rak-rak7590-lorawan-field-tester-tablet.md)
