---
keywords:
  - RAK5010-BG95
  - RAK5010 NB-IoT
  - RAK5010 LTE-M
  - Quectel BG95-M3 tracker
  - RAK5010 pinout
  - RAK5010 AT commands
  - RAK5010 GNSS BLE DFU
description: >-
  RAK5010-BG95 NB-IoT and LTE-M tracker engineering guide: pinouts, sensors, AT
  commands, GNSS, BLE, firmware, power and diagnostics.
---

# RAK5010-BG95 WisTrio NB-IoT / LTE-M Tracker Pro: Engineering Guide

{% hint style="info" %}
**Product:** [OpenELAB RAKwireless WisTrio RAK5010-BG95 Tracker Pro](https://openelab.io/products/rakwireless-wistrio-nb-iot-tracker?variant=45590080880838), verified RAK5010 selection **SKU Rak-410010**. Confirm that the delivered PCB is the BG95-M3 rather than legacy BG96 revision; the RAK5010-M-BG95 option has fewer sensors and different firmware.
{% endhint %}

### What is RAK5010-BG95?

RAK5010-BG95 is a WisTrio cellular IoT tracker and sensor development board that combines a Quectel BG95-M3 modem, Nordic nRF52840 BLE MCU, GNSS receiver and onboard environmental/motion sensors. It supports LTE Cat M1 (LTE-M/eMTC), NB-IoT (Cat NB1 as listed in RAK's board datasheet) and legacy EGPRS where supported by the carrier. It is **not a LoRaWAN device**: it does not integrate a LoRa transceiver, and it connects to mobile networks through a SIM and operator APN. A previous overview's reference to a LoRa antenna should be read against the actual LTE connector and block diagram.

It is suitable for asset tracking, remote environmental measurements, battery-powered cellular telemetry and indoor BLE-to-cellular prototype gateways. GNSS requires adequate sky visibility. The BG95-M3 differs from the original BG96: in custom firmware, stop the cellular connection before acquiring GNSS position. Do not assume simultaneous modem connectivity and GNSS acquisition.

### Variant and architecture selection

| Model           | Modem / firmware                                                      | Sensors                                                                     |
| --------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| RAK5010-BG95    | Quectel BG95-M3; model-specific RAK5010 firmware                      | SHTC3 temperature/RH, pressure, 3-axis motion, ambient light                |
| RAK5010-M-BG95  | Same PCB family and modem, **different non-interchangeable firmware** | Temperature/RH and motion; no pressure or light according to ordering table |
| Earlier RAK5010 | BG96, similar board and compatible RAK AT interface                   | Verify label, loaded firmware and sensor population                         |

Use the stock RAK firmware first to verify cellular and sensor operation. Custom GCC/RUI V2 development or direct Quectel modem AT access requires a separate firmware/hardware development workflow. RAK's legacy AT command set is not RUI3 LoRaWAN AT syntax.

![RAK5010-BG95 top view and interface labels](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/top-view-of-the-board-with-interfaces.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

![RAK5010-BG95 bottom view and connectors](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/bottom-view-of-the-board-with-interfaces.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

![RAK5010-BG95 architecture block diagram](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/block-diagram.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

### Full hardware specifications

| Parameter                          | RAK5010-BG95 board specification                                                                 |
| ---------------------------------- | ------------------------------------------------------------------------------------------------ |
| Microcontroller                    | nRF52840 Arm Cortex-M4 with FPU, 64 MHz                                                          |
| Memory                             | 1 MB Flash, 256 KB RAM                                                                           |
| Cellular modem                     | Quectel BG95-M3                                                                                  |
| LTE modes                          | Cat M1 and Cat NB1 as documented; confirm actual carrier and modem firmware support              |
| LTE FDD band list in RAK datasheet | B1/2/3/4/5/8/12/13/18/19/20/26/28                                                                |
| Legacy GSM/EDGE                    | Hardware supports specified GSM modes; carrier availability varies and many countries retired 2G |
| GNSS                               | GPS, GLONASS, BeiDou, Galileo, QZSS in modem specification                                       |
| BLE                                | BLE 5.0, up to +8 dBm TX; 2 Mbps / 1 Mbps / 500 kbps / 125 kbps                                  |
| SIM                                | NanoSIM and eSIM options; check actual configuration                                             |
| Interfaces                         | Micro-USB, UART, I²C, GPIO, ADC, SWD, battery, solar, separate LTE/GPS iPEX                      |
| Supply                             | 3.3–4.3 V battery operation, 3.7 V typical; compatible 5 V USB/solar charging                    |
| Working temperature                | −35 to +75 °C; extended −40 to +80 °C                                                            |
| Storage temperature                | −40 to +80 °C (board, not necessarily battery)                                                   |

The LTE-M maximum theoretical rates listed by RAK are 300 kbps downlink / 375 kbps uplink; the NB1 values are 32 / 70 kbps. LTE-M uses 1.4 MHz and NB1 200 kHz channel bandwidth in the published table. LTE Class 3 RF power is +23 dBm ±2 dB. GPRS class 33 up to 107/85.6 kbps DL/UL and EDGE class 33 up to 296/236.8 kbps are hardware-reference figures, not guaranteed service throughput. Actual throughput and radio access, PSM and roaming depend on the SIM and operator. See [RAK datasheet](https://docs.rakwireless.com/product-categories/wistrio/rak5010/datasheet/) and [Quectel BG95 information](https://www.quectel.com/).

#### Sensor specifications and interpretation

| Sensor                                | Important parameters                                                                                                                                      |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sensirion SHTC3 temperature           | Vendor board table: ±2 °C typical, 0.01 °C resolution, 0.1 °C repeatability, −40 to +125 °C sensor range, temperature response 5–30 s, drift <0.2 °C/year |
| SHTC3 humidity                        | ±2 %RH typical, 0.01 %RH resolution, 0.1 %RH repeatability, ±1 %RH hysteresis, 0–100 %RH range, 8 s response, <0.25 %RH/year drift                        |
| ST LPS22HB pressure (full model)      | 260–1260 hPa, 24-bit, 4096 LSB/hPa, 0.0075 hPa RMS noise with filter; output rate 1/10/25/50/75 Hz, operating −40 to +85 °C; full accuracy 0–65 °C        |
| 3-axis motion                         | Selectable ±2/4/8/16 g; resolution depends on high-resolution/normal/low-power modes                                                                      |
| TI OPT3001 ambient light (full model) | 0.01 lux resolution at lowest range; up to 83865.6 lux reported full-scale; 550 nm spectral peak, approximate half-power angle 47°                        |

For motion, published mg/digit sensitivity is 1/4/16 at ±2g, 2/8/32 at ±4g, 4/16/64 at ±8g and 12/48/192 at ±16g (high-resolution/normal/low-power). The pressure table lists ±0.1 hPa relative accuracy at 800–1100 hPa, 25 °C; absolute accuracy varies with compensation and temperature. Ambient light results depend on optical window, sensor gain, source spectrum and shading. Sensor-chip measurements do not guarantee finished enclosure accuracy; perform application calibration against a known reference. Note that the RAK datasheet's BLE sensitivity line lacks a negative sign; confirm nRF52840 sensitivity in Nordic's own datasheet rather than treating +95 dBm as valid.

### Pin definition and wiring reference

The board is ESD-sensitive. Power off before rewiring. Do not use a 3.3 V or 5 V debugger at the 1.8 V J9 SWD port.

#### USB, charging and expansion connectors

| Connector / pin    | Signal and purpose                                     |
| ------------------ | ------------------------------------------------------ |
| Micro-B pin 1      | 5 V VBUS (power/charge)                                |
| Micro-B pins 2 / 3 | USB DM / DP                                            |
| Micro-B pin 4 / 5  | NC / GND                                               |
| P1 pin 1 / 2       | Solar positive / GND (maximum solar voltage 5.5 V)     |
| P2 pin 1 / 2       | GND / battery positive                                 |
| J9 pin 1           | 1.8 V default target VTref, not debugger power output  |
| J9 pin 2 / 3 / 4   | SWDIO / SWDCLK / GND                                   |
| J10 pin 1 / 2      | GND / VBAT                                             |
| J10 pin 3          | AIN3 P0.05, selectable ADC or **unshifted 1.8 V GPIO** |
| J10 pin 4          | NRF\_IO1 P0.19, shifted                                |
| J12 pin 1          | EXT\_VREF, external I/O reference                      |
| J12 pin 2          | NRF\_IO2 P0.20, shifted                                |
| J12 pin 3          | NRF\_IO3 P1.02, shifted                                |
| J12 pin 4          | NRF\_IO4 P1.01, shifted                                |

Micro-USB normally connects to the nRF52840 and is used for the RAK command interface and charging. The datasheet mentions board-level resistor rework to route it to the BG95 AT/GNSS/debug ports; that is a hardware engineering alteration, not required for normal use. Avoid it unless following the exact schematic and manufacturer instructions.

![Micro-B USB connector pinout](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/usb-connector-pinout.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

![SEGGER J-Link target-reference pinout](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/j-link-pinout.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

![Example level converter circuitry for expansion I/O](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/typical-converter-circuitry.jpg)

_Source: RAKwireless RAK5010-BG95 datasheet._

For J9 connect target VDD to J-Link pin 1/VTref. The debugger must support the target's voltage. J10/J12 shifted signals use EXT\_VREF from the external logic domain; verify the permissible range from the schematic before attaching a host. AIN3 does not share this level shifter.

#### Internal nRF52840-to-BG95 connections

| BG95 signal | nRF52840 pin   |
| ----------- | -------------- |
| UART TX     | P0.08 (MCU RX) |
| UART RX     | P0.06 (MCU TX) |
| CTS         | P0.11          |
| RTS         | P0.07          |
| RI          | P0.27          |
| STATUS      | P0.31          |
| RESET       | P0.28          |
| PWRKEY      | P0.02          |
| WDISABLE    | P0.29          |
| DTR         | P0.26          |
| AP READY    | P0.30          |
| PSM         | P0.03          |

Use the board-level waveform and schematic for custom firmware. The manufacturer notes RESET and WDISABLE held low at startup and PWRKEY high pulse ≥100 ms (board-level logic). The physical PWRKEY button needs ≥100 ms when off to power the modem on and ≥650 ms before release for controlled power-down. RESET button resets the MCU, not necessarily the modem.

![BG95 power-on timing through PWRKEY (manufacturer circuit reference)](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/turning-on-the-bg96-via-the-pwrkey.jpg)

_Source: RAKwireless RAK5010-BG95 datasheet._

#### LEDs

| Color | Connected device | Function            |
| ----- | ---------------- | ------------------- |
| Green | nRF52840         | Application-defined |
| Blue  | BG95-M3          | Modem status        |
| Red   | BG95-M3          | Network status      |

Do not infer registration solely from an LED. Verify the RAK status and operator/network queries over the command interface. A sleeping device may have all LEDs off and not receive AT commands.

#### Mechanical design and schematic

![RAK5010-BG95 board dimensions](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/board-dimensions.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

![RAK5010-BG95 extension header spacing](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/header-spacing.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

![RAK5010 top mechanical drawing](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/top-view-mechanical-dimension.jpg)

_Source: RAKwireless RAK5010-BG95 datasheet._

![RAK5010 bottom mechanical drawing](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/bottom-view-mechanical-dimension.jpg)

_Source: RAKwireless RAK5010-BG95 datasheet._

![RAK5010 schematic sheet 1](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/schematic-diagram-part-1.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

![RAK5010 schematic sheet 2](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/schematic-diagram-part-2.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

![RAK5010 schematic sheet 3](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/schematic-diagram-part-3.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

Obtain the official [STEP 3D model](https://downloads.rakwireless.com/3D_File/WisTrio/PWB-RAK5010.stp) for enclosure design. Use actual component heights, connector access, battery clearance and antenna ground plane; validate physical fit before fabrication.

### Antennas, GNSS and RF performance

#### LTE antenna

The supplied PCB cellular antenna uses iPEX. Connect to the LTE port, not the GPS port. RAK's antenna table lists 806–960 and 1710–2700 MHz, VSWR ≤1.5, nominal gain listed as 1.0, linear polarization and 50 ohm impedance. The published LTE module bands may include frequencies outside this stated antenna range; select an antenna proven to cover the actual operator's band and installation. Do not transmit without the antenna. The BLE ceramic antenna is onboard.

![LTE iPEX connector location](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/ipex-onboard-connector-for-the-lte-antenna.jpg)

_Source: RAKwireless RAK5010-BG95 datasheet._

![Included LTE PCB antenna and pigtail](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/pcb-lte-antenna-with-pigtail.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

#### Active GPS antenna

![GPS iPEX antenna port](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/ipex-onboard-connector-for-the-gps-antenna.jpg)

_Source: RAKwireless RAK5010-BG95 datasheet._

![GPS active patch antenna](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/gps-antenna.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

| Characteristic                 | Published value                                      |
| ------------------------------ | ---------------------------------------------------- |
| GPS center frequency           | 1575.42 MHz (L1)                                     |
| Receiving range                | 1575.42 ±1.1 MHz, manufacturer table                 |
| Bandwidth, return loss ≤−10 dB | ≥10 MHz                                              |
| VSWR at center                 | ≤1.5                                                 |
| Zenith gain                    | 4.5 dBi typical (specified ground-plane condition)   |
| Axial ratio                    | 3 dB typical, specified ground plane                 |
| Polarization                   | RHCP, 50 ohm                                         |
| Active amplifier               | 27 dB gain, ≤2 dB noise coefficient; 3–5 V DC, 10 mA |
| Operating environment antenna  | −35 to +80 °C, 0–95% RH (antenna rating)             |

The source shows GPS\_EN controlled by nRF52840 through a MOSFET; its prose names P1.09 but subsequent on/off instruction names P1.07. Treat that as an inconsistency, not a validated GPIO instruction. Consult exact schematic/PCB revision and RAK engineering before toggling the raw pin. The stock firmware manages antenna power.

![GPS antenna supply control circuit](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/circuit-diagram.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

![GPS antenna control circuit detail](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/circuit-diagram-2.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

The official datasheet gives the amplifier test limits across normal/high/low temperatures: 27 ±2 dB gain, ≤2 VSWR and ≤2 dB noise coefficient, and environmental soak tests. See the full antenna section for conditions; these are not proof of tracking coverage. GNSS acquisition must occur with the BG95 cellular connection stopped in custom firmware, then network reconnect for upload. Plan state machine timeout and no-fix reporting.

### Power and battery design

#### Recommended limits and charging

| Item                                | Value                                                                 |
| ----------------------------------- | --------------------------------------------------------------------- |
| Battery operating voltage           | 3.3–4.3 V (3.7 V typical)                                             |
| Rechargeable battery recommendation | 3.7 V nominal, 4.2 V charged, 2 A rated discharge, capacity as needed |
| USB charging input                  | 4.5–5.5 V, 500 mA charging current                                    |
| Solar input                         | Compatible 5 V panel, never >5.5 V                                    |
| J9 signals absolute limits          | −0.3 to 1.9 V                                                         |
| USB and solar absolute limits       | −0.3 to 5.5 V                                                         |
| Battery absolute limits             | −0.3 to 4.3 V                                                         |
| External I/O absolute limits        | −0.3 to EXT\_VREF per datasheet                                       |

These absolute bounds are not operating recommendations. Use a compatible rechargeable protected battery, verify polarity at P2, never attach USB or solar to a non-rechargeable battery. Do not use a 12 V panel or supply. The manufacturer advises a battery for stable serial connection during USB configuration. Ensure the battery can support modem bursts; disconnect power before wiring.

![Solar charging via P1 and battery connection](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/battery-charging-via-solar-panel.jpg)

_Source: RAKwireless RAK5010-BG95 datasheet._

#### Manufacturer current measurements

| Mode                                                         | Measured / listed current |
| ------------------------------------------------------------ | ------------------------: |
| nRF52840 active and BG95 NB1 TX at 23 dBm                    |                    200 mA |
| BLE TX at 0 dBm, modem PSM                                   |                      7 mA |
| MCU asleep and modem PSM                                     |                     13 µA |
| Separate lab trace, cellular packet send duration 489.733 ms |                   64.9 mA |
| Separate lab trace, sleep                                    |                   20.5 µA |

The low-power figures require nRF52840 DC-DC mode and sensors asleep. Network attach, GNSS acquisition, retries, BLE central scans, LEDs and regulator losses can dominate the average.

![Manufacturer oscilloscope trace of cellular packet sending](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/oscilloscope-screen-capture-of-lora-packet-sending.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

![Manufacturer sleep-mode oscilloscope trace](https://images.docs.rakwireless.com/wistrio/rak5010/datasheet/oscilloscope-screen-capture-of-rak4600-in-sleep-mode.png)

_Source: RAKwireless RAK5010-BG95 datasheet._

To estimate endurance, separately measure attach, GNSS fix, uplink and sleep duration/current. Example hypothetical 180-second cycle: 200 mA for 2 s, 30 mA for 20 s, and 0.0205 mA for the remaining 158 s gives about 5.57 mA mean, excluding losses; a 2000 mAh nominal cell gives about 359 h theoretical prior to derating and reserve. This is an illustrative calculation, **not a measured battery runtime**. Measure your actual field duty cycle and temperature.

### First commissioning: connect, read logs and identify firmware

#### Prepare hardware

Stock devices come with firmware. Need: correct model, LTE and GPS antennas, activated compatible SIM or the appropriate eSIM service, USB data cable, optional rechargeable battery, serial software, and possibly RAKDAP1 USB-UART adapter or SEGGER J-Link. Confirm operator APN and LTE-M/NB-IoT coverage, and a receiving server you control.

![Official RAK5010-BG95 package contents](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/rzoescy4hwuxkrcayggx.jpg)

_Source: RAKwireless RAK5010-BG95 quick start guide._

With power disconnected, connect antennas and insert SIM by silkscreen; then connect compatible power. Do not assume a consumer LTE phone SIM supports NB-IoT or LTE-M, and do not select GSM unless the operator offers it.

#### Method A: Micro-USB

Connect the micro-USB data cable. Open [Termite](https://www.compuphase.com/software_termite.htm) on Windows or [CoolTerm](https://freeware.the-meiers.org/) on macOS/Linux, select the enumerated port and enable DTR, as documented. Match the firmware's serial settings; USB CDC baud setting may be symbolic depending on firmware. Press RESET and observe logs. Do not confuse a USB charge-only cable with a working data link.

![Micro-USB setup to PC](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/cjkxyja4hkqovtiddklj.png)

_Source: RAKwireless RAK5010-BG95 quick start guide._

![Termite configuration including DTR](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/gpubckbaii9vocy1h32u.png)

_Source: RAKwireless RAK5010-BG95 quick start guide._

Send the following separately and record response:

```
at+version
at+get_config=device:status
```

Expect firmware version and hardware status. If sleeping, reset and send before it enters power-save mode. Do not issue destructive commands to test a connection.

#### Method B: external UART

Use RAKDAP1 (recommended in source) or suitable USB-UART adapter with matching logic voltage, common GND and crossed RX/TX. Refer to the official wiring diagram and J10/J12 reference rails before connecting, never apply arbitrary 5 V to the board. Open the [RAK Serial Port Tool](https://downloads.rakwireless.com/) or compatible terminal, reset, check logs and issue at+version. Verify the exact serial baud and framing against firmware/official screenshot.

![RAK5010-BG95 external UART wiring](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/7.jpg)

_Source: RAKwireless RAK5010-BG95 quick start guide._

![Manufacturer serial-port tool log](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/serialtool_connect.jpg)

_Source: RAKwireless RAK5010-BG95 quick start guide._

![Firmware version read using an AT command](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/13.jpg)

_Source: RAKwireless RAK5010-BG95 quick start guide._

#### Method C: SEGGER RTT logs

Use a compatible debugger, connect as per J9 diagrams (1.8 V VTref, SWDIO, SWDCLK, common GND). Power the target separately through USB. Open [J-Link RTT Viewer](https://www.segger.com/downloads/jlink/), connection USB, Nordic nRF52840\_xxAA, Cortex-M4, one core, SWD. Connect from File > Connect (F2 in vendor screenshot). Reset target if no logs. RTT requires firmware with RTT logging enabled, and is useful alongside BLE.

![RAK5010 connection through J-Link debugger](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/rak5010tojlink.png)

_Source: RAKwireless RAK5010-BG95 quick start guide._

![J-Link to 1.8 V target wiring detail](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/jlinkdiagram.png)

_Source: RAKwireless RAK5010-BG95 quick start guide._

![SEGGER target device selection](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/wmoh5e7i8n6gxxr9h4o9.png)

_Source: RAKwireless RAK5010-BG95 quick start guide._

#### Method D: BLE Nordic UART Service

Install Nordic nRF Connect Mobile, turn on BLE, reset the board and connect to RUI-… promptly (default advertising stops after 60 seconds without a connection). Open Nordic UART Service, write the UTF-8 AT command to RX characteristic, enable notifications from TX if offered and check RTT/serial output. Send at+version first, without exposing credentials.

![Nordic UART Service shown in nRF Connect](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/nordic-uart-service-in-the-nordic-app.png)

_Source: RAKwireless RAK5010-BG95 quick start guide._

![RX characteristic for AT command write](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/r7j95cqwrevod7qtvcsv.jpg)

_Source: RAKwireless RAK5010-BG95 quick start guide._

### Complete documented RAK AT command reference

These are the board firmware's commands, not direct Quectel AT commands. Enter one line at a time and read the response. The placeholders X/Y, HOST, OPERATOR and PAYLOAD must be substituted; do not send them literally.

| Command                                               | Parameter / purpose                                                |
| ----------------------------------------------------- | ------------------------------------------------------------------ |
| at+version                                            | Firmware version                                                   |
| at+get\_config=device:status                          | Board hardware status                                              |
| at+set\_config=device:restart                         | Restart device                                                     |
| at+set\_config=device:sleep:X                         | X=1 sleep, 0 wake if interface accessible                          |
| at+set\_config=device:cellular:X                      | X=0 close modem connection, 1 open                                 |
| at+scan=cellular                                      | Scan available cellular networks                                   |
| at+set\_config=cellular:(AT\_COMMAND)                 | Forward parenthesized native Quectel command                       |
| at+set\_config=cellular:HOST:PORT:LONG:SHORT:APN:MODE | Target server and operator; 0 GSM, 8 Cat M1, 9 Cat NB1             |
| at+send=cellular:PAYLOAD                              | Send application data                                              |
| at+set\_config=cellular:send\_interval:X:Y            | X=1 enable loop, 0 disable; Y milliseconds >150000                 |
| at+set\_config=hologram:DEVICE\_KEY                   | Configure activated Hologram SIM key                               |
| at+send=hologram:user:PAYLOAD                         | Send custom data to Hologram                                       |
| at+send=hologram:sensor                               | Send the current sensor data to Hologram                           |
| at+set\_config=ble:work\_mode:X:Y                     | X=0 peripheral, 1 central, 2 beacon scan; Y=0 normal, 1 long range |

Source: [full RAK AT manual](https://docs.rakwireless.com/product-categories/wistrio/rak5010/at-command-manual/). For native AT syntax, query a suitable Quectel BG95-M3 AT command manual. Command surface depends on RAK firmware version; do not copy RAK3172 LoRaWAN commands.

### Cellular network setup and first TCP payload

#### Choose an operator and APN

First scan and record available operators:

```
at+version
at+get_config=device:status
at+scan=cellular
```

Alternative supported wrapper: at+set\_config=cellular:(AT+COPS=?). Scanning can take at least 30 seconds; wait for results and avoid issuing repeated scans while modem is busy. Check SIM status as applicable using native commands wrapped in RAK format, e.g. AT+CPIN?, AT+CSQ, AT+COPS?, AT+CEREG?. Verify operator support and provisioning rather than assuming a scan result means a usable subscription.

![Scanning available cellular networks](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/24.jpg)

_Source: RAKwireless RAK5010-BG95 quick start guide._

#### Configure a manual connection

The manufacturer uses a legacy GSM provider example. This rewritten LTE-M example intentionally uses placeholders and a documentation-only IPv4 address—replace with your own active operator long/short name, APN, server IP and port. Use 9 instead of 8 for an operator-supported NB1 configuration. Continue only after each command succeeds.

```
at+set_config=cellular:(AT+COPS=1,0,"OPERATOR_LONG_NAME",8)
at+set_config=cellular:(AT+COPS?)
at+set_config=cellular:(AT+QICSGP=1,1,"YOUR_APN","","",1)
at+set_config=cellular:(AT+QIACT=1)
at+set_config=cellular:192.0.2.10:12111:OPERATOR_LONG_NAME:OPERATOR_SHORT:YOUR_APN:8
at+send=cellular:123456
```

The source's QICSGP example uses empty username/password and auth mode 1; if the actual APN requires different parameters, use those supplied by the carrier and Quectel documentation. 192.0.2.10 is reserved for examples and is not a reachable test server. Do not send data to an unrelated public IP. Open a listener only in an isolated lab network or on a properly secured server you administer; use a private APN/VPN or authenticated encrypted production protocol as appropriate.

![Sending a test payload through cellular](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/30.jpg)

_Source: RAKwireless RAK5010-BG95 quick start guide._

![Receiving-side terminal showing the payload](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/muvnk5vma57gwns6apo9.jpg)

_Source: RAKwireless RAK5010-BG95 quick start guide._

#### Example receiving server

On a host within a controlled test network reachable from the SIM, create a TCP listener using Python. This is a temporary plain-TCP diagnostic listener, not Internet-hardened production software. Select a protected binding/interface, firewall it and remove it after the test. The operator APN must allow the path; CGNAT/private APNs may require a specific architecture.

```python
import socket

HOST = "0.0.0.0"  # lab interface only; restrict access via firewall
PORT = 12111
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as server:
    server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server.bind((HOST, PORT))
    server.listen(2)
    server.settimeout(120)
    print("Listening for a test packet...")
    conn, peer = server.accept()
    with conn:
        conn.settimeout(10)
        print("Received:", repr(conn.recv(1024)))
```

When properly configured, the manual send should produce Received: b'123456'. Verify the real received bytes, source session and timestamp; TCP can split a stream across reads, so use framing for production messages. Do not assume a successful modem AT response proves server delivery.

#### Automatic periodic sensor upload

Once manual upload works, configure automatic sending with a supported interval:

```
at+set_config=cellular:192.0.2.10:12111:OPERATOR_LONG_NAME:OPERATOR_SHORT:YOUR_APN:8
at+set_config=cellular:send_interval:1:180000
at+set_config=device:restart
```

Replace the reserved example IP. Interval must be greater than 150000 ms; the 180000 ms example is three minutes. After restart, the tracker attempts attach, sends sensor data, sleeps, wakes and attempts the next GNSS fix and packet. On sleep all LEDs can be off; to stop the loop, reset and issue the disable command before it sleeps again:

```
at+set_config=cellular:send_interval:0:180000
```

![Set the automatic send interval](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/33.jpg)

_Source: RAKwireless RAK5010-BG95 quick start guide._

![Periodic transmission and sleep-loop serial log](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/35.jpg)

_Source: RAKwireless RAK5010-BG95 quick start guide._

#### Interpret stock telemetry and validate position

Stock packets may be delimited text, with Acc, Tem, Hum, Pre, Lig, latitude/longitude hemisphere flags and Battery. For example (illustrative values only):

```
Acc:12.00,-8.00,1000.00; Tem:24.10;Hum:50.00; Pre:1013.2; Lig:120.0; Lat(0-N,1-S):0,4808.000000,Lon(0-E,1-W):0,01134.000000; Battery:3.95;
```

The latitude/longitude fields in RAK's example use NMEA degrees/minutes, not decimal degrees. A parser can separate degrees and minutes and apply the hemisphere sign. For example:

```python
def degrees_minutes_to_decimal(raw, negative=False):
    value = float(raw)
    deg = int(value // 100)
    minutes = value - deg * 100
    if not 0 <= minutes < 60:
        raise ValueError("invalid minutes")
    result = deg + minutes / 60
    return -result if negative else result
# For a valid fix only:
print(degrees_minutes_to_decimal("4808.000000"))  # ~48.133333
```

In production confirm exact payload schema and units on your firmware; reject missing/invalid fixes and out-of-range coordinates, validate sensor values, handle absent pressure/light on M variant, and store device identity and timestamps. Do not track people without consent or publish real device coordinates and SIM details.

#### Hologram integration

For an activated Hologram IoT SIM and supported service use its dashboard to obtain the device key, then the documented firmware commands:

```
at+set_config=hologram:YOUR_DEVICE_KEY
at+send=hologram:user:OpenELAB-test
at+send=hologram:sensor
```

Verify receipt in the authorized Hologram dashboard. This is a legacy vendor-supported integration path; check current Hologram service compatibility and cost. Do not publish the secret device key.

### BLE peripheral, central and beacon modes

Firmware v3.0.0.6 and later in the manufacturer's guide supports three modes:

| Command example                   | Mode                               |
| --------------------------------- | ---------------------------------- |
| at+set\_config=ble:work\_mode:0:0 | Peripheral, normal range (default) |
| at+set\_config=ble:work\_mode:1:0 | Central, normal range              |
| at+set\_config=ble:work\_mode:2:0 | Beacon scanning                    |
| at+set\_config=ble:work\_mode:0:1 | Peripheral, long-range BLE mode    |

Peripheral is for phone configuration and DFU. Advertising timeout is 60 seconds if not connected; connected sessions stay active according to the guide. Central initially advertises in peripheral mode for 30 seconds, then switches to central and becomes invisible to normal phone scans; RAK documents up to 20 BLE sensor nodes. Actual supported sensor protocol must be implemented. Beacon scan mode suits beacon-observation applications; use UART to configure when device no longer advertises. Check privacy and battery impact of scanning and avoid storing unneeded identifiers.

### Firmware upgrade and recovery: SWD and BLE DFU

The official datasheet currently lists v3.0.0.15 for RAK5010-BG95. Download the [manufacturer firmware ZIP](https://downloads.rakwireless.com/Cellular/RAK5010/Firmware/RAK5010_Latest_Firmware.zip) via [datasheet firmware section](https://docs.rakwireless.com/product-categories/wistrio/rak5010/datasheet/). Check release notes and file/model; do not infer that RAK5010-M-BG95 uses the same image. Keep settings and record original firmware version, and ensure stable power before a flash.

#### J-Flash programming with SEGGER

1. Install [J-Link software/J-Flash](https://www.segger.com/downloads/jlink/). Create project; select Nordic Semi nRF52840\_xxAA, SWD (not generic JTAG), 4000 kHz as in vendor procedure, lowering if needed.
2. Wire J9 to the debugger using the 1.8 V target reference diagram; power board by USB.
3. Extract the appropriate precompiled HEX for the exact board variant. Open HEX in J-Flash and use Target > Connect, then Target > Production Programming as instructed. Avoid erase/production programming without a verified image or backup; it can replace firmware and settings.
4. Wait for completion, disconnect programmer after power-down, restart and issue at+version and at+get\_config=device:status. Retest manual connection before enabling periodic sleep.

![J-Flash nRF52840 target selection](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/h3wken4r8z0rfbznrgrc.png)

_Source: RAKwireless RAK5010-BG95 quick start guide._

![J-Flash SWD interface and speed](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/hil2ag7u5vavbgpluu1c.png)

_Source: RAKwireless RAK5010-BG95 quick start guide._

![RAK5010-BG95 debugger connection](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/hx3crsaspcr2aadaesnc.jpg)

_Source: RAKwireless RAK5010-BG95 quick start guide._

#### BLE Secure DFU

1. Save the correct inner RAK5010\_dfu\_\*.zip from the manufacturer archive to your phone (do not select the outer firmware collection).
2. Reset the tracker; within 60 seconds, connect RUI-… in Nordic nRF Connect.
3. Open Secure DFU Service and use the Buttonless DFU characteristic/write dialog to switch to bootloader mode. Follow the manufacturer UI screenshots and do not send unrelated bytes.
4. Re-scan; connect DfuTarg, choose DFU, select Distribution packet (ZIP), choose the matching package.
5. Maintain power and BLE range while update runs. After reboot connect to the normal RUI device, check version and sensor status and repeat the first uplink.

![Secure DFU service](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/wwbnonxp1ugf6jtckbm6.png)

_Source: RAKwireless RAK5010-BG95 quick start guide._

![Buttonless DFU](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/qxw4hh00xqmcv85df1f7.png)

_Source: RAKwireless RAK5010-BG95 quick start guide._

![DfuTarg bootloader target](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/g2v0fkj63cbuwtt24mht.jpg)

_Source: RAKwireless RAK5010-BG95 quick start guide._

![Select distribution packet ZIP](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/pqnewr61x87nv5nrxovs.png)

_Source: RAKwireless RAK5010-BG95 quick start guide._

![BLE DFU upgrade progression](https://images.docs.rakwireless.com/wistrio/rak5010/quickstart/nzilnqodbz6x33uvnpp4.jpg)

_Source: RAKwireless RAK5010-BG95 quick start guide._

If the device is in BLE central mode or sleeping, use reset/serial to return to peripheral before DFU. For a failed upgrade, revisit DfuTarg and use the matching ZIP or follow the SWD recovery procedure. The [official quick start](https://docs.rakwireless.com/product-categories/wistrio/rak5010/quickstart/) contains all screenshots.

### Troubleshooting matrix

| Failure                        | Check                                                                                     | Pass condition                                 |
| ------------------------------ | ----------------------------------------------------------------------------------------- | ---------------------------------------------- |
| No power                       | P2 polarity, battery voltage/capability, USB/solar voltage, PWRKEY                        | MCU/LED status and serial enumeration          |
| No command response            | Correct port; DTR; firmware awake; UART logic/reference; reset before sleep               | at+version response                            |
| BLE absent                     | Reset within 60 s; peripheral mode; central timeout 30 s; phone permissions               | RUI-… visible and accessible                   |
| SIM not registered             | SIM/provider provisioning, antenna, band, MODE, network scan, APN                         | Registration and context activation            |
| Manual send but no server data | Target IP and port, APN reachability, firewall, listener, protocol; actual bytes          | Receiving host logs test payload               |
| No auto packet                 | Automatic interval >150000 ms, settings persisted, reboot, sleep/wake logs                | Repeated valid packets                         |
| No GNSS location               | Open sky, GPS antenna, cellular/GNSS concurrency restriction, time to fix; validate flags | Plausible valid position before upload         |
| Missing pressure/light         | Check exact M vs full variant, stock firmware and device status                           | Only installed sensors reported                |
| Resets during modem TX         | Battery burst capability, cable voltage drop and supply margin                            | Stable packet send without reboot              |
| High idle drain                | BLE mode, GNSS/antenna power, modem PSM, MCU DCDC, sensors asleep                         | Measured current per state                     |
| J-Link can't connect           | Target 1.8 V VTref and wiring, SWD and device target                                      | Correct target and RTT logs                    |
| BLE DFU fails                  | Correct inner ZIP, battery, bootloader DfuTarg, matching target                           | Correct post-update version and healthy status |

### Downloads and official source map

| Official resource                                                                                                  | Contents                                                                                                  |
| ------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| [RAK5010-BG95 overview](https://docs.rakwireless.com/product-categories/wistrio/rak5010/overview/)                 | Product variants, BG95/BG96 difference, GNSS/cellular constraint                                          |
| [Quick start](https://docs.rakwireless.com/product-categories/wistrio/rak5010/quickstart/)                         | Package, wiring, log paths, manual/automatic cellular, BLE, J-Flash, DFU screenshots                      |
| [AT command manual](https://docs.rakwireless.com/product-categories/wistrio/rak5010/at-command-manual/)            | All documented board commands                                                                             |
| [Datasheet](https://docs.rakwireless.com/product-categories/wistrio/rak5010/datasheet/)                            | Mechanical/electrical, frequency bands, full pinouts/sensors, antennas, schematics, firmware and ordering |
| [Latest RAK firmware ZIP](https://downloads.rakwireless.com/Cellular/RAK5010/Firmware/RAK5010_Latest_Firmware.zip) | Matching firmware and inner BLE distribution packet                                                       |
| [3D STEP model](https://downloads.rakwireless.com/3D_File/WisTrio/PWB-RAK5010.stp)                                 | Enclosure design                                                                                          |
| [RAK download centre](https://downloads.rakwireless.com/)                                                          | Serial tool and official resources                                                                        |
| [Quectel](https://www.quectel.com/)                                                                                | BG95-M3 modem AT and TCP/IP documentation                                                                 |
| [SEGGER J-Link](https://www.segger.com/downloads/jlink/)                                                           | RTT Viewer and J-Flash                                                                                    |
| [Nordic nRF Connect](https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-mobile)                 | BLE configuration and DFU                                                                                 |
| [Hologram dashboard](https://dashboard.hologram.io/)                                                               | Optional SIM management service                                                                           |

### Frequently asked questions

**Is RAK5010-BG95 LoRa or LoRaWAN?** No, it is cellular LTE-M/NB-IoT/EGPRS plus BLE/GNSS. It does not register via LoRaWAN OTAA.

**Can the BG95 use GNSS and cellular at the same time?** RAK documents that the BG95-M3 custom firmware must stop cellular before GNSS acquisition. Schedule fixes, then reconnect to upload.

**What is the difference between RAK5010 and RAK5010-M?** For the BG95 versions, the M variant omits pressure and light sensors and needs different firmware. The old non-BG95 model uses BG96.

**Why is the BLE device not displayed?** The default peripheral broadcasts for 60 seconds after reset unless paired; central mode switches after 30 seconds.

**How do I confirm the tracker really sent data?** Confirm the receiving server has the exact payload and time, not only a modem/serial acknowledgment.

### Source coverage and validation

Reviewed 23 December 2026 against all four RAK5010-BG95 official chapters: product overview, Quick Start, AT Command Manual and Datasheet. Includes complete board pin/AT command references, all technical datasheet drawings and selected procedural screenshots with direct manufacturer attribution. The manufacturer text has several inconsistencies (LoRa antenna term, BLE sensitivity sign, GPS power GPIO); these are explicitly flagged instead of guessed. ZIP/STEP URLs are vendor-provided destinations and the binary contents were not independently downloaded. Python/manual examples are instructional and were source-reviewed, not run on physical hardware or a cellular operator.
