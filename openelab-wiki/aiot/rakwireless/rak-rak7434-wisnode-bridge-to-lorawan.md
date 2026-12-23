---
keywords:
  - RAK7434
  - RAKwireless RAK7434 datasheet
  - 0-5 V LoRaWAN converter
  - RAK7434 voltage analog input wiring
  - RAK7434 AT commands
  - RAK7434 payload decoder
  - RAK7434 The Things Stack
  - RAK7434 WisGateOS setup
  - RAK7434 calibration
  - RAK7434 troubleshooting
description: >-
  RAK7434 0–5 V to LoRaWAN engineering guide: dual analog inputs, wiring, 12–24
  V power, OTAA, WisGateOS, The Things Stack, AT commands, payload decoding,
  calibration and fault isolation.
---

# RAK7434 WisNode Bridge Analog: 0–5 V to LoRaWAN

{% hint style="info" %}
[**RAKwireless RAK7434 WisNode Bridge Analog**](https://store.rakwireless.com/products/wisnode-bridge-rak7432-rak7434) — manufacturer model RAK7434 (0–5 V variant). An exact OpenELAB store SKU could not be confirmed; the link above is the manufacturer's shared product listing, not an OpenELAB SKU. Select RAK7434, the appropriate RF band and antenna. Do not substitute the 4–20 mA RAK7432.
{% endhint %}

### What is the RAK7434?

The RAK7434 is a two-channel industrial voltage-input LoRaWAN end device. It samples DC voltage from sensors with a 0–5 V signal output, converts the sample to a number and transmits the measurements over a LoRaWAN gateway to an application. It lets engineers retrofit analog transducers into long-range wireless monitoring systems without running signal cables all the way to the central station. The gateway and network server are separate from the bridge; this is not a packet forwarder, sensor, relay, or programmable PLC.

![RAK7432 and RAK7434 WisNode Bridge Analog enclosure](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/rak7432-rak7434.png?fm=webp)

_Figure — RAK7432 and RAK7434 WisNode Bridge Analog enclosure. Source: RAKwireless official documentation._

Choose it for tank-level, position, pressure, illumination, temperature and process-condition transmitters **only if the sensor offers a compatible 0–5 V output**. A voltage output is not electrically interchangeable with a two-wire 4–20 mA transmitter or a 0–10 V signal. For loop-powered current transducers use [RAK7432](rak-rak7432-wisnode-bridge-to-lorawan.md); for digital RS485 Modbus equipment consider [RAK7431](rak-rak7431-wisnode-bridge-serial-modbus-rs485-converter.md). For safety-critical control use appropriately certified, wired safety circuits; LoRaWAN monitoring is not a deterministic protection system.

### System architecture and operating modes

![RAK7434 analog signal conversion and LoRaWAN gateway architecture](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/rak7434-datasheet/1.network-structure.png?fm=webp)

_Figure — RAK7434 analog signal conversion and LoRaWAN gateway architecture. Source: RAKwireless official documentation._

The physical path is sensor output → AIN1 or AIN2 → ADC and configured engineering range → LoRaWAN uplink → gateway → LNS → application. Each channel carries a data record; the application converts it into a value, unit and alarm condition. The bridge can send scheduled samples or support a remote query as described by the manufacturer. The official overview does not specify a model-specific remote-query downlink opcode; do not invent a downlink format.

LoRaWAN 1.0.3 supports activation by OTAA or ABP on this product. Class A opens receive windows following transmissions and suits battery-conscious periodic acquisition; B uses beacon/ping slots and requires compatible network support; C listens nearly continuously when not transmitting and is appropriate for mains-powered installations needing lower downlink latency. Actual delay depends on network, traffic and region. Each gateway/server and end device must use a compatible regional channel plan.

### Technical specifications and model boundaries

| Item                           | RAK7434 specification / engineering note                                                                                     |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| Analog signal                  | 0–5 V DC, two inputs                                                                                                         |
| Acquisition specification      | 5 mV acquisition accuracy, 0.1% stated error range (manufacturer wording; not a complete system accuracy budget)             |
| Radio protocol                 | LoRaWAN 1.0.3; A/B/C                                                                                                         |
| Nominal listed regional models | RU864, IN865, EU868, US915, AU915, KR920, plus KR923 as printed in datasheet; confirm actual AS923 variant/firmware with RAK |
| Transmit power                 | Maximum 20 dBm; respect legal EIRP and regional parameter limits                                                             |
| Antenna                        | External omnidirectional antenna on RP-SMA female                                                                            |
| DC supply                      | 12–24 V DC according to dedicated datasheet and quickstart                                                                   |
| USB                            | Micro USB, 5 V / 500 mA; configuration and device power only                                                                 |
| Device rated power             | 1 W maximum per datasheet; budget any external sensor separately                                                             |
| Sensor power                   | VOUT only when DC terminal supply is present; verify actual voltage and available current before use                         |
| Protection on interface        | 18 kV HBM; IEC 61000-4-2 13 kV contact; IEC 61000-4-4 4 kV fast transient                                                    |
| Housing                        | Metal, 93.6 × 100.3 × 24 mm                                                                                                  |
| Enclosure                      | IP31, not a rainproof outdoor enclosure                                                                                      |
| Operating temperature          | −30 to +65 °C                                                                                                                |
| Storage temperature            | −40 to +85 °C                                                                                                                |
| Installation                   | Wall, DIN rail; magnetic mount requires accessory                                                                            |
| Indicators                     | Red USB power, green activity/data                                                                                           |
| Configuration                  | Micro USB, 115200 baud, 8 data bits, no parity, 1 stop bit                                                                   |

The manufacturer describes line-of-sight range beyond 15 km under favorable conditions. Buildings, antenna placement, noise, regional power restrictions and terrain determine real coverage; survey and test the installation rather than using a quoted distance as a guarantee.

#### Source discrepancies that matter

{% hint style="warning" %}
The dedicated RAK7434 datasheet contains a row labeled 0–5 V interface range but prints 0–24 mA. That unit conflicts with the dedicated model description, two voltage inputs and the shared quickstart. Treat RAK7434 as a **0–5 V device**, not a current-loop input. The same datasheet lists VOUT as 12 V DC, while the quickstart says VOUT follows VIN. Use an external sensor supply until voltage, polarity and current budget are confirmed for the actual hardware. Do not connect a 24 V source to an analog input. Ask the manufacturer for verified limits and isolation/common-mode details before deploying.
{% endhint %}

The serial manual names additional region commands and some related models differently from the datasheet. A firmware command accepting a region is not evidence that the hardware is certified or antenna-matched for that band. Read label and system information; follow local frequency and duty-cycle requirements. Source comparison: [RAK7434 datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/rak7434-datasheet/), [shared quickstart](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/quickstart/), [AT manual](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/at-command-manual/).

### Hardware, connectors and mounting

![RAK7434 bottom panel with power, analog inputs, Micro USB, reset and LEDs](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/rak7434-datasheet/2.bottom-panel.png?fm=webp)

_Figure — RAK7434 bottom panel with power, analog inputs, Micro USB, reset and LEDs. Source: RAKwireless official documentation._

![Manufacturer interface pin definition for the RAK7432 and RAK7434 family](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/3.rak7432-rak7434-interface-pin-definition.png?fm=webp)

_Figure — Manufacturer interface pin definition for the RAK7432 and RAK7434 family. Source: RAKwireless official documentation._

| Connection | Purpose and precautions                                                                  |
| ---------- | ---------------------------------------------------------------------------------------- |
| VIN        | Positive DC supply, 12–24 V                                                              |
| GND        | DC supply return/reference; confirm sensor reference arrangement                         |
| AIN1       | Voltage input channel 1                                                                  |
| AIN2       | Voltage input channel 2                                                                  |
| VOUT       | Sensor supply when terminal DC power is available; verify actual level before connecting |
| Micro USB  | Configuration and 5 V bridge-only bench power                                            |
| Reset      | Momentary reboot, not a factory erase                                                    |
| Red LED    | Indicates USB power; absence under terminal DC power is not proof of failure             |
| Green LED  | Flashes during activity/transmission                                                     |
| RP-SMA     | Attach matched antenna before powering radio                                             |

![Wall, DIN-rail and optional magnetic mounting methods for RAK7434](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/rak7434-datasheet/3.mounting-options.png?fm=webp)

_Figure — Wall, DIN-rail and optional magnetic mounting methods for RAK7434. Source: RAKwireless official documentation._

Mount the bridge on a secured wall or DIN rail, keep terminals accessible and strain-relieve cables. Metal cabinets can attenuate radio signals; place the antenna externally with a suitable feedthrough and grounding plan. For wet, dusty or outdoor locations add an appropriately rated enclosure, cable glands, environmental allowance and site-specific surge/lightning mitigation. IP31 does not mean waterproof. Keep analog wiring separated from motors and high-current power wiring; do not assume galvanic isolation from the source documents.

### Bench test and sensor wiring

#### Parts and preparation

* RAK7434 with correct band and antenna.
* Compatible 0–5 V sensor, its electrical specifications and independent rated low-voltage supply (if required).
* Regulated 12 V DC supply for the first terminal test, digital multimeter, and a safe isolated low-voltage calibration source if available.
* Micro USB data cable, computer running serial terminal; [RAK Serial Port Tool](https://downloads.rakwireless.com/LoRa/Tools/RAK_SERIAL_PORT_TOOL_V1.2.1.zip).
* A working LoRaWAN gateway, authorized LNS account and appropriate antenna.

Check which terminal and connector orientation the physical unit uses; do not infer order from the table. Power everything down before altering wiring. Connect the radio antenna. Verify with a meter that the output of the sensor never exceeds 5 V under normal and fault conditions. A 0–10 V sensor requires a separately engineered conditioning circuit whose source impedance, tolerance, common mode and faults are verified; it is not a direct connection.

![RAKwireless analog bridge connected to sensor and DC supply; verify the voltage-input variant](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/2.rak7432-rak7434-bridge-with-connected-sensor-and-power-supply.png?fm=webp)

_Figure — RAKwireless analog bridge connected to sensor and DC supply; verify the voltage-input variant. Source: RAKwireless official documentation._

#### Wiring an externally powered 0–5 V transducer

1. With supplies off, connect bridge VIN and GND to the documented DC source. Check polarity.
2. Power the sensor according to its own datasheet. Connect its voltage-signal output to AIN1. Connect the reference/return as defined by the two devices; only common grounds where permitted and free of hazardous potential differences.
3. Leave AIN2 unconnected until its intended sensor is ready. Do not attach a power lead to it.
4. Verify polarity, sensor output magnitude and absence of short circuits before applying power.
5. Power the bridge and sensor, measure voltage at input relative to the documented signal reference, and confirm with the serial query. Repeat for AIN2 if used.
6. For VOUT-powered operation, first confirm VOUT with a meter under the selected VIN and verify RAK's current rating and sensor startup behavior. The USB port alone cannot energize VOUT. Do not short VIN/VOUT together, backfeed the USB port, or use unverified simultaneous power arrangements.

A 0–5 V sensor producing 2.50 V at midpoint should read close to 2.50 with the default 0:5 range; the acceptable error depends on sensor tolerance, bridge performance, voltage reference and environmental conditions. If the signal exceeds limits, stop and correct the source before testing.

### Serial setup and first diagnostics

Connect the data-capable Micro USB cable. Open the enumerated serial port at **115200, 8-N-1, CR+LF**. RAK bridge firmware uses a distinct AT grammar from RUI3 modules. Commands are case-insensitive; read without an equals sign, write with equals and colon-delimited arguments, where supported test with =?. An informational response normally ends in OK; an error returns ERROR with a numeric code and message. Do not paste multiple writes until each returns successfully.

![RAK Serial Port Tool with serial connection configuration](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/15.rak-serial-tool.png?fm=webp)

_Figure — RAK Serial Port Tool with serial connection configuration. Source: RAKwireless official documentation._

Read-only inventory, one command per line:

```
AT+SYSINFO
AT+VERSION
AT+DEVEUI
AT+REGION
AT+JOINMODE
AT+CLASS
AT+ADR
AT+CHANNEL
AT+AINPERIOD
AT+AINVALUERANGE
AT+AINLPMODE
AT+AINWARMUP
AT+AINREAD
```

Keep DevEUI and serial number in a private asset inventory. Do not publish AppKey, AppSKey, NwkSKey, or credential screenshots. AT+AINREAD is documented as a read command, with channel references 1 and 2; exact returned format may vary with firmware, so inspect actual output rather than assuming a channel argument.

### LoRaWAN setup — WisGateOS built-in network server

Use this path for local/private networks, including sites without internet. Configure the gateway for its correct frequency plan before provisioning the RAK7434.

1. Sign in to the gateway's WisGateOS 2 management interface and open LoRa configuration. Ensure the work mode is Built-in Network Server.
2. In Applications, create a named application. Choose separate keys for individual end devices in a production network, or unified key if deliberately using auto-registration. For unified group registration use matching AppEUI and AppKey, enable Auto Add Device only when appropriate.
3. In the RAK quickstart the application uses CayenneLPP payload and Only forward data object. Validate the bridge's actual type/scale against the raw packet before enabling a generic decoder (see data-format section).
4. Save the application. Under End Devices add a device group, choose OTAA, correct class, 32-bit counter if appropriate/leave default, LoRaWAN 1.0.3; enter the DevEUI from the label or read command. Set the unique AppKey if separate keys are used. Add it to the list, confirm and save.
5. If intentionally using ABP, choose ABP and provision both session keys plus DevAddr on the node and server. Do not reset frame counters to bypass replay protection.
6. Copy identifiers into serial utility only if required; retain factory DevEUI when possible. Use the following recipe, substituting real authorized values. The EU868 example is not for US915/AU915/AS923 installations.

![WisGateOS LoRa configuration page](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/5.lora-page.png?fm=webp)

_Figure — WisGateOS LoRa configuration page. Source: RAKwireless official documentation._ ![Built-in LNS application payload and activation settings](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/9.adding-application.png?fm=webp)

_Figure — Built-in LNS application payload and activation settings. Source: RAKwireless official documentation._ ![Adding a LoRaWAN end device to WisGateOS](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/13.adding-end-device.png?fm=webp)

_Figure — Adding a LoRaWAN end device to WisGateOS. Source: RAKwireless official documentation._

```
AT+DEVEUI=<16 hexadecimal characters>
AT+APPEUI=<16 hexadecimal characters>
AT+APPKEY=<32 hexadecimal characters>
AT+REGION=EU868
AT+CLASS=C
AT+JOINMODE=OTAA
AT+RESTART
```

Do not type angle brackets or spaces in credential values. Standard EUIs are 8 bytes represented by 16 hex digits, and keys are 16 bytes represented by 32 digits; the AT manual's byte labels appear to confuse byte count and hex string length. Restart after the credential, region or join-mode changes. Verify a JOIN\_NETWORK event and then a separate uplink with sensible values. A successful join alone does not verify acquisition, mapping or data forwarding.

![Bridge serial output after successful network join](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/17.rak7432-rak7434-successful-join.png?fm=webp)

_Figure — Bridge serial output after successful network join. Source: RAKwireless official documentation._

### LoRaWAN setup — The Things Stack (TTN or TTI)

Choose this alternative if the gateway forwards to The Things Stack. Use an authorized cluster Console; for community EU1 use [The Things Network Console](https://eu1.cloud.thethings.network/). Register the gateway separately; confirm its connection and regional plan.

1. Create an application with a unique lowercase ID (hyphen permitted), name and description.
2. Add end device; select manual registration. Choose actual regional plan, LoRaWAN 1.0.3 and appropriate regional parameters. Read AppEUI using AT+APPEUI; the UI calls it JoinEUI. Confirm the value.
3. Enter DevEUI and a generated unique AppKey. Choose descriptive end-device ID. Record secrets securely and register.
4. Configure the node with matching identifiers, region and activation mode. For a low-duty periodic monitor use Class A, e.g. the sequence below. If a US915/AU915 gateway has a particular supported sub-band, check the channel mask before setting channels. Change only according to the network configuration.
5. Restart the node; open the device Live Data feed. Look for join request, join accept, application uplink, port, frame counter, frequency, RSSI and SNR. Save one raw payload from a known reference voltage.

![The Things Stack manual OTAA device registration](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/22.adding-a-device-in-otaa-mode.png?fm=webp)

_Figure — The Things Stack manual OTAA device registration. Source: RAKwireless official documentation._ ![Provisioning screen for DevEUI, AppKey and device ID](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/25.registration-data.png?fm=webp)

_Figure — Provisioning screen for DevEUI, AppKey and device ID. Source: RAKwireless official documentation._ ![Serial operating mode and regional band configuration](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/28.setting-up-the-rak7432-rak7434-operating-modes.png?fm=webp)

_Figure — Serial operating mode and regional band configuration. Source: RAKwireless official documentation._

```
AT+JOINMODE=OTAA
AT+CLASS=A
AT+REGION=EU868
AT+APPKEY=<32 hexadecimal characters>
AT+RESTART
```

If DevEUI or JoinEUI differs from the server, update the registration or node deliberately; read back after restarting. In a public network respect fair-use and airtime constraints. Confirm the data rate, permitted power and report interval using actual deployment policy.

![The Things Stack Live Data reception after OTAA](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/31.receiving-data-in-the-live-data-feed.png?fm=webp)

_Figure — The Things Stack Live Data reception after OTAA. Source: RAKwireless official documentation._

### Configure acquisition, sensor scaling and warm-up

The factory voltage range for each RAK7434 channel is 0:5. Keep this default for voltage measurement. AINVALUERANGE maps the input linearly to an application-defined numerical range. The allowed endpoints are −300 to 300, and the two channels can be set independently.

| Setting                          | Meaning                                                  |
| -------------------------------- | -------------------------------------------------------- |
| AT+AINPERIOD                     | 5–43200 seconds; initial 600 seconds                     |
| AT+AINVALUERANGE=channel:min:max | Channel 1 or 2; default 0:5 for RAK7434                  |
| AT+AINLPMODE=0 or 1              | Continuous interface power or switched acquisition power |
| AT+AINWARMUP=milliseconds        | Sensor settling period; initial 1000 ms                  |
| AT+AINREAD                       | Current analog input readback                            |

For a 0–5 V position sensor representing −150 to +150 mm, use this **illustrative bench configuration**, not a universal site setting. Confirm permitted airtime before changing transmission period.

```
AT+AINPERIOD=100
AT+AINVALUERANGE=1:-150:150
AT+AINVALUERANGE=2:0:5
AT+AINLPMODE=0
AT+AINVALUERANGE
AT+AINPERIOD
AT+AINREAD
```

![Acquisition-period command in the serial utility](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/32.ainperiod-command-execution.png?fm=webp)

_Figure — Acquisition-period command in the serial utility. Source: RAKwireless official documentation._ ![Configuring the linear measurement range for analog channel 1](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/33.ainvaluerange-command-execution.png?fm=webp)

_Figure — Configuring the linear measurement range for analog channel 1. Source: RAKwireless official documentation._

The linear conversion is engineering value = minimum + (voltage / 5) × (maximum − minimum). In the illustration, 0 V is −150 mm, 1.25 V is −75 mm, 2.50 V is 0 mm, 3.75 V is +75 mm and 5 V is +150 mm. The payload numeric unit is not automatically labeled in the packet. Assign mm only to that configured channel in the application; avoid applying the same conversion twice. Alternatively keep 0:5 in the device and scale at the backend, which makes later calibration and raw-data retention simpler.

Low-power mode turns off the analog acquisition circuitry and power output between samples. Enable it only after the sensor can tolerate switched supply and settles within its warm-up interval; continuous independently powered sensors must be assessed separately. Take repeated measurements at known steady voltages after changing modes. For example, if a sensor's own manual specifies at least 2 seconds stabilization:

```
AT+AINWARMUP=2500
AT+AINLPMODE=1
AT+AINLPMODE
AT+AINWARMUP
```

![Enabling the low-power analog interface mode](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisnode/rak7432-rak7434/quickstart/34.ainlpmode-command-execution.png?fm=webp)

_Figure — Enabling the low-power analog interface mode. Source: RAKwireless official documentation._

If readings are unstable, return AINLPMODE to 0 and recheck input and supply. Do not assume the reporting interval equals the sensor settling period.

### Complete AT command reference

Each mnemonic below comes from the shared [RAK7432/RAK7434 command manual](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/at-command-manual/). The tables are a practical reference; consult the linked manual for every response and firmware-dependent restrictions. Unless listed read-only or action-only, use bare mnemonic to read and mnemonic=value to write. Restart where indicated. Test (=?) is available for the read/write configuration commands except where the source gives only read or action syntax.

#### LoRaWAN commands

| Command / argument             | Purpose, constraints                                                                                           | Apply     |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------- | --------- |
| AT+DEVEUI=hex                  | Device EUI, 16 hex digits                                                                                      | Restart   |
| AT+REGION=region               | EU433, CN470, CN470ALI, RU864, IN865, EU868, US915, AU915, KR920, AS923 listed in manual; actual model limited | Restart   |
| AT+JOINMODE=OTAA or ABP        | Activation method                                                                                              | Restart   |
| AT+PUBLIC=0/1                  | Private/public sync network flag; default 1                                                                    | Restart   |
| AT+CLASS=A/B/C                 | Device receive class                                                                                           | Immediate |
| AT+APPEUI=hex                  | OTAA JoinEUI, 16 hex digits                                                                                    | Restart   |
| AT+APPKEY=hex                  | OTAA root key, 32 hex digits                                                                                   | Restart   |
| AT+DEVADDR=hex                 | ABP device address, 8 hex digits                                                                               | Restart   |
| AT+APPSKEY=hex                 | ABP application session key, 32 hex digits                                                                     | Restart   |
| AT+NWKSKEY=hex                 | ABP network session key, 32 hex digits                                                                         | Restart   |
| AT+ADR=0/1                     | Disable/enable adaptive data rate, default enabled                                                             | Immediate |
| AT+DATARATE=0..7               | Manual DR index when ADR disabled, region restrictions                                                         | Immediate |
| AT+CONFIRM=0/1                 | Unconfirmed or confirmed uplink; default enabled                                                               | Immediate |
| AT+RETRY=1..8                  | Maximum retry setting for confirmed traffic, default 3                                                         | Immediate |
| AT+CHANNEL=start:end           | Enable contiguous channel IDs for CN470/US915/AU915, read-only in specified other bands                        | Restart   |
| AT+ADDCHANNEL=freq:drmin:drmax | Add permitted custom channel; Hz, valid in EU433/RU864/EU868/KR920/AS923                                       | Restart   |
| AT+RMCHANNEL=freq:drmin:drmax  | Remove custom channel, same permitted bands                                                                    | Restart   |
| AT+CHANMASK                    | Read current enabled-channel bit mask (low ID at right)                                                        | Read      |
| AT+TXPOWER=value               | dBm when ADR disabled; maxeirp − 2n rule in manual; never exceed device or legal limits                        | Immediate |
| AT+PINGNB=N                    | Class B ping slots per beacon cycle: 1,2,4,8,16,32,64,128                                                      | Restart   |
| AT+LPTP=0/1                    | RAK proprietary fragmentation; default off, compatible only with RAK built-in LNS                              | Immediate |

Channel response lists IDs, center Hz, min/max DR. Do not set channel range blindly because a mismatched sub-band can produce intermittent joins. With ADR off you are responsible for selecting legal DR and TX power. Confirmed packets and retries increase airtime and downlink demand; use only when the application needs acknowledgment. LPTP is not a substitute for an interoperable standard payload on external LNSs.

#### Data acquisition commands

| Command          | Format or return                                                  |
| ---------------- | ----------------------------------------------------------------- |
| AT+AINPERIOD     | Read seconds or write =5..43200                                   |
| AT+AINVALUERANGE | Read both ranges, 1:min:max and 2:min:max; write =channel:min:max |
| AT+AINLPMODE     | Read/set 0 or 1                                                   |
| AT+AINWARMUP     | Read/set milliseconds                                             |
| AT+AINREAD       | Read current acquisition data; verify output on hardware          |

#### System commands

| Command           | Purpose                                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------------------- |
| AT+TIMEZONE       | Read/set UTC offset −12..12                                                                             |
| AT+VERSION        | Read firmware version                                                                                   |
| AT+SYSLOGLVL=0..6 | Set console log verbosity; default 0, immediate                                                         |
| AT+ECHO=0/1       | Set echo; returns to off after restart                                                                  |
| AT+RESTART        | Reboot                                                                                                  |
| AT+FACTORY        | Erase and restore factory settings; disruptive, allow about 60 seconds without power interruption       |
| AT+SYSTIME        | Read Unix time in seconds                                                                               |
| AT+DATETIME       | Read LNS-synchronized YYYY/MM/DD hh:mm:ss; requires the relevant LoRaWAN 1.0.3 support                  |
| AT+SYSINFO        | Read model, serial, firmware, vendor and copyright                                                      |
| AT+SLEEP          | Manual event documentation describes re-entering sleep after serial wakeup; verify support before using |

Use factory reset only with approval during a planned bench/service window after preserving settings and reprovisioning credentials. There is no verified public RAK7434 firmware flashing package in the product's chapter set; contact RAK support for the exact revision rather than flashing RUI3 or RAK7432 files.

#### Errors and asynchronous events

| Code | Diagnostic                                                           |
| ---- | -------------------------------------------------------------------- |
| 1    | Command unsupported by the installed firmware                        |
| 2    | Parser rejected syntax; check CR/LF and separators                   |
| 3    | Settings persistence failed; avoid further writes and record version |
| 4    | Device busy; wait and retry a read                                   |
| 5    | Incorrect argument type or count                                     |
| 6    | Resource unavailable                                                 |
| 7    | Argument outside allowed interval                                    |

Events appear asynchronously as EVENT:id:name with optional colon-delimited information. Startup 0 marks initialization complete; 1 JOIN\_NETWORK is successful activation; 2 LEAVE\_NETWORK is reported when the OTAA device loses connectivity (manual describes eight consecutive confirmed uplinks without acknowledgment leading to rejoin); 5 SYSTEM\_WAKEUP follows serial awakening; 6 RESTART precedes reboot. Your parser should not mistake asynchronous lines for an AT response.

#### Regional data-rate lookup

| Region group            | DR0–DR5                                     | DR6–DR7                        | DR8–DR13                                                                     |
| ----------------------- | ------------------------------------------- | ------------------------------ | ---------------------------------------------------------------------------- |
| EU433/RU864/EU868/AS923 | SF12, 11, 10, 9, 8, 7 at BW125 kHz          | DR6 SF7/BW250, DR7 FSK 50 kbps | Reserved in manual                                                           |
| CN470/KR920             | SF12 through SF7/BW125                      | Reserved                       | Reserved                                                                     |
| IN865                   | SF12 through SF7/BW125                      | DR6 reserved, DR7 FSK 50 kbps  | Reserved                                                                     |
| US915                   | DR0–3 SF10 through SF7/BW125; DR4 SF8/BW500 | DR5–7 reserved                 | DR8–13 SF12 through SF7/BW500                                                |
| AU915                   | SF12 through SF7/BW125                      | DR6 SF8/BW500, DR7 reserved    | DR8 onward SF12 through SF7/BW500 (verify Appendix and region spec for DR13) |

The low-band indicative PHY rates for SF12–7/BW125 are respectively 250, 440, 980, 1760, 3125 and 5470 bit/s; DR6 SF7/BW250 is 11000 bit/s. For 500 kHz SF12–7 the shared manual lists 980, 1760, 3900, 7000, 12500 and 21900 bit/s. These are not actual application throughput. High DR indices can correspond to downlink-only operations; don't set an uplink DR just because an appendix lists it. Review [regional parameters](https://resources.lora-alliance.org/technical-specifications) and actual network policy.

### LoRaWAN payload, signed values and custom decoder

The documented frame consists of a series of records with a one-byte channel, one-byte measurement type and signed two-byte big-endian value multiplied by 100. IDs 1 and 2 represent AIN1 and AIN2. The manual's type description says 0x02 while its worked packet uses 0x04. This is a significant protocol ambiguity. For a first commissioning capture use raw uplink data from a known input, check firmware version and explicitly establish the observed type. Do not assume a generic LPP parser handles both correctly.

Manufacturer worked hexadecimal sample (shared family): 010401EF02040474. Record 01 04 01 EF gives channel 1 value 4.95; 02 04 04 74 gives channel 2 value 11.40. The latter is not a plausible raw 0–5 V measurement; it may be current input or a scaled engineering quantity. Use it only to verify the arithmetic. With an illustrative RAK7434 voltage packet 010400FA0204012C and confirmed type 0x04, results are 2.50 V and 3.00 V when both ranges remain 0:5.

The following original JavaScript decoder for The Things Stack intentionally rejects unverified types, truncated frames, unexpected or duplicate channels. Only change EXPECTED\_TYPE after examining raw packets. Set RAW\_VOLTAGE only when both ranges are left 0:5. Test with the server's payload formatter and a known voltage before production use.

```javascript
function decodeUplink(input) {
  const bytes = input.bytes;
  const EXPECTED_TYPE = 0x04; // confirm on your unit
  const RAW_VOLTAGE = true;   // false if device scales values
  if (!bytes || bytes.length === 0 || bytes.length % 4 !== 0)
    return { errors: ["Unexpected record length"] };
  const data = {};
  const warnings = [];
  for (let i = 0; i < bytes.length; i += 4) {
    const ch = bytes[i], type = bytes[i + 1];
    if ((ch !== 1 && ch !== 2) || type !== EXPECTED_TYPE)
      return { errors: ["Unexpected channel/type at byte " + i] };
    const name = "ain" + ch;
    if (Object.prototype.hasOwnProperty.call(data, name))
      return { errors: ["Duplicate channel " + ch] };
    let n = (bytes[i + 2] << 8) | bytes[i + 3];
    if (n & 0x8000) n -= 0x10000;
    data[name] = n / 100;
    if (RAW_VOLTAGE && (data[name] < 0 || data[name] > 5))
      warnings.push(name + ": outside nominal voltage range; check scale");
  }
  data.quantity = RAW_VOLTAGE ? "voltage_V" : "engineering_value";
  return { data: data, warnings: warnings };
}
```

| Test bytes, hex  | Expected with type 04                    |
| ---------------- | ---------------------------------------- |
| 01040000020401F4 | 0.00 and 5.00                            |
| 010400FA0204012C | 2.50 and 3.00                            |
| 0104FFD8         | −0.40, warning if raw voltage configured |
| 010200FA         | Error until type 02 explicitly verified  |
| 010400           | Error, incomplete record                 |

This example is a format-level illustration, not a claim of physical measurement. Use the exact FPort observed in the LNS; the shared manual does not specify a fixed application port in its payload definition. Preserve original bytes, frame counter, reception time and channel scaling metadata. Define bad-data flags rather than silently clamping out-of-range measurements.

### Engineering validation and deployment example

Example: a 0–5 V pressure transducer scaled by the host application from 0 to 10 bar. Keep node output in volts, then compute pressure = V × 2 bar/V. Use sensor specifications, not the bridge range, to determine physical units. At 2.50 V the expected expression gives 5 bar. For alarm monitoring define threshold hysteresis, stale-data timeout and status flags; never use this as a safety interlock. Validate the transducer independently.

1. Identify exact model, serial, firmware, band and antenna. Read back all nonsecret configuration.
2. Verify channel 1 at 0, 1.25, 2.5, 3.75 and 5 V with a stable calibrated reference and DMM; repeat independently for channel 2.
3. Compare serial acquisition, packet bytes and decoded output. Repeat measurements and check noise, drift, and end-to-end error against application requirements.
4. Verify the effect of changing the scale, warm-up and acquisition period; after changes, capture a fresh packet and confirm persistent settings on restart.
5. Deploy one node first. Record packet-delivery ratio, intervals, RSSI/SNR, radio class, ADR, location, antenna orientation, environmental conditions. Inspect sensor failures and communication outages as separate events.
6. Establish an operational dashboard: fresh timestamp, last valid reading, expected interval, battery/supply state if measured externally, missing frames and alarm acknowledgment. The RAK7434 does not magically report unsupported measurements.
7. Archive baseline configurations and decoded test vectors; protect credentials. Apply changes to a pilot device before fleet roll-out.

### Troubleshooting

| Symptom                               | What to inspect and how to isolate                                                                              |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Red LED off with VIN connected        | USB-only red indicator; check measured 12–24 V polarity and green activity rather than relying on red LED       |
| No serial port                        | Data cable, USB power, port ownership, OS serial permissions; try a known data cable                            |
| AT commands ignored                   | 115200 8-N-1, CR+LF; wait through sleep/restart, avoid sending batches                                          |
| VOUT has no voltage                   | USB-only power or low-power acquisition interval; verify on DC supply and confirm revision limits               |
| Input always zero                     | Sensor power and shared reference, correct model/channel, check voltage with DMM, AINLPMODE and warm-up         |
| Input saturated, implausible or noisy | Wrong voltage range, 4–20 mA substituted, ground/reference issue, sensor fault, EMI; stop if overvoltage        |
| Reading different from DMM            | Range scaling, type byte, signed big-endian decoding, scale factor, sensor settling, reference tolerance        |
| OTAA join fails                       | Device/gateway region and channels, AppEUI/DevEUI/AppKey matching, antenna, gateway status and LNS join log     |
| Joins then repeatedly leaves          | Confirmed uplink ACK/retries, downlink capacity, regional limits and weak coverage                              |
| No periodic reports                   | Verify reporting interval (default 600 s), last join and radio events; note external LNS integrations           |
| 100× wrong value                      | Confirm signed integer /100 decoding, then avoid double scaling                                                 |
| One channel missing                   | Inspect raw records and frame length; confirm sensor source and firmware behavior                               |
| Data correct but no app display       | Payload formatter, FPort, integration and channel-to-unit mapping                                               |
| Range short                           | Correct antenna band/gender, cable loss, cabinet shielding, mounting height, RF survey, gateway uplink RSSI/SNR |
| Config lost after reboot              | Read back before and after restart, capture storage errors; consult support rather than repeated factory resets |

### Official documentation, downloads and support

| Resource                                                                                                                  | Purpose                                                                                        |
| ------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| [Product overview](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/overview/)                     | Family architecture and features                                                               |
| [RAK7434 dedicated datasheet](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/rak7434-datasheet/) | Electrical limits, hardware image, installation                                                |
| [RAK7432/RAK7434 quickstart](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/quickstart/)         | Sensor hookup, built-in and The Things Stack examples; complete official illustrated sequences |
| [AT command manual](https://docs.rakwireless.com/product-categories/wisnode/rak7432-rak7434/at-command-manual/)           | All commands, events, payload format and regional DR tables                                    |
| [RAK Serial Port Tool 1.2.1 ZIP](https://downloads.rakwireless.com/LoRa/Tools/RAK_SERIAL_PORT_TOOL_V1.2.1.zip)            | Official direct package link; availability/file contents not verified by execution             |
| [Official manufacturer product page](https://store.rakwireless.com/products/wisnode-bridge-rak7432-rak7434)               | Choose model and band; check current hardware/accessories                                      |
| [RAKwireless Forum](https://forum.rakwireless.com/)                                                                       | Community assistance                                                                           |
| [RAKwireless support](https://www.rakwireless.com/en-us/support)                                                          | Confirm revision-specific electrical limits, payload type and firmware availability            |

### FAQ

**Can I connect a 4–20 mA transmitter directly?** No. Select RAK7432 for current-loop acquisition. A voltage output transducer with suitable reference is required on RAK7434.

**Does the RAK7434 support 0–10 V?** The official specified signal is 0–5 V. Never connect 0–10 V directly; conditioning requires a validated design.

**Can USB power an external sensor?** No. The quickstart states VOUT is not available from USB-only power. Measure VOUT on the actual DC-powered bridge and confirm source limits.

**Can it work without an internet connection?** Yes, with a compatible local gateway and built-in network server. A LoRaWAN network is still required for radio reporting.

**Why does a 2.5 V sensor report zero?** If configured −150 to +150, midpoint is zero by design; read AINVALUERANGE and raw payload.

**Does IP31 allow mounting outdoors?** Not exposed to weather. Use appropriately protected installation.

**Where can I get the firmware?** Use this unit's version and serial number with manufacturer support. The product-specific documentation lists the serial tool, not an independently validated flash image.

### Source coverage and validation

Source review: 24 December 2026. This standalone RAK7434 reference covers the manufacturer's overview, dedicated voltage-input datasheet, shared quickstart, all AT command families, events, data format and regional-rate appendix. The embedded manufacturer figures and linked full source pages are supplied for engineering reference; UI labels may vary by release. The sample decoder and scale calculations are original educational examples. No physical hardware, analog calibration, RF test, network join, firmware flashing or binary ZIP validation was performed. Electrical and protocol ambiguities identified above require actual unit/revision confirmation before field use.

Related: [RAKwireless engineering guides](./) · [RAK7432 current-loop bridge](rak-rak7432-wisnode-bridge-to-lorawan.md) · [RAK7431 Modbus bridge](rak-rak7431-wisnode-bridge-serial-modbus-rs485-converter.md) · [RAK7289V2 / CV2 gateway](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md).
