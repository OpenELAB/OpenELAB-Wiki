---
keywords:
  - RAK4631 Arduino
  - RAK4631 pinout
  - WisBlock nRF52840 SX1262
  - RAK4631 LoRaWAN OTAA
  - RAK4631 bootloader
  - RAK4631 Meshtastic
  - RAK4631 Sidewalk
description: >-
  Develop with RAK4631 Arduino: full pinout, LoRaWAN OTAA, power, WisBlock
  assembly, Meshtastic, bootloader recovery and Amazon Sidewalk.
---

# RAK4631 WisBlock Arduino LPWAN Module: Pinout, LoRaWAN and Meshtastic

{% hint style="info" %}
[**RAKwireless RAK4631 Arduino nRF52840 + SX1262 WisBlock Core at OpenELAB**](https://openelab.io/products/rakwireless-rak4631-nordic-nrf52840-ble?variant=45581510541510)**.** Verified Arduino EU868 variant: **Rak-115000** (not RUI3 SKU Rak-115009). Confirm the regional frequency before ordering. The base board, antennas and sensors must match the intended application.
{% endhint %}

### What is the RAK4631?

The RAK4631 is a compact, programmable WisBlock Core for low-power wireless devices. It combines Nordic's nRF52840 microcontroller (Arm Cortex-M4F with BLE) and Semtech's SX1262 sub-GHz LoRa radio in the RAK4630 module on a 20 × 30 mm carrier. Add a WisBlock Base, power, antennas and optionally sensors to build a standalone node. It is not a complete gateway, and the bare Core has no USB connector or battery charger of its own. This guide is for the Arduino/UF2 version; a RUI3 version (RAK4631-R) uses a different firmware/bootloader environment.

![RAK4631 WisBlock Core board overview](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/datasheet/rak4631overview.png?fm=webp)

_Source: RAKwireless, datasheet._

![RAK4630 radio module integrated on RAK4631](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/datasheet/rak4630-rak4631.png?fm=webp)

_Source: RAKwireless, datasheet._

### Which development path should I choose?

| Goal                           | Firmware and tools                                        | What you need                                                                 |
| ------------------------------ | --------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Custom LoRaWAN sensor          | Arduino BSP + SX126x-Arduino library or PlatformIO        | LoRaWAN gateway and network server; regional plan and credentials             |
| Direct LoRa radio experiment   | Arduino SX126x P2P examples                               | Two compatible radios configured with the same RF settings; no network server |
| Off-grid messaging             | Meshtastic UF2                                            | Compatible peer node and phone/USB client                                     |
| Managed AT-command integration | RAK4631-R / RUI3                                          | Correct RUI3 firmware and RUI3 guide; not the Arduino API                     |
| Amazon Sidewalk evaluation     | Dedicated Sidewalk firmware                               | RAKDAP1, Sidewalk coverage in the US, AWS account and provisioning            |
| Battery-operated monitoring    | Arduino or appropriate network firmware, low-power design | Compatible base, sensor, rechargeable battery and power budget                |

Use the [Meshtastic Starter Kit guide](rak-rak4631-wisblock-meshtastic-starter-kit-for-lora.md) if you want a preconfigured messaging device. For a LoRaWAN infrastructure installation, see [RAK7289V2 gateway](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md).

### Technical specifications

| Parameter              | Value / scope                                                                 |
| ---------------------- | ----------------------------------------------------------------------------- |
| MCU                    | nRF52840, 64 MHz Arm Cortex-M4F                                               |
| Memories               | 1 MB Flash, 256 KB RAM                                                        |
| Radio                  | SX1262 sub-GHz LoRa, BLE 5.0 via nRF52840                                     |
| LoRa channel bandwidth | 7.8–500 kHz, depending on firmware/radio mode                                 |
| Protocol               | LoRaWAN 1.0.2 in Arduino Core datasheet; LoRa point-to-point; BLE             |
| LoRa output            | Up to +22 dBm hardware PA boost; regional legal limits and antenna gain apply |
| BLE output             | −20 to +4 dBm in 4 dB steps                                                   |
| Interfaces             | Native USB, 2 UARTs, 2 I²C buses, QSPI, ADC, GPIO, NFC pins, SWD              |
| Operating temperature  | −40 to +85 °C module rating; battery and peripheral limits may differ         |
| Core dimensions        | 20 × 30 mm                                                                    |
| Supply                 | 2.0–3.6 V MCU domain; normally 3.3 V via base board                           |
| Antennas               | Separate LoRa and BLE miniature RF connections                                |

Source: [RAK4631 datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak4631/datasheet/). RUI3 documentation may quote LoRaWAN 1.0.3 for the RAK4630; do not assume that firmware specification applies to the Arduino example.

#### Select the hardware frequency before programming

| Core marking | Supported regional plans                                |
| ------------ | ------------------------------------------------------- |
| RAK4631(L)   | EU433, CN470                                            |
| RAK4631(H)   | EU868, US915, AU915, KR920, AS923-1/2/3/4, IN865, RU864 |

The region in the firmware, the gateway channel plan, and the antenna must all match the deployed country and hardware variant. US915 and AU915 also require the appropriate channel/sub-band configuration for the network server. Verify local spectrum rules; selecting a firmware region does not make the hardware compliant by itself.

#### Current consumption and supply domains

| Mode from manufacturer datasheet      | Current |
| ------------------------------------- | ------: |
| LoRa TX at +17 dBm, BLE asleep        |   92 mA |
| BLE TX +4 dBm, LoRa asleep            |    9 mA |
| LoRa receive at 37.5 kbps, BLE asleep |   17 mA |
| BLE receive at 2 Mbps, LoRa asleep    | 11.5 mA |
| Both radios asleep                    |    2 µA |

The official Core table has an ambiguous typographic entry for +20 dBm TX (rendered as 12 5 mA). It is not a verified 12.5 mA measurement and must not be used for power-supply sizing. Obtain the corrected value from RAK or measure peak current on your own board. The [RAK4630 datasheet](https://docs.rakwireless.com/product-categories/wisduo/rak4630-module/datasheet/) reports separate whole-module measurements under different firmware/test conditions; they are not interchangeable. Size the supply for TX peaks, peripheral load and regulator margin instead of sleep current.

| Domain                        | Recommended minimum | Nominal | Maximum recommended | Absolute min/max |
| ----------------------------- | ------------------: | ------: | ------------------: | ---------------- |
| VBAT\_SX                      |               2.0 V |   3.3 V |               3.7 V | −0.5 / 3.9 V     |
| VBAT\_SX\_IO                  |               2.0 V |   3.3 V |               3.7 V | −0.5 / 3.9 V     |
| VDD\_NRF                      |               2.0 V |   3.3 V |               3.6 V | −0.3 / 3.9 V     |
| VBUS                          |              4.35 V |   5.0 V |               5.5 V | −0.3 / 5.8 V     |
| VBAT\_NRF high-voltage domain |               2.5 V |       — |               5.5 V | −0.3 / 5.8 V     |

Absolute maximum ratings are survival limits, not normal operating values. USB VBUS is not a GPIO voltage. Never wire a 5 V signal directly to a 3.3 V interface without checking its limits.

### Hardware assembly: base board, sensors, antennas and power

#### Select compatible components

* A WisBlock Base such as RAK19007, RAK19003, RAK19001 or RAK5005-O (check the different slot and power arrangements).
* A USB data cable appropriate to the base board.
* The region-matched LoRa antenna and BLE antenna, plus any necessary pigtails.
* Optional RAK1901 temperature/humidity, RAK1902 pressure or RAK1903 light sensors; verify slot compatibility and use their own example libraries.
* Optional single-cell rechargeable Li-ion/LiPo battery and a compatible 5 V solar panel. Kits such as WisBlock Starter Kit and Connected Box contain different accessories—check actual bundle contents.

![Mounting RAK4631 Core on WisBlock Base](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/wisblock-core-wisblock-base-connection.png?fm=webp)

_Source: RAKwireless, installation guide._

![WisBlock Base exposed GPIO header](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/io-pins.png?fm=webp)

_Source: RAKwireless, installation guide._

![WisBlock Core base and modular expansion slots](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/connection.png?fm=webp)

_Source: RAKwireless, installation guide._

#### Install and remove modules safely

Disconnect USB, battery and solar input first; observe ESD precautions. Orient the board by its keyed connector and screw hole. Align and press evenly over the connector rather than flexing an edge. Secure the module with the applicable M1.2 × 3 mm screws. Do not force a module whose hole or connector does not align; confirm slot type first.

![WisBlock Core mounting and screw alignment](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/datasheet/mounting-sketch.png?fm=webp)

_Source: RAKwireless, installation guide._

To remove a module, remove its screws, locate the marked removal area, then lift carefully and evenly around the connector. Pulling a corner can damage the miniature connector.

![Remove WisBlock module screws](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak1910/quickstart/16.removing-screws.png?fm=webp)

_Source: RAKwireless, installation guide._

![Locate the detachment marking](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak1910/quickstart/17.detaching-silkscreen.png?fm=webp)

_Source: RAKwireless, installation guide._

![Apply even force at the connector](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak1910/quickstart/18.detaching-module.png?fm=webp)

_Source: RAKwireless, installation guide._

#### Battery and solar connection

Use the base's approved single-cell rechargeable 3.7 V battery (up to 4.2 V charged). The typical battery cable is JST PHR-2, 2.0 mm pitch; solar cable JST ZHR-2, 1.5 mm pitch. Always verify polarity against the exact base datasheet, as identical connector shapes do not guarantee identical wiring. Do not use a 12 V solar panel or charge a non-rechargeable cell. Remove non-rechargeable batteries before USB connection; use a compatible protected rechargeable battery for the recommended setup.

![WisBlock Base battery connection](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/battery-connect.png?fm=webp)

_Source: RAKwireless, installation guide._

![Check battery plug polarity](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/quickstart/battery-connection.gif)

_Source: RAKwireless, installation guide._

![WisBlock Base 5 V solar connector](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/solar-connect.png?fm=webp)

_Source: RAKwireless, installation guide._

#### RF antenna ports

Connect the correct antennas before powering or transmitting. Inspect the sticker for LoRa and BLE labels. Align miniature connectors vertically and snap gently; do not lever the cable. Keep antennas separated from metal enclosures, batteries and noisy supply cables. Never transmit with an open RF port.

![LoRa PCB antenna](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/lora-antenna.png?fm=webp)

_Source: RAKwireless, installation guide._

![BLE antenna](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/ble-antenna.png?fm=webp)

_Source: RAKwireless, installation guide._

![RAK4631 BLE and LoRa antenna labels](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/rak4631-antenna-label.png?fm=webp)

_Source: RAKwireless, installation guide._

Source: [official installation guide](https://docs.rakwireless.com/product-categories/wisblock/rak4631/installation-guide/). See base-specific docs before connecting batteries or external I/O.

### Hardware interfaces and complete pinout

#### Base-board GPIO and buses in Arduino

| Signal / macro         | Use                                                                                                       |
| ---------------------- | --------------------------------------------------------------------------------------------------------- |
| WB\_IO1                | Exposed digital I/O 1                                                                                     |
| WB\_IO2                | I/O 2; can switch 3.3 V supply of selected WisBlock modules; avoid generic toggling with sensors attached |
| WB\_A0                 | Exposed analog input                                                                                      |
| LED\_GREEN / LED\_BLUE | Base-board status LEDs                                                                                    |
| Serial                 | Native USB CDC, programming and logs                                                                      |
| Serial1                | UART1; Slot A, IO slot and exposed header on supported base                                               |
| Serial2                | UART2; IO slot                                                                                            |
| Wire / I2C\_1          | Shared by header and compatible Slots A–D                                                                 |
| I2C\_2                 | IO slot; use board BSP definitions                                                                        |

The 40-contact WisConnector pin numbers below are NOT the same as the 44-pad RAK4630 module pin numbers.

#### WisConnector complete signal map

| Pin | Signal     | Pin | Signal     |
| --: | ---------- | --: | ---------- |
|   1 | VBAT       |   2 | VBAT       |
|   3 | GND        |   4 | GND        |
|   5 | 3V3        |   6 | 3V3        |
|   7 | USB+       |   8 | USB−       |
|   9 | VBUS       |  10 | SW1        |
|  11 | UART1\_TX  |  12 | UART1\_RX  |
|  13 | RST        |  14 | LED1       |
|  15 | LED2       |  16 | QSPI\_DIO3 |
|  17 | 3V3        |  18 | 3V3        |
|  19 | I2C1\_SDA  |  20 | I2C1\_SCL  |
|  21 | AIN0       |  22 | AIN1       |
|  23 | BOOT0      |  24 | QSPI\_DIO2 |
|  25 | QSPI\_CE   |  26 | SCLK       |
|  27 | QSPI\_DIO1 |  28 | QSPI\_DIO0 |
|  29 | IO1        |  30 | IO2        |
|  31 | IO3        |  32 | IO4        |
|  33 | UART2\_TX  |  34 | UART2\_RX  |
|  35 | I2C2\_SDA  |  36 | I2C2\_SCL  |
|  37 | IO5\_NFC1  |  38 | IO6\_NFC2  |
|  39 | GND        |  40 | GND        |
|  F1 | GND        |  F2 | GND        |
|  F3 | GND        |  F4 | GND        |

#### RAK4630 stamp-module pad map (for custom carrier PCB)

| Pad | Signal              | Pad | Signal              |
| --: | ------------------- | --: | ------------------- |
|   1 | VBUS                |   2 | USB−                |
|   3 | USB+                |   4 | P0.13 / I2C\_SDA    |
|   5 | P0.14 / I2C\_SCL    |   6 | P0.15 / UART2\_RX   |
|   7 | P0.16 / UART2\_TX   |   8 | P0.17 / UART2\_DE   |
|   9 | P0.19 / UART1\_RX   |  10 | P0.20 / UART1\_TX   |
|  11 | P0.21 / UART1\_DE   |  12 | P0.10 / NFC2        |
|  13 | P0.09 / NFC1        |  14 | GND                 |
|  15 | RF\_BT              |  16 | GND                 |
|  17 | NRF\_RESET          |  18 | SWDCLK              |
|  19 | SWDIO               |  20 | VBAT\_SX            |
|  21 | VBAT\_IO\_SX        |  22 | GND                 |
|  23 | P0.24 / I2C\_SDA\_2 |  24 | P0.25 / I2C\_SCL\_2 |
|  25 | P1.01 / SW1         |  26 | P1.02 / SW2         |
|  27 | P1.03 / LED1        |  28 | P1.04 / LED2        |
|  29 | P0.03 / QSPI\_CLK   |  30 | P0.02 / QSPI\_DIO3  |
|  31 | P0.28 / QSPI\_DIO2  |  32 | P0.29 / QSPI\_DIO1  |
|  33 | P0.30 / QSPI\_DIO0  |  34 | P0.26 / QSPI\_CS    |
|  35 | GND                 |  36 | GND                 |
|  37 | RF\_LoRa            |  38 | GND                 |
|  39 | P0.31 / AIN7        |  40 | P0.05 / AIN3        |
|  41 | P0.04 / AIN2        |  42 | GND                 |
|  43 | VDD\_NRF            |  44 | VBAT\_NRF           |

#### SX1262 internal radio bus

| SX1262 line    | nRF52840 |
| -------------- | -------- |
| NSS            | P1.10    |
| SCK            | P1.11    |
| MOSI           | P1.12    |
| MISO           | P1.13    |
| NRESET         | P1.06    |
| ANT\_SW supply | P1.05    |
| DIO1 interrupt | P1.15    |
| BUSY           | P1.14    |

For custom drivers, enable DIO2 antenna switching, DIO3 TCXO supply and the radio DC-DC regulator. The schematic's P1.07 antenna-switch line should not be initialized as the radio switch; DIO2 handles it. Prefer the maintained board library over reimplementing low-level startup.

#### Dimensions, connector footprint and schematic

![RAK4631 mechanical dimensions](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/datasheet/board-dimensions.jpg?fm=webp)

_Source: RAKwireless, datasheet._

![WisConnector recommended PCB footprint](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/datasheet/fxxs1003k6m.png?fm=webp)

_Source: RAKwireless, datasheet._

![RAK4631 complete circuit schematic](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/datasheet/schematic.png?fm=webp)

_Source: RAKwireless, datasheet._

Reference: [electrical and mechanical datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak4631/datasheet/).

### Arduino IDE development: from empty workspace to first result

#### Install the board package

1. Install [Arduino IDE](https://www.arduino.cc/en/software) directly from Arduino (the RAK instructions caution against the Windows 10 Microsoft Store version).
2. In Preferences > Additional Boards Manager URLs, paste the official package URL: `https://raw.githubusercontent.com/RAKwireless/RAKwireless-Arduino-BSP-Index/main/package_rakwireless_index.json`. See the [official step-by-step Arduino BSP instructions](https://learn.rakwireless.com/hc/en-us/articles/26687371039383-how-to-perform-installation-of-board-support-package-in-arduino-ide). If you already have other board URLs, retain them.
3. Open Boards Manager, install the RAKwireless nRF52 Boards package, select WisBlock Core RAK4631 and the port created by the USB connection.
4. Search Library Manager for SX126x-Arduino and install the version appropriate to the example/BSP. Install dependencies for sensor examples from their individual guides.
5. Open File > Examples and choose a WisBlock example or clone [WisBlock examples](https://github.com/RAKWireless/WisBlock/tree/master/examples). Record BSP and library versions in your project.

![Arduino Boards Manager RAK4631 BSP](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/bsp-version.svg)

_Source: RAKwireless, quick start guide._

![SX126x-Arduino library selection](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/sx126x-lib.svg)

_Source: RAKwireless, quick start guide._

#### First test: serial output and base LED

Open a new sketch and upload this simple test before working on the radio. It does not require server credentials. It assumes a base with LED\_GREEN.

```cpp
void setup() {
  pinMode(LED_GREEN, OUTPUT);
  Serial.begin(115200);
}
void loop() {
  digitalWrite(LED_GREEN, HIGH);
  Serial.println("RAK4631 alive");
  delay(500);
  digitalWrite(LED_GREEN, LOW);
  delay(500);
}
```

Use Serial Monitor at 115200. Expected result: repeating text and blinking LED. If USB disappears, close the monitor and double-tap the base reset button, then select the detected port and upload again.

#### PlatformIO alternative

Install VS Code and the PlatformIO extension. Follow the [RAK PlatformIO BSP installation procedure](https://learn.rakwireless.com/hc/en-us/articles/26687276346775-How-To-Perform-Installation-of-Board-Support-Package-in-PlatformIO). Import the official RAK4631-specific project or create one with the installed RAK4631 board definition and Arduino framework. Preserve the repository's platformio.ini and required library versions; do not substitute an ESP32 or generic nRF52 board definition.

```bash
# Run in the example project directory after BSP setup
pio run
pio run -t upload
pio device monitor -b 115200
```

The first command should compile; the second must upload to the correct board; serial monitor should show firmware output. When port names change in bootloader mode, inspect the host's device list instead of hardcoding a port.

### Connect to LoRaWAN: OTAA, ABP and decoded telemetry

#### Prepare the network server

Choose a compatible gateway with a working backhaul, e.g. [RAK7289V2](rak-rak7289v2-wisgate-edge-pro-outdoor-lorawan-gateway.md), and configure its regional plan in the target network server (The Things Stack, ChirpStack or local WisGate built-in server). Create an application and end device. For OTAA, get unique DevEUI, JoinEUI/AppEUI and AppKey from the device registration. Use your own unique keys, not examples on the Internet. A LoRaWAN 1.0.x example uses an AppKey; newer 1.1 profiles have additional keys.

Open the [manufacturer LoRaWAN\_OTAA\_ABP sketch](https://github.com/RAKWireless/WisBlock/blob/master/examples/RAK4630/communications/LoRa/LoRaWAN/LoRaWAN_OTAA_ABP/LoRaWAN_OTAA_ABP.ino). The official example coordinates transmit, join, and RX callbacks; change its configuration rather than creating a sketch with incompatible APIs.

![Opening the RAK4631 LoRaWAN example](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/rak4631-lorawan-example.svg)

_Source: RAKwireless, quick start guide._

#### Configure the existing sketch

```cpp
// Edit declarations in the manufacturer example; do not duplicate them.
LoRaMacRegion_t g_CurrentRegion = LORAMAC_REGION_EU868; // example region
bool doOTAA = true;
lmh_confirm g_CurrentConfirm = LMH_UNCONFIRMED_MSG;
DeviceClass_t g_CurrentClass = CLASS_A;
#define LORAWAN_APP_INTERVAL 120000 // ms; choose a compliant interval
```

The original example defaults to EU868, OTAA, confirmed messages, Class A and 20,000 ms. For production unconfirmed messages often reduce airtime; measure delivery requirements and follow duty-cycle limits. For US915/AU915 verify the network's channel mask. Class C uses more energy by listening almost continuously; the manufacturer describes Class B as still under development in this example. Replace nodeDeviceEUI (8 bytes), nodeAppEUI (8 bytes) and nodeAppKey (16 bytes) for OTAA using the exact server byte-order requirements. For ABP set doOTAA false and enter nodeDevAddr, nodeNwsKey and nodeAppsKey; preserve frame counters and understand the security implications. OTAA normally supports safer session renewal.

#### Upload and confirm the first uplink

Compile and upload the sketch with antennas attached. Open Serial Monitor. Confirm successful join on device and server; then check gateway EUI, RSSI, SNR, frame counter, FPort and raw bytes. The unmodified example's payload is ASCII Hello! (hex 48 65 6C 6C 6F 21). The network server may display Base64 rather than hex.

A simple The Things Stack JavaScript uplink formatter for that six-byte message:

```javascript
function decodeUplink(input) {
  return { data: { text: input.bytes.map(b => String.fromCharCode(b)).join("") } };
}
```

Expected decoded text: Hello!. ChirpStack's codec interface varies by version; use the corresponding decoder entry point. Do not infer success from a serial "sent" line alone; require an actual server event.

#### Engineer a compact signed sensor payload

For a GPS example, encode latitude in degrees as a signed 32-bit integer multiplied by 100000, with an application type byte (e.g. 0x09). In your existing send\_lora\_frame, after confirming a valid fix, use a big-endian representation instead of transferring an entire text sentence. The original RAK GPS example illustrates this format; the following shows an independent, explicit signed encoding and matching decoder.

```cpp
// Example: valid latitude is supplied by your sensor driver.
int32_t scaled = (int32_t)round(latitude_deg * 100000.0);
uint32_t u = (uint32_t)scaled;
m_lora_app_data.port = gAppPort;
m_lora_app_data.buffer[0] = 0x09;
for (int n = 0; n < 4; n++) {
  m_lora_app_data.buffer[1+n] = (u >> (24-8*n)) & 0xFF;
}
m_lora_app_data.buffsize = 5;
```

```javascript
function decodeUplink(input) {
  const b = input.bytes;
  if (b.length !== 5 || b[0] !== 0x09) return { errors: ["unexpected payload"] };
  const signed = (b[1]<<24) | (b[2]<<16) | (b[3]<<8) | b[4];
  return {data: {latitude_deg: signed / 100000}};
}
```

Do not use this payload for longitude or other sensor fields without a schema. Validate fix validity, units, signed values and payload version. In the vendor example, keep tx\_lora\_periodic\_handler and lorawan\_rx\_handler short; implement lengthy I/O and processing in the main loop. For Class A downlink, expect receive windows after an uplink rather than immediate delivery at arbitrary times.

#### Point-to-point LoRa

Use a matching pair of RAK4631 boards with the [RAK WisBlock communications examples](https://github.com/RAKWireless/WisBlock/tree/master/examples). Set both endpoints to the same permitted frequency, bandwidth, spreading factor, coding rate, preamble, sync word and packet format. Start the receiver before sending and record RSSI/SNR and received bytes. P2P is not LoRaWAN: no gateway provisioning, OTAA or LoRaWAN encryption is supplied automatically.

### Meshtastic on RAK4631

The Arduino UF2 bootloader accepts Meshtastic application firmware; the RUI3 bootloader cannot accept it directly. Before switching, save your firmware and configuration. On the Arduino board:

1. Download [Meshtastic firmware](https://meshtastic.org/downloads/) for RAK4631. For current firmware use the standard RAK4631 target; the RAK14000 E-Ink display uses its special target. Legacy 1.2 firmware had board-specific builds (e.g. RAK19003) and is end-of-life.
2. Attach antennas, connect USB data cable, double-press reset. A RAK4631 drive appears.
3. Copy the matching .uf2 file onto the drive and let it reboot. The bootloader stays intact; Arduino upload can replace the application later.
4. Install the Meshtastic phone app or connect with the Web Client/CLI. Pair BLE, set the correct region (initially UNSET), modem preset and channel, then exchange messages with another matching node.

For full setup, accessories, channel security, GPS/display, troubleshooting and field tests, see [OpenELAB RAK4631 WisMesh Starter Kit](rak-rak4631-wisblock-meshtastic-starter-kit-for-lora.md). For RAK4631-R, first follow RAK's linked conversion procedure in the [official Meshtastic setup](https://docs.rakwireless.com/product-categories/wisblock/rak4631/meshtastic-setup/); do not flash an incompatible UF2.

### Bootloader check, update and recovery

A normal application upload is not the same as a bootloader update. Preserve project files and configuration first. Connect a verified USB data cable, double-tap reset, open the RAK4631 drive and inspect INFO\_UF2.TXT. The manufacturer guide uses Dec 1 2021 as its then-current baseline, not a claim that no newer release exists. Check the official [release repository](https://github.com/RAKWireless/WisBlock/releases) and board-specific instructions before flashing.

![RAK4631 UF2 boot drive](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/new-drive.png?fm=webp)

_Source: RAKwireless, bootloader update guide._

![INFO\_UF2.TXT bootloader information](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/quickstart/info-uf2txt.png?fm=webp)

_Source: RAKwireless, bootloader update guide._

#### USB serial DFU

Download the matching WisCore\_RAK4631\_Board\_Bootloader.zip and Adafruit-nrfutil from the [official bootloader repository](https://github.com/RAKWireless/WisBlock/tree/master/bootloader/RAK4630) and [update guide](https://docs.rakwireless.com/product-categories/wisblock/rak4631/bootloader-update/). Keep ZIP intact; use the serial DFU utility, not a random application UF2. Example Windows commands (substitute the actual COM port):

```bat
cd C:\
adafruit-nrfutil.exe --verbose dfu serial --package WisCore_RAK4631_Board_Bootloader.zip --port COM19 -b 115200 --singlebank --touch 1200
```

Linux (use a supported Python environment and install adafruit-nrfutil there; ensure serial access):

```bash
python3 -m pip install adafruit-nrfutil
dmesg | tail -n 30
adafruit-nrfutil --verbose dfu serial --package WisCore_RAK4631_Board_Bootloader.zip -p /dev/ttyACM0 -b 115200 --singlebank --touch 1200
```

macOS (if using vendor macOS executable):

```bash
chmod +x adafruit-nrfutil-macos
ls /dev/cu.*
./adafruit-nrfutil-macos --verbose dfu serial --package WisCore_RAK4631_Board_Bootloader.zip -p /dev/cu.usbmodem411 -b 115200 --singlebank --touch 1200
```

On completion, re-enter UF2 mode and check INFO\_UF2.TXT; upload the intended application again if needed. If DFU cannot connect, close any serial tool, check port, double-tap reset, retry with a known-good USB cable. Do not interrupt flashing.

#### BLE DFU and J-Link/SWD fallback

Use the [RAK4631 bootloader repository](https://github.com/RAKWireless/WisBlock/tree/master/bootloader/RAK4630) for the BLE and J-Link procedures including the applicable image and target. BLE DFU requires the correct existing bootloader and update package. SWD requires the correct target voltage reference, ground, SWDIO and SWDCLK and may erase firmware/credentials; follow the manufacturer connection and programming procedure. Do not use a different nRF52840 board's bootloader.

### Amazon Sidewalk Starter Kit (optional, distinct application)

The [RAK Amazon Sidewalk tutorial](https://docs.rakwireless.com/product-categories/wisblock/rak4631/sidewalk/) describes a separate US-coverage application with RAK19007, RAK4631, RAK1901 temperature/humidity sensor, antennas, USB cable and RAKDAP1 debugger. It is not ordinary LoRaWAN or Meshtastic. Requirements include an AWS account, compatible Amazon Sidewalk bridge and supported coverage (check [Sidewalk coverage](https://coverage.sidewalk.amazon/)), appropriate Amazon account and network settings.

#### AWS provisioning and application stack

1. Create or use an AWS account with least-privilege administrative access for initial deployment; enable MFA, avoid root access keys, monitor charges. Select us-east-1.
2. Install AWS CLI v2 from [AWS](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html), current compatible Python and Git. Configure credentials using an authorized AWS profile; avoid putting real credentials into scripts or screenshots.
3. Follow the [AWS sample application](https://github.com/aws-samples/aws-iot-core-for-amazon-sidewalk-sample-app) instructions. The documented RAK workflow uses the following scripts from the project directory (confirm paths with the checked-out release):

```bash
git clone https://github.com/aws-samples/aws-iot-core-for-amazon-sidewalk-sample-app.git
cd aws-iot-core-for-amazon-sidewalk-sample-app
python3 -m venv sample-app-env
source sample-app-env/bin/activate
python -m pip install -U pip
python -m pip install -r requirements.txt
python -m pip install pyjwt -t ./ApplicationServerDeployment/lambda/authLibs
# Configure config.yaml and aws profile before deployment
python env_check.py
python ApplicationServerDeployment/deploy_stack.py
```

On Windows activate sample-app-env\Scripts\activate.bat. Set config.yaml AWS\_PROFILE, DESTINATION\_NAME (example SensorAppDestination), HARDWARE\_PLATFORM NORDIC, unique USERNAME/PASSWORD and INTERACTIVE\_MODE. Verify the environment check, deploy infrastructure, record the Sensor Monitoring URL and confirm stack resources. AWS console labels and scripts may change; use the current official instructions, do not blindly redeploy or duplicate billing resources.

4. In AWS IoT Core > LPWAN devices > Profiles, create a Sidewalk device profile per the manufacturer's steps, then provision the device:

```bash
python EdgeDeviceProvisioning/provision_sidewalk_end_device.py
# For multiple devices only, use --instances with the intended count.
```

Expect a generated Nordic MFG/provisioning HEX and a registered Sidewalk device. Store credentials securely and uniquely. The original AWS sample decoder and RAK firmware differ; update the SidewalkUplinkLambda following RAK's linked example. It decodes the ASCII hex carried within the Base64 payload, removes protocol framing and interprets little-endian float temperature. Retain command handling and error handling from the sample. Do not assume raw LoRaWAN byte format. Deploy Lambda and verify its logs before using the app.

#### Flash the provisioned device using RAKDAP1

Use RAK's illustrated side connector wiring and supply the target via USB or approved battery.

![RAK4631 Sidewalk kit and RAKDAP1 programmer wiring](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/sidewalk/rakdap1.png?fm=webp)

_Source: RAKwireless Amazon Sidewalk Starter Kit guide._ Install pyOCD with a supported Python environment, then fetch nRF52840 pack:

```bash
python -m pip install pyocd
pyocd --version
pyocd pack --i nrf52840
pyocd pack -s
# In directory holding your own provisioning file:
pyocd flash -t nrf52840 YOUR_PROVISIONING_KEY.hex
```

The kit's firmware is preflashed. If installing custom Sidewalk firmware, flash the correct firmware first and then provisioning HEX. The optional chip erase command (pyocd erase -t nrf52840 --chip) destroys application firmware and provisioning; only use it when the official recovery procedure requires it. Disconnect programmer and power before changing wiring. Reconnect USB alone and observe serial logs. 5. Open Sensor Monitoring application with configured login. Check IoT Core > LPWAN devices > Sidewalk list and DynamoDB tables SidewalkDevices and SidewalkMeasurements for registration and telemetry. Verify timestamp, device identity and temperature.

![Sidewalk Sensor Monitoring application](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/sidewalk/applic-1.png?fm=webp)

![DynamoDB SidewalkDevices registration status](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/sidewalk/registration-2.png?fm=webp)

![DynamoDB SidewalkMeasurements upload history](https://res.rakwireless.com/ext/images.docs.rakwireless.com/wisblock/rak4631/sidewalk/registration-3.png?fm=webp)

_Source: RAKwireless Sidewalk Starter Kit guide._ If no uplink, check coverage/bridge, region, credentials, firmware, app/Lambda decode and cloud permissions. Remove unneeded demo resources after testing to avoid recurring charges.

### Power budget and engineering validation

A datasheet sleep value is not system autonomy. Measure the finished node including regulators, sensors, charger, display, LEDs and radio. For an example hypothetical workload, 90 mA for 1 s, 8 mA for 2 s and 0.02 mA for 117 s in a 120 s cycle yields approximately 0.90 mA average, before losses. A nominal 2000 mAh battery divided by this current is a theoretical 2220 h; actual capacity, temperature, regulator efficiency, coverage, retries and reserve materially reduce it. Measure battery terminal current during boot, TX, RX, sensor sampling and sleep. Confirm network configuration and legal airtime before optimizing.

#### Troubleshooting and recovery table

| Symptom                | Diagnose and correct                                                                             | Acceptance check                                    |
| ---------------------- | ------------------------------------------------------------------------------------------------ | --------------------------------------------------- |
| No USB device          | Data cable, base power, board seating, bootloader double reset                                   | Port and/or UF2 drive visible                       |
| Compile errors         | Correct RAK BSP, SX126x library, example dependencies, board target                              | Clean build                                         |
| Upload freezes         | Close serial tools, select new port after reset, check bootloader                                | Sketch restarts and emits serial output             |
| No join accept         | Match region and sub-band, keys and server profile, gateway online, correct byte order           | Server records joined device                        |
| Join OK, no uplink     | Wait interval, verify app/class, FPort, counter, decoder and gateway                             | Raw event appears                                   |
| Weak RF                | Check antenna frequency, seating, orientation, nearby metal, placement                           | Compare RSSI/SNR and packet loss at known distances |
| I²C sensor missing     | Slot, bus number, address and WB\_IO2-controlled power; confirm module example                   | Sensor identity and valid measurement               |
| High standby current   | Disable unnecessary LEDs, BLE scanning, sensors, Class C; inspect base charger                   | Measured sleep current and retry behavior           |
| Meshtastic no peers    | Correct UF2, region, preset, channel, PSK and antenna                                            | Two-node message received                           |
| DFU error              | Correct board bootloader package/port, compatible utility; SWD fallback only with correct wiring | INFO\_UF2.TXT and application launch                |
| Sidewalk no cloud data | Coverage and bridge, provisioned HEX, IAM, Lambda logs/decoder                                   | Device record and measurement verified              |

### Downloads, examples and primary references

| Resource                                                                                                                                                                                                                                                                                                        | Use                                                                      |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| [RAK4631 3D STEP model](https://downloads.rakwireless.com/3D_File/WisBlock/3D_RAK4631.stp)                                                                                                                                                                                                                      | Mechanical design (vendor link; binary not independently retrieved)      |
| [40-pin male WisConnector STEP model](https://downloads.rakwireless.com/3D_File/Accessory/WisConnector/M40S1003K6M.stp)                                                                                                                                                                                         | Connector integration (vendor link; binary not independently retrieved)  |
| [Product overview](https://docs.rakwireless.com/product-categories/wisblock/rak4631/overview/)                                                                                                                                                                                                                  | Product identity and manufacturer reference                              |
| [Hardware installation](https://docs.rakwireless.com/product-categories/wisblock/rak4631/installation-guide/)                                                                                                                                                                                                   | Base, module, antenna and battery handling                               |
| [Quick start](https://docs.rakwireless.com/product-categories/wisblock/rak4631/quickstart/)                                                                                                                                                                                                                     | Arduino, PlatformIO, LoRaWAN examples, keys, payloads                    |
| [Complete datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak4631/datasheet/)                                                                                                                                                                                                               | All electrical, pinout, schematic, mechanical and certification sections |
| [Arduino BSP index](https://github.com/RAKWireless/RAKwireless-Arduino-BSP-Index)                                                                                                                                                                                                                               | Board package and setup                                                  |
| [PlatformIO installation](https://learn.rakwireless.com/hc/en-us/articles/26687276346775-How-To-Perform-Installation-of-Board-Support-Package-in-PlatformIO)                                                                                                                                                    | PlatformIO environment                                                   |
| [WisBlock examples](https://github.com/RAKWireless/WisBlock/tree/master/examples)                                                                                                                                                                                                                               | Sensor, display, P2P and LoRaWAN projects                                |
| [LoRaWAN example](https://github.com/RAKWireless/WisBlock/blob/master/examples/RAK4630/communications/LoRa/LoRaWAN/LoRaWAN_OTAA_ABP/LoRaWAN_OTAA_ABP.ino)                                                                                                                                                       | Complete original sketch                                                 |
| [Bootloader update](https://docs.rakwireless.com/product-categories/wisblock/rak4631/bootloader-update/) and [releases](https://github.com/RAKWireless/WisBlock/releases)                                                                                                                                       | USB/BLE/SWD procedures                                                   |
| [Meshtastic setup](https://docs.rakwireless.com/product-categories/wisblock/rak4631/meshtastic-setup/) and [firmware](https://meshtastic.org/downloads/)                                                                                                                                                        | UF2 and RUI3 conversion link                                             |
| [Sidewalk guide](https://docs.rakwireless.com/product-categories/wisblock/rak4631/sidewalk/)                                                                                                                                                                                                                    | Complete AWS UI screens, provisioning and Lambda example                 |
| [863–870 MHz antenna PDF](https://downloads.rakwireless.com/LoRa/WisBlock/Accessories/RAK_PCB_Antenna_for_LoRa_863-870_MHz_\(RAKARB04\)_Datasheet.pdf) / [902–928 MHz antenna PDF](https://downloads.rakwireless.com/LoRa/WisBlock/Accessories/RAK_PCB_Antenna_for_LoRa_902-928_MHz_\(RAKARB03\)_Datasheet.pdf) | Match RF antenna to hardware                                             |
| [RAK4630 stamp-module datasheet](https://docs.rakwireless.com/product-categories/wisduo/rak4630-module/datasheet/)                                                                                                                                                                                              | Supporting carrier and RF design details                                 |

### Frequently asked engineering questions

**Does the RAK4631 run Arduino directly?** Yes; use the Arduino variant's BSP and UF2 bootloader. RUI3 is a different firmware path.

**Is it a LoRaWAN gateway?** No. It is an end-device Core; a compatible gateway and network server are needed for LoRaWAN.

**Can I attach a 5 V peripheral?** Not directly to an unverified 3.3 V signal. Check the exact base and peripheral levels, current, and level shifting.

**Can I use Meshtastic and LoRaWAN simultaneously?** The documented UF2 or Arduino examples are separate firmware choices; flashing one replaces the application.

**How do I determine wireless range?** Conduct a repeatable field test with legal RF settings, matching antennas, height, obstructions, RSSI/SNR and successful packet records. A single advertised range is not a guarantee.

### Source coverage and validation

Reviewed 23 December 2026 against the seven RAK4631 manufacturer chapters: overview, installation, quick start, Meshtastic, bootloader update, Amazon Sidewalk and datasheet. All seven are linked above; supplemental upstream code and official figures are attributed. The examples and engineering tests are documentation-based, not claimed as hardware-tested by OpenELAB. Firmware releases, network console interfaces, regional approvals and offered variants can change; verify those against the linked official source before deployment. Download binaries and credentials are not mirrored.
