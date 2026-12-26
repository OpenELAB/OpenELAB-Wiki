---
description: >-
  Dragino LSN50v2 guide: outdoor Li-SOCl2 LoRaWAN sensor node, STM32L072 and
  SX1276/SX1278, order codes LSN50v2-XX-YY-ZZ (band, M12/M16/M20 hole, 4000/8500
  mAh battery), hardware versions v1.2 to v2.1,
keywords:
  - Dragino LSN50v2
  - LSN50v2 payload decoder
  - LSN50v2 working modes
  - AT+MOD
  - LSN50v2 pinout
  - Dragino sensor node
  - LSN50v2 AT commands
  - LSN50v2 downlink commands
  - LSN50v2 datasheet
  - LSN50v2 manual
  - LSN50v2 setup guide
  - LSN50v2 troubleshooting
  - LSN50 v2 3DS18B20
  - LSN50v2 ultrasonic distance
  - LoRaWAN sensor node FPort 2
  - LSN50v2 battery life
---

# Dragino LSN50v2 LoRaWAN Sensor Node: Working Modes, FPort 2 Payload Decoding and AT Commands

{% hint style="info" %}
**The Dragino LSN50v2 is a bare outdoor LoRaWAN sensor node: an STM32L072 plus SX1276/SX1278 in an IP66 enclosure, powered by a Li/SOCl₂ battery, with no sensor in the box.** You pick what it measures — up to 3 ADC channels, three DS18B20 probes, an I²C SHT20/SHT31 or BH1750, an ultrasonic or TF-Luna distance sensor, an HX711 load cell, or interrupt counters — with `AT+MOD=1…9`. All modes upload on **FPort 2**; a `26 01` downlink returns band, firmware and TDC on **FPort 5**. **Mode 3+ payloads are 12 bytes or more, which does not fit the 11-byte US915/AU915 DR0 limit — the server then sees a NULL payload.**
{% endhint %}

### What the Dragino LSN50v2 is — and what it is not

The **Dragino LSN50v2** is a "Long Range LoRaWAN Sensor Node … designed for outdoor data logging and powered by Li/SOCl2 battery for long term use and secure data transmission" (§1.1). It is the raw material of a LoRaWAN sensor: a radio, a microcontroller, a battery and a terminal block — **no transducer is included**, and the firmware's nine working modes decide what the node samples and how the payload is laid out.

**The hardware.** An STM32L072 (32 MHz Cortex-M0+) with an SX1276/SX1278 radio, in a wall-mountable plastic enclosure rated **IP66** since hardware v2.0, with an external antenna and a cable gland in one of three sizes (M12, M16 or none). §1.2 lists "SX1276/SX1278", "168 dB maximum link budget", "+20 dBm – 100 mW", "−148 dBm" sensitivity and a "10.3 mA" receive current; §1.3 sells the same board as an **open-source** design "based on the STM32Cube HAL drivers".

**What it does out of the box.** §2.1: "configured as LoRaWAN OTAA Class A mode by default" and "will automatically join the network via OTAA". Default firmware is **v1.8.0** (the §2.1 flow diagram is drawn for it), default working mode is **MOD=1 (IIC)** and "by default, the device will send an uplink message every 5 minutes".

**What it is not.**

* **Not a ready-made sensor.** §9's packing list is "LSN50v2 LoRa Sensor Node x 1 · External antenna x 1 · Spring Antenna (evaluate purpose)". No probe, no cable, no gland nut in the list.
* **Not the LSN50v2-S31B.** §6.8: the two "use the same motherboard" but "use different firmware" — a S31B cannot switch working modes until it is re-flashed with the LSN50v2 image.
* **Not a LoRaWAN 1.0.3-only product.** §1.2 prints "LoRaWAN 1.0.2 Specification" while §1.3 lists "LoRaWAN 1.0.3 Class A, Class C". Flagged in the validation notes.
* **Not a plug-and-play 5 V sensor supply.** The +5 V rail is only alive during sampling (see below); the always-on VDD pin is the battery itself.

### Order codes: band, cable hole and battery option

The part number in §8 is **`LSN50v2-XX-YY-ZZ`** (the v1 format is `LSN50-XX-YY`, without the battery digit). Decode it in this order:

| Field | Values                                                 | Meaning                                                                                                  |
| ----- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| `XX`  | AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470 | Default frequency band, set in firmware                                                                  |
| `YY`  | 12, 16, 20, NH                                         | Waterproof cable hole: M12, M16, M20 — "LSN50 v2 doesn't have this version" for 20 — or **NH** = no hole |
| `ZZ`  | 4, 8                                                   | Battery: 4000 mAh (4) or 8500 mAh (8) — "only valid for v2 model"                                        |

So the retailer SKU **`LSN50-V2-EU868-12-8`** reads as: EU868 band, M12 cable gland, 8500 mAh battery. Each field is a different physical unit — an EU868 node cannot be re-banded in software without a firmware image for the other region (§6.3).

**What ships in the box (§9, v2).**

* LSN50v2 LoRa Sensor Node × 1
* External antenna × 1
* Spring antenna (evaluation only)

**Size and weight.** Device **9.7 × 6.5 × 4.7 cm**, 150 g; package 14.0 × 8 × 5 cm, 225 g. The v1 figures are smaller — 8 × 6.5 × 5 cm, 137 g; package 9 × 7 × 6 cm, 160 g — because v2.0 changed to the "new enclosure" with "external antenna, IP66, ear hook" (§1.6).

**Bands listed twice, differently.** §1.3 names "CN470/EU433/KR920/US915/IN865/EU868/AS923/AU915/MA869" and then adds "Available Band: 433/868/915/920 MHz". MA869 is not in §8's order list; the "433/868/915/920" line is a summary, not a code.

### Official specifications

The table gathers §1.2, §1.3 and §1.5. Where the manual contradicts itself the second value is shown in the note.

| Item           | Specification (as printed)                                                                                  |
| -------------- | ----------------------------------------------------------------------------------------------------------- |
| MCU            | STM32L072xxxx, 32 MHz ARM Cortex-M0+                                                                        |
| Memory         | Flash "128KB" (§1.2) — §1.1 says "192 Kbytes of Flash program memory", 20 KB RAM, 6 KB EEPROM               |
| Radio          | SX1276 / SX1278; HF 862–1020 MHz or LF 410–528 MHz                                                          |
| LoRa           | 168 dB link budget; +20 dBm (100 mW) or +14 dBm PA; up to 300 kbps; −148 dBm sensitivity; 127 dB RSSI range |
| LoRaWAN        | "1.0.2 Specification" (§1.2) vs "1.0.3 Class A, Class C" (§1.3)                                             |
| Supply         | 2.1–3.6 V DC; −40…85 °C                                                                                     |
| Current        | STOP 2.7 µA @ 3.3 V; TX 125 mA @ 20 dBm; TX 44 mA @ 14 dBm; RX 10.3 mA                                      |
| Battery        | Li/SOCl₂, non-rechargeable: "4000 mAh" (§1.2) — §1.3 says "8500 mAh" (the `ZZ` option)                      |
| Battery limits | Self-discharge <1 %/year @ 25 °C; max continuous 130 mA; max boost 2 A for 1 s                              |
| I/O            | 3 × 12-bit ADC, 1 × 12-bit DAC, 20 digital I/O, I²C, LPUART1, USB, SPI2                                     |
| Interfaces     | PA0–PA4, PA8–PA14, PB3/4/6/7/12/13/14/15, NRST, SWD pins (see pin table)                                    |
| +5 V output    | Max 600 mA continuous, 1 A pulse; controlled by PB5 (low = enable)                                          |
| Enclosure      | IP66 (v2.0+); external antenna; M12/M16 gland or NH                                                         |
| Firmware       | AT command set, pre-loaded bootloader on USART1/USART2; MDK-ARM 5.24a IDE                                   |

**Two numbers to keep straight.** The **minimum VBat for an uplink** is "2.5v" (§2.4.4), above the 2.1 V the supply line allows — a node at 2.2 V may boot but not transmit. And the **STOP current 2.7 µA** is the MCU figure only; §2.9 gives no whole-node sleep current, which is why §2.8 tells you to "always test the actually current pass by the JP2 jumper".

### Retailer listings versus the official documentation

The 18 December 2026 retailer comparison workbook has **one** row for this family (row 289), and it is a single listing flagged "Single listing / match not confirmed".

| Retailer | SKU                   | Price (18 Dec 2026)                     | Note                                             |
| -------- | --------------------- | --------------------------------------- | ------------------------------------------------ |
| Antratek | `LSN50-V2-EU868-12-8` | **€53.49 incl. VAT** / €44.95 excl. VAT | EU868, M12 gland, 8500 mAh per the §8 order code |
| IoT-Shop | —                     | no row                                  | —                                                |
| EXP-Tech | —                     | no row                                  | —                                                |

**What the row buys you.** `LSN50-V2-EU868-12-8` is the **long-life variant**: the `8` suffix is the 8500 mAh battery of §1.3, not the 4000 mAh of §1.2 — worth checking in writing, because both capacities exist and the price list does not say which one a bare "LSN50v2" listing ships with. The `12` is the M12 cable gland; an **NH** (no hole) unit is cheaper to seal but leaves no cable entry at all, and M20 is not offered on v2.

**What the row does not buy you.** No sensor. A working measurement chain for a DS18B20 needs the probe, a cable that fits the gland, and a first configuration (`AT+MOD=4`, `AT+INTMOD`, etc.). For a 12 mm probe the gland seals around a 3–6.5 mm cable; a bare sensor with no cable will not seal.

**No figure for the sensor.** The workbook has no row for the DS18B20, SHT31, BH1750, SEN0208 or HX711 that the manual's modes expect — order those separately. The official product page is `dragino.com/products/generic-end-node/item/155-lsn50-v2.html` and the manual is the Dragino Documentation Center page quoted throughout.

### Hardware versions, jumpers and the pin header

§1.6 gives a change log; "hardware version is marked in the PCB". Five builds are named:

* **v1.2** — "Add LED. Turn on for every LoRa transmit"; adds pin PA4, PB13, NRST; adds the 5 V output "on/off control by PB5 (Low to Enable, High to Disable)".
* **v1.3** — "Add P-MOS to control 5V output".
* **v2.0** — "Change to a new enclosure. Improve with external antenna, IP66, ear hook".
* **v2.1** — "Change R14 to 1M ohm", "Change R3, R4 to 4.7Kohm. So no need to modify them for 3 DS18B20 connection", "Add ESD to each I/O".

**What that means in practice.** On **v1.x and v2.0** the three-DS18B20 mode (MOD=4) needs R3 and R4 changed "from 10k to 4.7k ohm" (§2.3.4). On **v2.1** they are already 4.7 kΩ. And the interrupt input on **v1 earlier than v1.3** ("produced before 2018-Nov") has **no R14 fitted**: set `AT+INTMOD=0`, or "solder R14 with 10M resistor and C1 (0.1uF)" (§2.4.5).

**Controls on the board (§1.5).** `JP2` — "Power on Device when put this jumper". `SW1` BOOT MODE — **ISP** for firmware upgrade ("device won't have any signal in this mode") or **Flash** for normal working and console output. A **RESET** button reboots. `LED1` (PA8) blinks "when boot the device in flash mode" and "send an uplink packet".

**Pin numbers (§1.5, 30-row table).** The signals this guide uses: **PA0/PA1/PA4** ADC inputs, **PA2/PA3** UART TXD/RXD, **PB6/PB7** I²C SCL/SDA, **PB3 / PA9 / PA10** DS18B20 one-wire, **PA12** digital input, **PB14/PB15** interrupt inputs, **PA13/PA14** SWDIO/SWCLK, **NRST**, **+5V** and two **VCC (2.9 V)** pins. Reproduce the layout from the official pin drawing rather than a number list — the header runs 1–15 down one side and 16–30 up the other.

![LSN50 v2 pin definition, header 1-15 and 16-30](https://wiki.dragino.com/assets/images/1656295532863-613-f52ff07e0f34fe31d74f893e3ade7e31.png)

_LSN50 v2 pin definition: header 1–15 and 16–30 with the PA, PB, NRST, +5 V and VCC(2.9 V) signals used by the working modes._

![LSN50 v1.2 board layout with BOOT MODE switch, RESET button and LED](https://wiki.dragino.com/assets/images/1656295519542-152-63b653a8da78c7f0d55588729eafae32.png)

_LSN50 v1.2 board: BOOT MODE (SW1), RESET and the LED added in that hardware revision._

### Power on, LED diagnostics and the first OTAA join

**Step 1 — put the jumper on JP2.** §2.2 step 3: "Put a Jumper on JP2 to power on the device". The v1 board has a 2-pin JP2 near the header; the v2 board's jumper sits in a marked yellow box on the board edge, labelled in the official photo "Put the Jumper to power on device".

![LSN50v2 powered by the JP2 jumper, external antenna fitted](https://wiki.dragino.com/assets/images/1656313034748-905-365e80d1bbfc974af9f30dcdb5df88e3.png)

_LSN50v2 enclosure opened: the JP2 jumper (highlighted) powers the board; the antenna and M12 gland are fitted._

**Step 2 — record the sticker.** Each unit ships with "a sticker with the default device EUI": **DEV EUI, APP EUI, APP KEY and SN**, plus a QR code. §2.2 uses them directly: "Add DevEUI and AppKey", "Customize a platform ID for the device".

![LSN50v2 sticker with DevEUI, AppEUI, AppKey and serial number](https://wiki.dragino.com/assets/images/image-20230425173445-3-a7167a7660b8b23d29d4496f81bbf100.png)

_The registration sticker inside the enclosure: DevEUI, AppEUI (JoinEUI), AppKey and SN — §2.2 step 1._

**Step 3 — watch the LED.** After the jumper goes on, the node is in "LoRaWAN OTAA Class A mode by default"; the §2.1 flow chart starts at "Power on → OTAA → join request". A successful join is followed by data acquisition, a 5 V sensor pulse, an uplink and a sleep interval (TDC). The LED blinks on every transmit (§1.5.4).

**Step 4 — the first uplink arrives within the TDC.** Default TDC is 5 minutes, so the first frame after joining may take that long unless you shorten it (the TDC downlink is `01 00 00 3C` in the shared AT command set referenced by §2.5.1) or trigger a manual uplink over the serial console.

**Step 5 — what the first payload means.** With no sensor attached and MOD=1 the frame is still valid: battery, a NULL or open DS18B20 temperature, the ADC reading on PA0, the digital-input byte (with the working-mode bits) and two NULL I²C fields. Seeing a payload with `7F FF` in the temperature slot is normal for an unconnected probe.

![Default firmware v1.8.0 working flow diagram](https://wiki.dragino.com/assets/images/image-20220823174408-9-172eb99e11ccd8856ff2e73bda0e28df.png)

_§2.1 working flow of the default firmware (v1.8.0): OTAA join, 5 V enable, data acquisition, uplink, TDC sleep and interrupt handling._

### Registering the LSN50v2 in The Things Stack (v3)

§2.2 is a TTN v3 walk-through with a Dragino LG308 gateway. The gateway side is not covered here — what matters is the device side:

1. **Create the application** (§2.2 step 1, screenshots IMG10–IMG11 show "Create an application").
2. **Add the device**: "Add devices to the created Application" and choose "Enter end device specifics manually" rather than a device repository entry.
3. **Enter the keys** from the sticker: DevEUI, AppEUI (JoinEUI), AppKey. The manual calls this "Customize a platform ID for the device".
4. **Set the frequency plan** to match the `XX` band of the order code — EU868 for the `LSN50-V2-EU868-12-8` SKU.
5. **Add the payload decoder** (§2.2 step 2): "In TTN, user can add a custom payload so it shows friendly reading … https://github.com/dragino/dragino-end-node-decoder/tree/main/". In the TTN console that is _Payload formatters → Uplink → Custom JavaScript formatter_.
6. **Power on** with the JP2 jumper and wait for the join.

**Which decoder file.** The repository holds several generations. The v1.8.0 file is `LSN50V2_TTN_v1.8.0.txt`; earlier published ones are `LSN50V2_TTN_v1.7.0.txt`, `LSN50V2_v1.6.5_Decoder.txt`, `LSN50V2_v1.6.3_Decoder.txt` and `LSN50V2_v1.5.1_Decoder_TTN.txt`, plus ChirpStack ports (`LSN50V2_v1.6.5_Decoder_chirpstack.txt`, `LSN50V2_v1.8.0_Decoder_ChirpstackV4.txt`). Match the file to the installed firmware — the MOD=5 weight field changed width in v1.8.0.

**Old firmware has no keys (§6.7).** "The early version of LSN50v2 firmware doesn't have pre-configured keys" — update the image first, then set the EUIs with the AT commands of the AT Command Manual.

**If a join never arrives on US915/AU915**, it is almost always the channel map: §7.2 says so and §6.5 fixes it with `AT+CHE=2` (next sections).

![TTN v3 device page after a successful join, MOD=1 payload decoded](https://wiki.dragino.com/assets/images/image-20220627150949-6-243638cc8103e510329d8aa80eb32966.png)

_§2.3.1 TTN v3 decode of the MOD=1 (IIC) uplink: battery, DS18B20 temperature, ADC, digital input and interrupt, SHT20/SHT31 temperature and humidity._

### Working modes at a glance: AT+MOD and the 11-byte DR0 limit

"LSN50 has different working mode for the connections of different type of sensors" — switch with **`AT+MOD=n`** (or downlink `0A aa`). §2.3 lists nine.

| MOD | Name                     | Payload (FPort 2)                                                                              | Bytes | Since                                     |
| --- | ------------------------ | ---------------------------------------------------------------------------------------------- | ----- | ----------------------------------------- |
| 1   | IIC (default)            | Bat · DS18B20 · ADC · digital in & INT · SHT20/SHT31 or BH1750 · humidity                      | 11    | stock firmware, v1.5+ for the SHT         |
| 2   | Distance                 | Bat · DS18B20 · ADC · digital in & INT · distance · reserved                                   | 11    | "use firmware > 1.6.5"                    |
| 3   | 3 ADC + I²C              | ADC PA0 · ADC PA1 · ADC PA4 · digital in & INT · SHT/BH1750 · humidity · bat                   | 12    | stock                                     |
| 4   | 3 × DS18B20              | Bat · T1 (PB3) · ADC · digital in & INT · T2 (PA9) · T3 (PA10)                                 | 11    | v1.6.1                                    |
| 5   | Weight (HX711)           | Bat · DS18B20 · ADC · digital in & INT · weight (4 B) · reserved                               | 11    | v1.6.2 (use v1.6.5; 4-byte weight v1.8.0) |
| 6   | Counting                 | Bat · DS18B20 · ADC · digital in · count (PB14, 4 B)                                           | 11    | v1.6.5                                    |
| 7   | Three interrupt contacts | Bat · DS18B20 · ADC · digital in (PA12) & INT1 (PB14) · INT2 (PB15) · INT3 (PA4) · reserved    | 11    | v1.8.0, needs 3-interrupt hardware        |
| 8   | 3 ADC + 1 DS18B20        | Bat · DS18B20 · ADC1 (PA0) · digital in & INT (PB14) · ADC2 (PA1) · ADC3 (PA4)                 | 11    | v1.8.0                                    |
| 9   | 3 DS18B20 + 2 counts     | Bat · T1 (PB3) · T2 (PA9) · digital in & INT (PA4) · T3 (PA10) · count1 (PB14) · count2 (PB15) | 17    | v1.8.0, needs 3-interrupt hardware        |

**The rule that bites.** §2.3 note: "Some working modes has payload more than 12 bytes. The US915/AU915/AS923 frequency bands' definition has maximum 11 bytes in DR0. Server sides will see NULL payload while LSN50 transmit in DR0 with 12 bytes payload." So **MOD=3 (12 bytes) and MOD=9 (17 bytes) cannot be used at DR0** on those bands — the node must be at DR1 or better, or ADR must push it up.

**Reading the mode back.** The active mode is encoded in the digital-input byte — `byte6 >> 2 & 0x1f` gives 0 for MOD1 … 5 for MOD6 (§2.4.13). There is no mode field for MOD7–9 in that table; the decoder names the mode from the same nibble.

![TTN v3 decode of a MOD=2 distance uplink](https://wiki.dragino.com/assets/images/1656324539647-568-ae1a6e7dcad23be31e967d497e259694.png)

_§2.3.2 TTN v3 decode of a MOD=2 (distance) uplink: battery, DS18B20, ADC, digital input and interrupt, distance and the reserved field._

### MOD=1: I²C sensors on PB6 and PB7 — SHT20, SHT31 and BH1750

**Use it when** you want temperature and relative humidity (or illuminance) from an I²C sensor. MOD=1 is the factory default — §2.3.1 calls it "MOD=1 (Default Mode)" and §2.4.6 dates the SHT support to "the stock firmware since v1.5 with AT+MOD=1 (default value)". Switch with `AT+MOD=1` or downlink `0A 01`.

| Bytes | 1–2     | 3–4                   | 5–6       | 7                      | 8–9                                         | 10–11                  |
| ----- | ------- | --------------------- | --------- | ---------------------- | ------------------------------------------- | ---------------------- |
| Field | Battery | Temperature (DS18B20) | ADC (PA0) | Digital in & interrupt | Temperature (SHT20/SHT31) **or** BH1750 lux | Humidity (SHT20/SHT31) |

**Wiring (§2.4.6).** The manual's photograph is an SHT31 with flying leads; the colour key is printed on the diagram itself: **yellow → PB6, green → PB7, black → GND, red → VDD**. VDD is the battery rail ("2.5\~3.3v from the battery + diode", §2.8) and is always on, which is fine for the sleep current of these sensors but rules out anything hungry.

![SHT31 wired to the LSN50v2: yellow to PB6, green to PB7, black to GND, red to VDD](https://wiki.dragino.com/assets/images/image-20220902163605-2-7b75c6f6535662580742bd28d14dac09.png)

_§2.4.6 SHT31 connection to the LSN50v2 — yellow → PB6, green → PB7, black → GND, red → VDD._

**Decoding (§2.4.6).** "Convert the read byte to decimal and divide it by ten":

* Temperature `0116(H)` = 278 → **27.8 °C**
* Humidity `0248(H)` = 584 → **58.4 %**

**BH1750 illuminance (firmware v1.7.0).** §2.4.12: "Since v1.7.0 firmware, MOD=1 support this sensor. The sensor value is in the 8th and 9th bytes." The official decoder tells the two apart by the humidity field: if bytes 10–11 are zero it reports `Illum` (lux) from bytes 8–9, otherwise it reports `TempC_SHT` and `Hum_SHT`. A genuine SHT reading of exactly 0.0 % RH would therefore be decoded as lux — a quirk of the decoder, not of the node.

**Nothing on the bus.** With no I²C sensor fitted the two fields come back as `7F FF` and `FF FF`, the decoder prints `NULL`, and the frame is still a valid 11 bytes. That is what a first out-of-the-box uplink looks like.

**Other I²C sensors need source changes.** §2.4.6 is explicit: "Different I2C sensors have different I2C commands set and initiate process, if user want to use other I2C sensors, User need to re-write the source code to support those sensors. SHT20 code in LSN50 will be a good reference." There is no generic I²C passthrough mode.

### MOD=2: distance — SEN0208 ultrasonic, LIDAR-Lite V3HP, TF-Mini plus and TF-Luna

**Use it when** you want a level or proximity reading. `AT+MOD=2` (downlink `0A 02`). The manual adds a firmware floor: "Please use firmware version > 1.6.5 when use MOD=2, in this firmware version, user can use LSN50 v1 to power the ultrasonic sensor directly and with low power consumption."

| Bytes | 1–2 | 3–4                   | 5–6 | 7                      | 8–9                                      | 10–11    |
| ----- | --- | --------------------- | --- | ---------------------- | ---------------------------------------- | -------- |
| Field | BAT | Temperature (DS18B20) | ADC | Digital in & interrupt | Distance (LIDAR-Lite V3HP or ultrasonic) | Reserved |

**The ultrasonic option — DFRobot SEN0208 (§2.4.8).** "The LSN50 detects the pulse width of the sensor and converts it to mm output. The accuracy will be within 1 centimeter. The usable range (the distance between the ultrasonic probe and the measured object) is between 24cm and 600cm." The wiring photo is annotated **+5V ↔ +5V, Trig ↔ PB12, Echo ↔ PA11, GND ↔ GND** — the probe is one of the reasons the switched +5 V rail exists.

![SEN0208 ultrasonic sensor wired to the LSN50v2: +5V to +5V, Trig to PB12, Echo to PA11, GND to GND](https://wiki.dragino.com/assets/images/1656380061365-178-e219bf5c58235951f48ccfcec8d68e97.png)

_§2.4.8 SEN0208 ultrasonic sensor on the LSN50v2: +5 V → +5 V, Trig → PB12, Echo → PA11, GND → GND._

**Reading it.** "The ultrasonic sensor uses the 8th and 9th byte for the measurement value." Example from §2.4.8: **`0C2D`(H) = 3117(D) → 3117 mm = 311.7 cm**. The decoder computes `Distance_cm = ((bytes[7] << 8) | bytes[8]) / 10` and returns `NULL` on `00 00`. Bytes 10–11 are "Reserved" for the ultrasonic and LIDAR wiring; if you leave them at `FF FF` the decoder simply omits `Distance_signal_strength`, whereas `00 00` will be printed as a signal strength of 0.

**The LIDAR option.** §2.3.2 also names the **LIDAR-Lite V3HP** on the same two bytes — same field positions, no signal-strength field.

**The TF-Mini plus and TF-Luna (UART) option — a different byte order.** For these two lidars §2.3.2 prints a _separate_ table, and the ADC and digital-input fields move:

| Bytes | 1–2 | 3–4                   | 5                      | 6–7 | 8–9                                | 10–11                    |
| ----- | --- | --------------------- | ---------------------- | --- | ---------------------------------- | ------------------------ |
| Field | BAT | Temperature (DS18B20) | Digital in & interrupt | ADC | Distance (TF-Mini plus or TF-Luna) | Distance signal strength |

So a decoder written for the ultrasonic layout will mis-read a TF-Luna frame. Both TF wiring diagrams carry the same instruction: "Need to remove R3 and R4 resistors to get low power. Since firmware v1.7.0." On hardware v2.1 those resistors are already 4.7 kΩ, but they still have to come off for the TF sensors.

### MOD=3 and MOD=8: three ADC channels, and the oil-sensor resistance example

**MOD=3 (3 ADC + I²C, 12 bytes).** The mode for three analogue voltages plus an I²C sensor. Note that the battery moves to the _last_ byte and is reported in tenths of a volt, not millivolts:

| Bytes | 1–2     | 3–4     | 5–6     | 7                               | 8–9                              | 10–11                  | 12                  |
| ----- | ------- | ------- | ------- | ------------------------------- | -------------------------------- | ---------------------- | ------------------- |
| Field | ADC PA0 | ADC PA1 | ADC PA4 | Digital in (PA12) & INT1 (PB14) | Temp (SHT20/SHT31) or BH1750 lux | Humidity (SHT20/SHT31) | Battery (0.1 V/LSB) |

**MOD=8 (3 ADC + 1 DS18B20, since firmware v1.8.0).** The same three analogue inputs with a single one-wire probe and no I²C sensor, back to 11 bytes:

| Bytes | 1–2 | 3–4                   | 5–6        | 7                       | 8–9        | 10–11      |
| ----- | --- | --------------------- | ---------- | ----------------------- | ---------- | ---------- |
| Field | BAT | Temperature (DS18B20) | ADC1 (PA0) | Digital in & INT (PB14) | ADC2 (PA1) | ADC3 (PA4) |

**The ADC rule (§2.4.4).** "The ADC pins in LSN50 can measure range from 0\~Vbat, it use reference voltage from STM32. If user need to measure a voltage > VBat, please use resistors to divide this voltage to lower than VBat, otherwise, it may destroy the ADC pin." Readings are reported in millivolts: **`0x021F` = 543 mV**. The same paragraph carries the warning that sets the floor for the whole device: "minimum VBat is 2.5v, when battery lower than this value, Device won't be able to send LoRa Uplink."

**Worked example — a resistive oil-level sensor (§2.4.4).** The manual's own analogue case: "In the LSN50, we can use PB4 and PA0 pin to calculate the resistance for the oil sensor."

1. Solder a **10 kΩ** resistor between PA0 and VCC.
2. Screw the oil sensor's two pins to **PA0** and **PB4**.
3. Drive PB4 low and read the ADC; the divider is 10 kΩ to VCC against the sensor to ground, so `R_sensor = 10 kΩ × V_ADC / (V_CC − V_ADC)`.
4. The manual's numbers: **ADC = `0x05DC` = 0.9 V** with VCC (BAT) at **2.9 V** → **4.5 kΩ**.
5. "Since the Bouy is linear resistance from 10 \~ 70cm" — convert resistance to depth linearly over that 60 cm span.

![Oil-level buoy sensor with the 10 to 70 cm linear travel marked](https://wiki.dragino.com/assets/images/image-20220627172409-28-43ef5303c75c7b8b9fc69453cf8c5610.png)

_§2.4.4 oil-sensor buoy: the float travels a linear 10–70 cm, and the resistance is read through the PA0/PB4 divider._

The diagram in §2.4.4 is annotated in Chinese and the two equations are images, so the formula above is the algebra rearranged from the circuit it draws, cross-checked against the manual's own 0.9 V / 2.9 V / 4.5 kΩ example.

### MOD=4 and MOD=9: three DS18B20 probes, and two event counters

**MOD=4 (3 × DS18B20, since firmware v1.6.1).** Three one-wire temperature probes on three separate pins:

| Bytes | 1–2 | 3–4                          | 5–6 | 7                      | 8–9                 | 10–11                |
| ----- | --- | ---------------------------- | --- | ---------------------- | ------------------- | -------------------- |
| Field | BAT | Temperature 1 (DS18B20, PB3) | ADC | Digital in & interrupt | Temperature 2 (PA9) | Temperature 3 (PA10) |

**The resistor caveat.** §2.3.4: "In hardware version v1.x and v2.0, R3 & R4 should change from 10k to 4.7k ohm to support the other 2 x DS18B20 probes. In hardware version v2.1 no need to change R3, R4, by default, they are 4.7k ohm already." If probe 2 and probe 3 read `NULL` on a v1.x or v2.0 board, that is the cause.

**MOD=9 (3 × DS18B20 + two interrupt counters, since firmware v1.8.0, 17 bytes).** The manual warns "the hardware version needs to support three interrupt versions" and "Power loss or restart will reset the count". The layout also moves the interrupt pin to PA4:

| Bytes | 1–2 | 3–4                 | 5–6                 | 7                            | 8–9                  | 10–13          | 14–17          |
| ----- | --- | ------------------- | ------------------- | ---------------------------- | -------------------- | -------------- | -------------- |
| Field | BAT | Temperature 1 (PB3) | Temperature 2 (PA9) | Digital in & interrupt (PA4) | Temperature 3 (PA10) | Count 1 (PB14) | Count 2 (PB15) |

**DS18B20 decoding (§2.4.2).** The field is a signed 16-bit value in tenths of a degree, and the manual's own two examples are the shortest way to remember the sign convention:

* `0105H` → highest bit 0 → `0105H / 10` = **26.1 °C**
* `FF3FH` → highest bit 1 → `(FF3FH − 65536) / 10` = **−19.3 °C**
* `7F FF` (and `FF FF` in the SHT slots) → printed as **NULL**: probe not connected or not answering.

In the v1.8.0 decoder the same sign extension is written `parseFloat(((((bytes[7] << 24) >> 16) | bytes[8]) / 10).toFixed(1))`. Because MOD=9 is 17 bytes it is unusable at DR0 on US915/AU915/AS923 (see the 11-byte limit above); MOD=4 at 11 bytes fits anywhere.

### MOD=5: HX711 load cell — zero and span calibration, and the 4-byte weight

**Use it when** you want weight from a load cell through an HX711 bridge amplifier. `AT+MOD=5`. §2.3.5 dates it to firmware v1.6.2 and adds: "Please use v1.6.5 firmware version so user no need to use extra LDO for connection."

**Calibrate before you trust a number.** "Each HX711 need to be calibrated before used":

1. **Zero** — "Don't put anything on load cell and run AT+WEIGRE to calibrate to Zero gram" (downlink `08 01`).
2. **Span** — "Put a known weight thing on load cell and run AT+WEIGAP to adjust the Calibration Factor". The factor's default is **400**. The manual's example: `AT+WEIGAP=403.0` → response **"Weight is 401 g"**; iterate on the returned weight until it matches the reference mass. Downlink form: `08 02 aa bb` = factor `0x(aabb)/10`.

**Payload (13 bytes since v1.8.0).**

| Bytes | 1–2 | 3–4                   | 5–6 | 7                      | 8–11                    | 12–13    |
| ----- | --- | --------------------- | --- | ---------------------- | ----------------------- | -------- |
| Field | BAT | Temperature (DS18B20) | ADC | Digital in & interrupt | Weight, grams (4 bytes) | Reserved |

**Version boundary — do not mix decoders.** §2.3.5: "Remove the limit of plus or minus 5Kg in mode 5, and expand from 2 bytes to 4 bytes (Since its maximum number of bytes is 4 bytes with positive and negative So its maximum weight is 2,147,483,647), the unit is g. (Since v1.8.0)". Before v1.8.0 the field was two bytes with a ±5 kg ceiling; a v1.8.0 decoder on older firmware (or the reverse) will read the wrong bytes.

**The word order is odd.** The decoder assembles `Weight = (bytes[9] << 24) | (bytes[10] << 16) | (bytes[7] << 8) | bytes[8]` — the low 16 bits come first (bytes 8–9) and the high 16 bits follow (bytes 10–11). 401 g is therefore `01 91 00 00`, not `00 00 01 91`. A 13-byte frame also exceeds the 12-byte DR0 boundary.

### MOD=6 and MOD=7: counting on PB14, and three interrupt contacts

**MOD=6 (counting, since firmware v1.6.5).** "In this mode, the device will work in counting mode. It counts the interrupt on the interrupt pins and sends the count on TDC time." The manual's example is a PIR sensor used as a count source, and it notes: "Power loss or restart will reset the count".

| Bytes | 1–2 | 3–4                   | 5–6 | 7          | 8–11                  |
| ----- | --- | --------------------- | --- | ---------- | --------------------- |
| Field | BAT | Temperature (DS18B20) | ADC | Digital in | Count (PB14, 4 bytes) |

**MOD=7 (three interrupt contacts, since firmware v1.8.0).** Needs the three-interrupt hardware revision. Each contact reports a trigger flag and a state bit in its own byte:

| Bytes | 1–2 | 3–4         | 5–6 | 7                               | 8           | 9          | 10–11    |
| ----- | --- | ----------- | --- | ------------------------------- | ----------- | ---------- | -------- |
| Field | BAT | Temperature | ADC | Digital in (PA12) & INT1 (PB14) | INT2 (PB15) | INT3 (PA4) | Reserved |

**Choosing the edge with AT+INTMODx.** `AT+INTMOD1` is PB14, `AT+INTMOD2` is PB15 and `AT+INTMOD3` is PA4. The parameter is 0 = disabled, 1 = rising **and** falling edge, 2 = falling, 3 = rising — and §2.3.9 adds a restriction: "When using pins as counters (e.g., in Counting Modes), the mode AT+INTMODx=1 (both edges) is NOT supported." Examples: `AT+INTMOD1=0`, `AT+INTMOD2=2`, `AT+INTMOD3=3`. The equivalent downlink is **`06 00 aa bb`**, where `aa` selects the pin (00 PB14, 01 PB15, 02 PA4) and `bb` is the mode (00–03) — e.g. `06 00 01 02` = `AT+INTMOD2=2`.

**Presetting a counter.** `AT+SETCNT=aa,bb` — "When aa is 1, set the count of PB14 pin to BB … downlink `09 01 bb bb bb bb`; when aa is 2 … `09 02 bb bb bb bb`" (PB15).

**The door-contact example (§2.4.5, needs firmware > 1.5.1).** One wire to PB14, the other to VCC; the magnet pair is 106 mm × 16 mm × 16 mm with 89 mm fixing centres. "The software by default uses the falling edge on the signal line as an interrupt" — for both-edge detection on the door you send `AT+INTMOD=1`, and the state is read from the top bit of byte 6: `door = (bytes[6] & 0x80) ? "CLOSE" : "OPEN"`. NC and NO contact types wire identically but decode inverted, so pick one in the decoder. Shorted contacts draw "3v3/R14 = 3.2/1Mohm = 0.3uA which can be ignored". Hardware older than v1.3 ("produced before 2018-Nov") has **no R14 fitted** — run `AT+INTMOD=0`, or "solder R14 with 10M resistor and C1 (0.1uF)".

![Two-wire magnetic door contact switch for the PB14 interrupt input](https://wiki.dragino.com/assets/images/1656379210849-860-e1e0144c916fe65ea3bbe2669de88196.png)

_§2.4.5 two-wire magnetic contact switch: 106 × 16 × 16 mm, 89 mm fixing centres; one wire to PB14, the other to VCC._

### The digital-input byte: reading the mode, the input state and the door bit

Every FPort 2 frame carries one byte at index 6 (the 7th byte) that is not a measurement — it is the working mode, the PA12 logic level and the interrupt state packed together. §2.4.13: "The working MOD info is contained in the Digital in & Digital Interrupt byte (7th Byte). User can use the 3rd \~ 7th bit of this byte to see the working mod."

| Bit | Mask   | Meaning                                                                     |
| --- | ------ | --------------------------------------------------------------------------- |
| 0   | `0x01` | `EXTI_Trigger` — an interrupt fired since the last uplink (modes 1–5 and 7) |
| 1   | `0x02` | PA12 digital-input level: 1 = HIGH (`Digital_IStatus` = H)                  |
| 2–6 | `0x7C` | Working mode index `(byte6 >> 2) & 0x1F`                                    |
| 7   | `0x80` | Door/contact state from the interrupt pin: 1 = CLOSE (modes 1–5 and 7)      |

**Mode index = AT+MOD − 1.** §2.4.13 documents only six values (0: MOD1 … 5: MOD6); the v1.8.0 decoder extends the same field through 6 = MOD7 "3Interrupt", 7 = MOD8 "3ADC+1DS18B20" and 8 = MOD9 "3DS18B20+2Count". So `AT+MOD=1` shows as `0`, and `AT+MOD=9` as `8` (`0x20` in the byte) — the numbering in the manual and in the payload differ by one.

**Two modes suppress the interrupt fields.** In MOD=5 (weight) and MOD=6 (counting) the decoder skips `EXTI_Trigger` and `Door_status`, because those bytes carry the weight or the counter. Modes 3 (3ADC+I²C) and 8 express the mode through the same nibble and still report the door bit.

**Reading it by hand.** `byte6 = 0x02` → mode index 0 (MOD1), PA12 high, no trigger, door open. `byte6 = 0x0E` → index 3 (MOD4), PA12 high, door open. `byte6 = 0x9A` → index 6 (MOD7), PA12 high, door **closed** and an interrupt pending.

### Decoding FPort 2: the v1.8.0 decoder in blocks, and seven worked frames

All nine modes uplink on **FPort 2**. The official decoder — `LSN50V2_TTN_v1.8.0.txt` in `github.com/dragino/dragino-end-node-decoder`, folder `LSN50 & LSN50-v2` — is one `decodeUplink(input)` with `switch (input.fPort)`: `case 2` for measurements, `case 5` for the device-information reply, anything else returns `Unsupported fPort`. It refuses short frames: "Invalid Payload Length" below 9 bytes, below 12 bytes in mode 2, below 17 bytes in mode 8.

**The common block.** Four fields are parsed before the mode is considered:

```js
var mode = (bytes[6] & 0x7c) >> 2;
decode.Digital_IStatus = bytes[6] & 0x02 ? 'H' : 'L';
if (mode != 2) {
  decode.BatV = ((bytes[0] << 8) | bytes[1]) / 1000;          // V
  decode.TempC1 = /* signed 16-bit / 10, 'NULL' on 7F FF */;   // DS18B20
  if (mode != 8) decode.ADC_CH0V = ((bytes[4] << 8) | bytes[5]) / 1000;
}
if (mode != 5 && mode != 6) {
  decode.EXTI_Trigger = bytes[6] & 0x01 ? 'TRUE' : 'FALSE';
  decode.Door_status  = bytes[6] & 0x80 ? 'CLOSE' : 'OPEN';
}
```

**Then the mode branches**, and `Node_type` is fixed at `'LSN50'`:

* **mode 0 — `IIC`**: `TempC_SHT` (bytes 8–9, ÷10) and `Hum_SHT` (10–11, ÷10), or `Illum` in lux when the humidity word is zero.
* **mode 1 — `Distance`**: `Distance_cm` = bytes 8–9 ÷ 10 (`NULL` on `00 00`); `Distance_signal_strength` = bytes 10–11 unless `FF FF`.
* **mode 2 — `3ADC+IIC`**: `BatV` = byte 12 ÷ 10; `ADC_CH0V`/`ADC_CH1V`/`ADC_CH4V` from bytes 1–2, 3–4, 5–6; then the same I²C pair in bytes 8–11.
* **mode 3 — `3DS18B20`**: `TempC2` (8–9), `TempC3` (10–11).
* **mode 4 — `Weight`**: `Weight` = `(b9<<24)|(b10<<16)|(b7<<8)|b8` g.
* **mode 5 — `1Count`**: `Count` = bytes 8–11, unsigned 32-bit.
* **mode 6 — `3Interrupt`**: `EXTI1_Trigger`/`EXTI1_Status` from byte 6 (`0x01`/`0x80`), `EXTI2_*` from byte 7 (`0x10`/`0x01`), `EXTI3_*` from byte 8 (`0x10`/`0x01`).
* **mode 7 — `3ADC+1DS18B20`**: `ADC_CH1V` (8–9), `ADC_CH4V` (10–11).
* **mode 8 — `3DS18B20+2Count`**: `TempC2` (5–6), `TempC3` (8–9), `Count1` (10–13), `Count2` (14–17).

**Seven frames through the v1.8.0 decoder.** All are FPort 2, all built from the manual's own examples (`0105` = 26.1 °C, `FF3F` = −19.3 °C, `021F` = 543 mV, `0116` = 27.8 °C, `0248` = 58.4 %, `0C2D` = 311.7 cm, `0B45` = 2885 mV):

| Mode | Uplink hex                         | What the decoder returns                                                                                      |
| ---- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| MOD1 | `0B45 0105 021F 02 0116 0248`      | BatV 2.885 · TempC1 26.1 · ADC\_CH0V 0.543 · Digital\_IStatus H · Door OPEN · TempC\_SHT 27.8 · Hum\_SHT 58.4 |
| MOD2 | `0B45 0105 021F 06 0C2D FFFF`      | mode `Distance` · Distance\_cm 311.7 · no signal-strength field · Digital\_IStatus H                          |
| MOD3 | `021F 02BC 0000 0A 0116 0248 1D`   | `3ADC+IIC` · ADC\_CH0V 0.543 · ADC\_CH1V 0.700 · ADC\_CH4V 0.000 · TempC\_SHT 27.8 · Hum\_SHT 58.4 · BatV 2.9 |
| MOD4 | `0B45 0105 021F 0E FF3F 7FFF`      | `3DS18B20` · TempC1 26.1 · TempC2 −19.3 · TempC3 NULL                                                         |
| MOD5 | `0B45 0105 021F 12 0191 0000 0000` | `Weight` · Weight **401** g (low word `0191` first) · 13 bytes                                                |
| MOD6 | `0B45 0105 021F 16 0000000A`       | `1Count` · Count 10 · no `Door_status` field                                                                  |
| MOD7 | `0B45 0105 021F 1A 11 00 0000`     | `3Interrupt` · EXTI1 FALSE/OPEN · EXTI2 TRUE/CLOSE · EXTI3 FALSE/OPEN                                         |

Watch the byte-6 value in each row: `02` → mode index 0, `06` → 1, `0A` → 2, `0E` → 3, `12` → 4, `16` → 5, `1A` → 6. Each is `(AT+MOD − 1) << 2` plus the PA12-high bit (`0x02`).

### FPort 5: asking the node who it is with downlink 26 01

"Downlink 26 01 can query device upload frequency, frequency band, software version number, TDC time" (§2.5.2). The answer is a fixed **7-byte uplink on FPort 5** — any other length is rejected with "Invalid Payload Length", and any FPort other than 2 and 5 is "Unsupported fPort".

| Byte  | 1         | 2         | 3                     | 4                      | 5–7                    |
| ----- | --------- | --------- | --------------------- | ---------------------- | ---------------------- |
| Field | Band code | SUB\_BAND | Firmware (low nibble) | Firmware (two nibbles) | TDC in seconds, 24-bit |

**Band code.** `01` EU868 · `02` US915 · `03` IN865 · `04` AU915 · `05` KZ865 · `06` RU864 · `07` AS923 · `08` AS923\_1 · `09` AS923\_2 · `0A` AS923\_3 · `0B` CN470 · `0C` EU433 · `0D` KR920 · `0E` MA869 · `0F` AS923\_4. `SUB_BAND` is the sub-band number, or `FF` for "NULL".

**Version and TDC.** `FIRMWARE_VERSION = (b2 & 0x0f) + '.' + ((b3 >> 4) & 0x0f) + '.' + (b3 & 0x0f)` — so v1.8.0 is `01 80`. `TDC_sec = (b4 << 16) | (b5 << 8) | b6`; the default 300 s is `00 01 2C`.

**One worked reply:** `01 FF 01 80 00 01 2C` → band EU868, no sub-band, firmware 1.8.0, uplink interval 300 s. The manual's own capture is the screenshot below; the decoded line prints those four field names in a single row in the TTN "Payload decoded" panel.

![TTN console payload panel showing the decoded FPort 5 device-information reply: firmware version, frequency band, sub-band and TDC](https://wiki.dragino.com/assets/images/image-20220823173929-8-bf94c6c295dd3d82c29696f0a1eb8c3d.png)

_§2.5.2 the FPort 5 reply to `26 01` as it appears in the console: firmware version, frequency band, sub-band and TDC (s)._

### Downlink and AT command reference

Everything the LSN50v2 adds on top of the shared Dragino command set, in one table. The left column is what you send over the air (FPort 1 for most configuration), the middle column is the same setting from the serial console.

| Downlink            | AT command               | Effect                                                           |
| ------------------- | ------------------------ | ---------------------------------------------------------------- |
| `0A aa`             | `AT+MOD=aa`              | Working mode 1–9                                                 |
| `06 00 aa bb`       | `AT+INTMOD1/2/3=bb`      | Interrupt edge on PB14 / PB15 / PA4 (`aa` = 00/01/02)            |
| `07 aa bb`          | `AT+5VT=…`               | +5 V on-time in ms; default 500 (since v1.6.3)                   |
| `08 01`             | `AT+WEIGRE`              | Zero the HX711                                                   |
| `08 02 aa bb`       | `AT+WEIGAP=…`            | Calibration factor = `0x(aabb)/10`, default 400                  |
| `09 01 bb bb bb bb` | `AT+SETCNT=1,bb`         | Preset the PB14 counter (`09 02 …` for PB15)                     |
| `21 00 01`          | `AT+DISMACANS=1`         | Ignore MAC answers that would overflow the DR                    |
| `26 01`             | —                        | Query band / firmware / TDC; reply on FPort 5                    |
| `32 01 05A0 0B40`   | `AT+DDETECT=1,1440,2880` | Offline detect: confirmed uplinks from 24 h to 48 h, then rejoin |
| `33 02 01`          | `AT+SETMAXNBTRANS=2,1`   | Cap NBTrans at 2; step FCnt on each retry                        |

**What three of those actually do.** `AT+DISMACANS` (default 0) splits the reply when "the MACANS of the reply server plus the payload exceeds the maximum number of bytes of 11 bytes (DR0 of US915, DR2 of AS923, DR2 of AU915)": the node then sends an empty payload on **FPort 4** and the real data separately. Setting it to 1 tells the node to ignore the MAC answer instead.

`AT+DDETECT` (default `1,1440,2880`, since v1.8.0) is a watchdog in minutes: after 24 h without any downlink the node switches to confirmed uplinks until 48 h; if a downlink arrives it reverts to unconfirmed, and if none arrives it rejoins at the `AT+RJTDC` period, "For AU915/US915, device will use the sub-band used for last join".

`AT+SETMAXNBTRANS` (default `1,0`) stops the server's LinkADR from raising NBTrans and draining the cell: "if value1(NBTrans)=1, end node set NBTrans max to 1, even downlink LinkADR request end node to set NBTrans to higher value such as 6". Set value2 = 1 for **ChirpStack**, "because Chirpstack will ignore same FCNT in re-transmission" — the downlink is `33 02 01`.

**AT-only helpers.** `AT+GETSENSORVALUE=0` reads the current sensors on the serial port; `=1` also uploads. `AT+DECRYPT=1` uploads unencrypted, `=0` encrypts (default). `AT+DISFCNTCHECK=1` re-syncs the downlink counter when the server's count is lower than the node's or beyond 16384. `AT+RPL=5` copies each received downlink back up on **FPort 100** as `aa xx xx xx xx`, where `aa` is `00` when the configuration changed and `01` when it did not.

**Common commands** — uplink interval, ADR, data rate, rejoin interval and reset — are not repeated here: §2.5.1 delegates them to the shared _End Device AT Commands_ document, the same set covered in the [Dragino documentation hub](./).

### The AT command console: wiring, 9600 baud and the first commands

§3.1: "LSN50 supports AT Command set in the stock firmware. You can use a USB to TTL adapter to connect to LSN50 for using AT command." The enclosure is already open and the adapter lands on the pin header:

| Adapter | LSN50v2 pin | Note                                                            |
| ------- | ----------- | --------------------------------------------------------------- |
| TXD     | PA3         | adapter transmit → node receive                                 |
| RXD     | PA2         | node transmit → adapter receive                                 |
| GND     | GND         | common ground                                                   |
| —       | SW1         | **Flash** to run and talk; **ISP** only to flash over this port |

**Serial settings: 9600.** §3.1: "you need to set the serial baud rate to 9600 to access the serial console for LSN50" — 9600 8-N-1, no flow control. That is not the 115200 of the newer Dragino end nodes; the Flash Loader of §4.1 uses 115200 with **Even** parity instead, so check the setting when you switch tasks.

**First sign of life.** "LSN50 will output system info once power on": the banner names the device, image version, frequency band and DevEUI, then prints `OK` after each command. A banner with no image version means firmware older than v1.3 (§4).

**Typing.** Every command needs an ENTER at the end — §7.3's "AT Command input doesn't work" is a terminal that does not append one. After the last command send `ATZ` to apply it, return SW1 to Flash, unplug and press RESET.

![USB-TTL adapter wired to LSN50 v2: TXD to PA3, RXD to PA2, GND to GND, with the SW1 ISP/flash switch](https://wiki.dragino.com/assets/images/image-20220627165424-25-888e4e6d8986dad95a047c2560f26942.png)

_§3.1 LSN50 v2 on a USB-TTL adapter: TXD ↔ PA3, RXD ↔ PA2, GND ↔ GND; SW1 in ISP to program, Flash to run._

![USB-TTL adapter wired to the LSN50 v1 board with the same TXD PA3 RXD PA2 GND hookup](https://wiki.dragino.com/assets/images/image-20220627165424-24-745520a835a410637526f011ba1de57d.png)

_§3.1 the same hookup on LSN50 v1 — the three signals did not move._

### 8-channel mode for US915, AU915 and CN470, and single-channel ABP

**The problem (§6.5).** "By default, the frequency bands US915, AU915, CN470 work in 72 frequencies. Many gateways are 8 channel gateways, and in this case, the OTAA join time and uplink schedule is long and unpredictable while the end node is hopping in 72 frequencies."

**The fix is two commands:** `AT+CHE=2` then `ATZ`. "The device will work in Channel 8-15 & 64-71 for OTAA, and channel 8-15 for Uplink" — the 500 kHz channels always stay in for OTAA. Compare the rows of the §6.5 US915 table:

| `AT+CHE`    | 125 kHz channels                                              | 500 kHz channels       |
| ----------- | ------------------------------------------------------------- | ---------------------- |
| 0 (default) | 0–63, 902.3 … 914.9 MHz                                       | 64–71, 903 … 914.2 MHz |
| 2           | 8–15 → 903.9, 904.1, 904.3, 904.5, 904.7, 904.9, 905.1, 905.3 | 64–71                  |

Those eight are exactly the TTN US915 set: "903.9 … 905.3 – SF7BW125 to SF10BW125" plus "904.6 – SF8BW500". §7.2's "Why I can't join TTN V3 in US915 / AU915 bands?" is answered by this section. AU915 is the same scheme on its own channel table.

**Single-channel gateway such as LG01/LG02 — ABP on one frequency (§6.6).** Create an **ABP** device on the server and enter NETSKEY and APPSKEY from the device; the DevAddr is generated there (a CLI can change it). Then, for an LG02 on 868.4 MHz:

| Command                | Effect                                   |
| ---------------------- | ---------------------------------------- |
| `AT+FDR`               | factory defaults, keys reserved          |
| `AT+NJM=0`             | ABP                                      |
| `AT+ADR=0`             | ADR off                                  |
| `AT+DR=5`              | data rate 5 — "Set AT+DR=3 for 915 band" |
| `AT+TDC=300000`        | 5-minute interval                        |
| `AT+CHS=868400000`     | single frequency, 868.4 MHz              |
| `AT+DADDR=26 01 1A F1` | device address                           |
| `ATZ`                  | reset MCU to apply                       |

![US915 uplink channel table for AT+CHE values 0 to 8 with the 500 kHz block at channels 64 to 71](https://wiki.dragino.com/assets/images/image-20220627160940-13-aa292a573d32f56fe05a6cb3027203a4.png)

_§6.5 the US915 channel table: each `AT+CHE` row is eight 125 kHz channels; channels 64–71 are the 500 kHz block._

![PuTTY console capture of the single-channel ABP command sequence ending with TX on 868400000 Hz at DR 5](https://wiki.dragino.com/assets/images/image-20220627160542-12-fb76324578deb5e779c66a8a0ce0c552.png)

_§6.6 the sequence on COM19: banner, seven `OK`, `JOINED`, then "TX on freq 868400000 Hz at DR 5"._

### Firmware upgrade: Flash Loader over TTL, ST-LINK V2, and changing band

The images live in the Dropbox folder of §2.7. There are two ways in: the TTL port you already use for AT commands (§4.1), or an ST-LINK V2 on the SWD pins (§4.2). Both need the enclosure open.

**Route 1 — serial, ST Flash Loader Demonstrator (§4.1).**

1. Download the Flash Loader demonstrator and the LSN50v2 image files.
2. Wire the USB-TTL adapter to PA3/PA2/GND as in §3.1, set **SW1 to ISP**, press **RESET** — "enter program mode".
3. In the tool choose UART, the right COM port, **115200**, 8 data bits, **Even** parity, echo disabled → `Board detected` / "Target is readable".
4. Select the image and program it. Then "Switch SW1 back to flash state and push the RESET button. The LSN50v2 will then run the new firmware."

**Route 2 — ST-LINK V2 on SWD (§4.2).** GND ↔ GND, SWCLK ↔ PA14, SWDIO ↔ PA13, RST ↔ NRST. Install the ST-LINK driver and ST-LINK Utility, open the image at `0x08000000`, press **Program Verify**, Start. "If this step fails, ST-LINK can't establish connection to LSN50v2, please try to swap SWDIO & SWCLK pin. Some ST-LINK v2 devices are incorrectly marked."

**Three rules after either route (§4).** "Always run AT+FDR to reset parameters to factory default after an update image." Keys survive `AT+FDR` only "if the update is from image >= v1.3 to another image version >= v1.3 … Otherwise (e.g. from v1.2 to v1.3), AT+FDR may erase the keys." And "since image v1.3, the firmware will show version info during boot" — the version line in the console banner is how you confirm the write.

**Changing band (§6.3)** is the same upload with another region's image; §6.1 explains why the hardware differs: "Although the LoRa chip can support a wide range of Frequencies, we provide different versions of the hardware for best tune of the LoRa hardware part." **Developer guide (§5):** software `github.com/dragino/LoRa_STM32` (STM32CubeExpansion\_LRWAN), hardware `github.com/dragino/Lora/tree/master/LSN50`, Keil project `…/DRAGINO-LRWAN(AT)/MDK-ARM/STM32L072CZ-Nucleo/Lora.uvprojx`, compile notes on `docs.dragino.com/docs/LoRaWAN-General-Configuration/stm32-firmware-upgrade/`; the band is a Keil preprocessor symbol. §6.4's private-LoRa demo (LoRa Shield + UNO, 868.3 MHz) is "a reference/demo and we do not provide further software development support".

![Flash Loader Demonstrator set to COM19, 115200 baud, even parity, showing Board detected](https://wiki.dragino.com/assets/images/image-20220627163821-19-440d31eadf7489cf5ce50272184f447b.png)

_§4.1 Flash Loader Demonstrator: SW1 in ISP, RESET, then UART at 115200 with Even parity — "Board detected … Target is readable"._

![LSN50 v2 wired to a USB-TTL adapter for a serial firmware upload](https://wiki.dragino.com/assets/images/image-20220627163506-18-745520a835a410637526f011ba1de57d.png)

_§4.1 the wiring for the serial upload: the same TXD → PA3, RXD → PA2, GND → GND hookup, SW1 in ISP._

![STM32 ST-LINK Utility showing the IN865 image loaded at 0x08000000 ready for Program Verify](https://wiki.dragino.com/assets/images/image-20220627164303-22-829c30814e45a43345d53f0cb96fb291.png)

_§4.2 STM32 ST-LINK Utility with `IN865.hex` loaded at `0x08000000` — the moment before "Program Verify"._

### Power: VDD, the +5 V rail, the battery pack and replacing it

**Two ways to feed a sensor (§2.8).**

* **VDD — battery rail, always on.** "VDD is 2.5\~3.3v from the battery + diode, the VDD is always on, so when use VDD to power external sensor, make sure the sensor has a low power consumption in sleep mode (less 50 uA) to get a long battery life." §2.4.9 repeats the warning: with a hungry sensor "the battery of LSN50v2 will run out very soon".
* **+5 V — alive only while sampling.** "LSN50v2 will enable +5V output before all sampling and disable the +5v after all sampling." Added in hardware v1.2, P-MOS controlled from v1.3, rated 600 mA continuous and 1 A pulse. Its on-time is `AT+5VT` — default **500** (ms) since v1.6.3, and `AT+5VT=1000` gives "1000ms + sampling time for other sensors", because the timer starts before the reading.

§2.8's own advice: "Always test the actually current pass by the JP2 jumper when connect to a new type of sensor." A µA meter in series with JP2 is the only honest measurement of what a new sensor costs at sleep.

**The battery pack (§2.9).** "LSN50v2 uses ER26500 + SPC1520 battery pack" — "a 4000mAh or 8500mAh Li/SOCI2 Battery and a Super Capacitor", non-rechargeable, "low discharge rate (<2% per year)", "designed to last for more than 5 years". §1.2 adds the discharge limits: 130 mA continuous, 2 A boost for 1 s.

**Do not sample faster than every 5 minutes (§2.9.2).** "The Li-SICO battery is designed for small current / long period application. It is not good to use a high current, short period transmit method. The recommended minimum period for use of this battery is 5 minutes." The super capacitor is what "can enlarge the battery life for high frequency use (update period below 5 minutes)" — a buffer, not a licence.

**Replacing it (§2.9.3).** Any cell with "output … between 3v to 3.6v" will do. "On the main board, there is a diode (D1) between the battery and the main circuit. If you need to use a battery with less than 3.3v, please remove the D1 and shortcut the two pads of it so there won't be voltage drop between battery and main board." The same section says the default pack "includes a ER18505 plus super capacitor", against the ER26500 of §2.9 — see the validation notes.

### Commissioning checklist and acceptance testing

Derived from §2.2 and §2.3: a bench run before the node goes outdoors.

**Before power-on.**

1. Record DevEUI, AppEUI and AppKey from the sticker (§2.2).
2. Create the application and add the device manually in The Things Stack; set the frequency plan to the `XX` band of the order code.
3. Paste the decoder into the payload formatter (the §2.3.10 "Decode payload in The Things Network" flow).
4. Choose the mode (`AT+MOD=n`) and wire the sensor — +5 V for 5 V-only parts, VDD only for parts that sleep below 50 µA.
5. Set the interval (`AT+TDC`), remembering the 5-minute floor.

**At power-on.**

6. Fit the JP2 jumper; the LED blinks on each transmit.
7. Wait for the join, then for the first uplink at the end of the TDC.
8. Decode it: battery in mV (§2.4.1: `0x0B45` = 2885 mV) and the mode-specific fields.
9. Check that the working-mode nibble in byte 7 (`byte7 >> 2 & 0x1f`) matches the mode you set.

**Acceptance table.**

| Test          | How                                 | Pass criterion                                                       |
| ------------- | ----------------------------------- | -------------------------------------------------------------------- |
| Join          | OTAA after JP2                      | Join-request / join-accept in the console, then an uplink            |
| Mode          | `AT+MOD=n`, one uplink              | Byte 7 nibble = n−1; decoder names the mode                          |
| Battery field | Decode bytes 1–2                    | About 2900–3300 mV on a fresh pack                                   |
| +5 V rail     | `AT+5VT=1000`, LED or scope on +5 V | Rail rises only during sampling, \~1 s + sample time                 |
| DS18B20 ×3    | MOD=4                               | All three temperatures present (NULL → check R3/R4)                  |
| Distance      | MOD=2 against a known gap           | Within "1 centimeter" over 24–600 cm                                 |
| Counter       | MOD=6, ten pulses                   | Count = 10, and resets on a power cycle                              |
| Downlink      | e.g. `0A 05`                        | Next uplink shows the new setting; `AT+RPL=5` echoes it on FPort 100 |
| Device info   | `26 01`                             | 7-byte FPort 5 reply, firmware 1.8.0                                 |
| Sleep current | µA meter in series with JP2         | A figure you accept against §2.9                                     |

### Troubleshooting

| Symptom                                          | Likely cause                                           | Fix                                                                                                                                                                                                                        |
| ------------------------------------------------ | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Firmware upload fails "most of times" (§7.1)     | Windows 10, adapter/PC chipset, wrong switch state     | Run Flash Loader in **Windows 7 compatibility mode**; check AT works, SW1/PA12 changes level, RESET works; try another PC or adapter — "the FT232 USB TTL adapter has a reliability issue with the PC USB chipset (Intel)" |
| No join on US915 / AU915 (§7.2, §6.5)            | The node is hopping over 72 channels                   | `AT+CHE=2`, `ATZ` — 8-channel mode                                                                                                                                                                                         |
| No join on a 72-channel plan at DR0              | 12-byte payload and the 11-byte limit (§2.3)           | Raise DR to 1+, or use MOD=1/2/4/8                                                                                                                                                                                         |
| Server shows a NULL payload                      | Payload longer than the DR allows                      | Same: DR1+ or a shorter mode; `AT+DISMACANS=1` for MAC-answer overflow                                                                                                                                                     |
| Console shows output, typing does nothing (§7.3) | No ENTER in the string                                 | Append ENTER / CR+LF in the terminal                                                                                                                                                                                       |
| Banner has no version                            | Image older than v1.3 (§4)                             | Flash current firmware; keys may need re-entering                                                                                                                                                                          |
| No banner at all                                 | SW1 in ISP, or TX/RX not crossed                       | SW1 → Flash; TXD → PA3, RXD → PA2                                                                                                                                                                                          |
| AT commands accepted, no change                  | Not reset                                              | `ATZ` (or RESET) after the last command                                                                                                                                                                                    |
| Battery drains quickly                           | Sensor on VDD, short TDC, or node left in command mode | Move to +5 V; TDC ≥ 5 min; press RESET after the console session                                                                                                                                                           |
| Second and third DS18B20 read NULL               | R3/R4 are 10 kΩ on v1.x and v2.0                       | Change them to 4.7 kΩ, or use a v2.1 board (§2.3.4)                                                                                                                                                                        |
| Interrupt input ignores edges                    | R14 not fitted on boards before 2018-11                | `AT+INTMOD=0`, or fit 10 MΩ + 0.1 µF (§2.4.5)                                                                                                                                                                              |
| Weight reads 401 g at 400 g                      | Calibration factor                                     | `AT+WEIGRE`, then `AT+WEIGAP=…` and iterate                                                                                                                                                                                |
| Weight field looks wrong after a firmware change | Pre-v1.8.0 two-byte weight                             | Use the matching decoder; v1.8.0 weight is 4 bytes, low word first                                                                                                                                                         |
| Temperature is negative or garbage               | Sign not extended                                      | Signed 16-bit, tenths: `FF3F` = −19.3 °C                                                                                                                                                                                   |
| Node cannot change working mode                  | It is an LSN50V2-S31B                                  | Different firmware — re-flash with the LSN50v2 image (§6.8)                                                                                                                                                                |
| Wrong band / no band match                       | Hardware is band-specific                              | Flash the image for the band (§6.3)                                                                                                                                                                                        |

**Where the manual sends you for help (§10):** support@dragino.com, Monday to Friday 09:00–18:00 GMT+8, with the model, the steps and the observed output.

### Frequently asked questions

**Is there a ready-built sensor inside?** No. The box holds the node, an external antenna and a spring antenna (§9); every transducer is a separate order.

**Which mode should I start with?** MOD=1 for an SHT20/SHT31 or BH1750, MOD=4 for up to three DS18B20 probes, MOD=3 for three analogue voltages. The default out of the box is MOD=1, and with nothing on the bus it uploads NULL temperature and humidity in a valid 11-byte frame.

**How long will the battery last?** Dragino quotes "more than 5 years" for the battery (§2.9.1) and warns against an uplink interval shorter than 5 minutes (§2.9.2). There is no whole-node current table; measure through JP2 (§2.8) and use the Dragino battery life guide.

**Can I use a 5 V sensor?** Yes — on the switched +5 V rail, which is the reason it exists. Give it more time with `AT+5VT`. Do not leave it on VDD.

**Why does my payload read NULL?** Either the sensor is not answering (nothing wired, wrong pins) or the frame is longer than the data rate allows — 12 bytes at DR0 on US915/AU915/AS923.

**Can I connect something else on I²C?** Not without editing the source: "Different I2C sensors have different I2C commands … User need to re-write the source code" (§2.4.6).

**Is it LoRaWAN 1.0.2 or 1.0.3?** Both are printed (§1.2 and §1.3). The firmware is a standard OTAA Class A end device; check the version you intend to certify against.

**What is the RF difference between 433, 868, and 915 MHz versions?** "we provide different versions of the hardware for best tune of the LoRa hardware part" (§6.1) — the band is fixed by hardware and by firmware image.

**Can it do point-to-point LoRa instead?** §6.4 gives a demo using the LoRa raw example, with no support commitment. For product use, stay on LoRaWAN.

**What does the 26 01 downlink give me?** A 7-byte FPort 5 frame: band code, sub-band, firmware version (e.g. `01 80` = 1.8.0) and TDC in seconds.

**How do I replace the battery?** With any 3–3.6 V cell, keeping the diode in place; below 3.3 V, remove D1 and bridge its pads (§2.9.3).

### Downloads and technical documents

| Resource                                | Link                                                                                                                            | Purpose                                                  |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Dragino LSN50v2 documentation page      | https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/lsn50v2/                                             | the source for this guide, §1–§11                        |
| DRAGINO\_LSN50 AT Commands v1.5.1 (PDF) | http://www.dragino.com/downloads/index.php?dir=LSN50-LoRaST/\&file=DRAGINO\_LSN50\_AT\_Commands\_v1.5.1.pdf                     | the command reference §2.5.1 delegates to                |
| Firmware and change log (Dropbox)       | https://www.dropbox.com/sh/9k0a6sn8a94dc03/AAD54woDmnmAMUMY2WfKfjxoa?dl=0                                                       | the image files of §2.7 and §4                           |
| Image download folder (Dropbox)         | https://www.dropbox.com/scl/fo/e8tj75c12ecumt4qvx3w0/APfXGCagGqiDYqkl7cnItlk?rlkey=fetgsmo9amewolmlikj1z5qt5\&st=x3lyjibj\&dl=0 | the §11 "Image Download" link                            |
| End-node decoder repository             | https://github.com/dragino/dragino-end-node-decoder/tree/main/LSN50%20%26%20LSN50-v2                                            | `LSN50V2_TTN_v1.8.0.txt` and the other decoders          |
| TTN v1.8.0 decoder (raw)                | https://raw.githubusercontent.com/dragino/dragino-end-node-decoder/main/LSN50%20%26%20LSN50-v2/LSN50V2\_TTN\_v1.8.0.txt         | paste into the payload formatter (§2.3.10)               |
| Product page                            | https://www.dragino.com/products/generic-end-node/item/155-lsn50-v2.html                                                        | §11 "Product Page"                                       |
| STM32L072 datasheet (ST)                | https://www.st.com/resource/en/datasheet/stm32l072cz.pdf                                                                        | the MCU of §1.2                                          |
| Battery documents                       | https://www.dragino.com/downloads/index.php?dir=datasheet/Battery/                                                              | §2.9.1's battery dimension and datasheets                |
| LoRa raw example (LSN50)                | http://www.dragino.com/downloads/index.php?dir=LSN50-LoRaST/LoRa\_Raw\_Example/LSN50/\&file=lora\_send.zip                      | the §6.4 private-LoRa demo                               |
| LoRa library for the Arduino            | http://www.dragino.com/downloads/index.php?dir=LSN50-LoRaST/LoRa\_Raw\_Example/Arduino/\&file=LoRa.zip                          | the receiver side of §6.4                                |
| LoRa receive sketch (Dropbox)           | https://www.dropbox.com/sh/u9s41qdx5yujwcb/AAAT5r4QkMaeOogWrzJt7Wn4a?dl=0                                                       | the §6.4 Arduino sketch                                  |
| Document base (Dropbox)                 | https://www.dropbox.com/sh/djkxs7mr17y94mi/AABVlWbM9uzK9OA3mXyAT10Za?dl=0                                                       | §11 "Data Sheet, Document Base"                          |
| Dragino battery life guide              | https://www.dragino.com/downloads/downloads/LoRa\_End\_Node/Battery\_Analyze/DRAGINO\_Battery\_Life\_Guide.pdf                  | the §2.9 "Battery Info & Power Consumption Analyze" link |
| ST Flash Loader demonstrator            | https://www.st.com/en/development-tools/flasher-stm32.html                                                                      | the tool of §4.1                                         |
| STM32CubeExpansion\_LRWAN source        | https://github.com/dragino/LoRa\_STM32/tree/master/STM32CubeExpansion\_LRWAN                                                    | §5 software source                                       |

**Not on the page.** No PDF datasheet text, no schematic, no dimension drawing beyond the §9 numbers, no whole-node current table, no firmware change-log text (it is a Dropbox folder), and no IP rating before hardware v2.0.

### References and validation

**Sources read on 26 December 2026:** the Dragino documentation page `https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/lsn50v2/`, all sections (§1–§11), and the official `LSN50V2_TTN_v1.8.0.txt` decoder in `github.com/dragino/dragino-end-node-decoder`. Retail price: the OpenELAB retailer comparison workbook, row 289, as of 18 December 2026.

**What was checked:** the mode tables against the §2.3 and §2.4 tables; each worked frame in the seven-row decoder table was recomputed by hand from the decoder source; the FPort 5 formula and the band codes were read from §2.5.2; the `AT+CHE` channel list was taken from the §6.5 table; every price was copied from the workbook row.

**Conflicts and gaps in the official manual, flagged for the reader:**

1. **LoRaWAN version** — §1.2 prints "1.0.2 Specification", §1.3 "1.0.3 Class A, Class C".
2. **Flash size** — "128KB" (§1.2) against "192 Kbytes" (§1.1).
3. **Battery capacity** — 4000 mAh (§1.2) against 8500 mAh (§1.3); both exist as the `ZZ` order option.
4. **Band list** — §1.3 adds MA869, which is not in the §8 order codes.
5. **Cable hole** — §1.2 names M20, while §8 says v2 "doesn't have this version".
6. **Battery pack** — "ER26500 + SPC1520" (§2.9) against "includes a ER18505" (§2.9.3).
7. **Mode nibble** — §2.4.13 only documents values 0–5 (MOD1–MOD6), though firmware has MOD1–MOD9.
8. **AT+MOD list** — §2.5.2 names only modes 1–5.
9. **Interrupt command name** — §2.4.5 writes `AT+INTMOD=1`, §2.3.9 writes `AT+INTMOD1=1`.
10. **Minimum battery for uplink** — 2.5 V (§2.4.4) against a 2.1 V supply range.
11. **§6.2 asks about the "LT LoRa part"** — a copy from the LT series page.
12. **§6.6 screenshot banner reads AU915** while the console shows TX on 868400000 Hz at DR 5, and the text says "AT+DR=3 for 915 band".
13. **§8 has the typo "8500mAg".**
14. **§2.4.4 equations are images** and the diagram is in Chinese; the oil-sensor formula is rearranged here from the circuit it draws and checked against the manual's own 0.9 V / 2.9 V / 4.5 kΩ example.
15. **§2.4.4 records a per-mode weight limit** ("plus or minus 5Kg") that §2.3.5 says was removed in v1.8.0.

**Disclaimer.** No hardware testing was performed; values were transcribed from the official documentation and should be confirmed against the current Dragino manual before procurement or deployment.

**Source review date: 26 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino SN50v3 sensor node](dragino-sn50v3-generic-sensor-node.md) · [Dragino LT-22222-L I/O controller](dragino-lt-22222-l-io-controller.md) · [Dragino S31/S31B temperature sensor](dragino-s31-s31b-temperature-humidity-sensor.md) · [Dragino LHT65N/LHT65S](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino RS485 converters](dragino-rs485-lb-rs485-ln-lorawan-converter.md) · [AIoT documentation overview](../aiot-wiki-home-page.md) · [OpenELAB Wiki home](../../)
