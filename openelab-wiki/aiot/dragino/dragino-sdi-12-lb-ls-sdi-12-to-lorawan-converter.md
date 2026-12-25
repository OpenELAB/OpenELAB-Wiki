---
description: >-
  Dragino SDI-12-LB and SDI-12-LS SDI-12 to LoRaWAN converter guide: 12 V sensor
  supply, FPort 2 payload and variable DATACUT/DATACONV data, FPort 5 status,
  FPort 100 debug replies, FPort 3 datalog, AT
keywords:
  - Dragino SDI-12
  - SDI-12-LB LoRaWAN converter
  - SDI-12-LS solar converter
  - SDI-12 to LoRaWAN
  - SDI-12 FPort 2
  - SDI-12 AT commands
  - SDI-12 payload decoder
  - AT+COMMAND SDI-12
  - AT+DATACUT example
  - AT+DATACONV
  - SDI-12 datalog FPort 3
  - SDI-12 FPort 5 status
  - SDI-12 12V output
  - Dragino SDI-12 price EU868
  - LoRaWAN soil moisture sensor node
---

# Dragino SDI-12-LB and SDI-12-LS SDI-12 to LoRaWAN Converters: Payload, Commands and Setup

{% hint style="info" %}
**Exact model naming.** This page covers the LoRaWAN **SDI-12-LB** (8500 mAh Li-SOCl₂) and **SDI-12-LS** (solar panel + 3000 mAh Li-ion) converters, ordered as `SDI-12-LB-XX-YY` or `SDI-12-LS-XX-YY` where `XX` is the band (AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470) and `YY` is the cable-gland hole (M12 or M16). It is a **bridge, not a sensor**: it polls an external 1200-baud SDI-12 probe, can supply it with 3.3 V, 5 V or 12 V, and returns the probe’s own bytes on **FPort 2**, with 7-byte status on **FPort 5**, debug replies on **FPort 100** and stored records on **FPort 3**. The NB-IoT siblings `SDI-12-CB`, `-CS` and `-NS` are different radios and are excluded. No IP rating is printed.
{% endhint %}

### What Dragino SDI-12-LB/LS SDI-12 to LoRaWAN converter is — and what it is not

The SDI-12-LB/LS is a **protocol converter, not a sensing element**. SDI-12 is a 1200-baud, single-data-line serial protocol used by agricultural and weather-station sensors; the Dragino unit generates the correct `aI!`, `aM!`, `aC!`, `aD0!` and `aR!` frames, waits for the probe’s reply and forwards those bytes over LoRaWAN. It also switches the probe’s power rail: `+3V3_OUT`, `+5V_OUT` and `+12V_OUT` are on the terminal strip, and the manual claims 5 V at 300 mA and 12 V at 100 mA. That 12 V rail is usually why an SDI-12 sensor works with this converter at all.

**There is no fixed payload decoder.** Unlike a temperature or door sensor whose bytes are a fixed map, an SDI-12 sensor returns ASCII that differs by manufacturer, command and reading count. Dragino’s own §2.2 and §2.4.6 say to write the decoder for the sensor in use, and point at the `dragino-end-node-decoder` repository only as a starting point. The converter’s guaranteed framing is the FPort 2 header, the byte cuts configured with `AT+DATACUTx` (or whole returns with `AT+ALLDATAMOD=1`), and optional numeric conversion with `AT+DATACONVx`.

**What it is not.** It is not a gateway, not a logger inside the probe and not an NB-IoT product: the look-alike `SDI-12-CB`, `-CS` and `-NS` use cellular radios and cannot join LoRaWAN. No SDI-12 probe, cable or power supply is included, and the order code’s `YY` suffix chooses an M12 or M16 cable gland. The product is intended for outdoor agriculture and weather stations, but the manual prints **no IP rating**; the enclosure has a pressure-equalisation valve and a gland, so route the cable downward and do not treat it as submersible.

### Variant, probe and order-code matrix

| Model             | Battery / power                                       | Band suffix (`XX`)                                     | Gland (`YY`) |
| ----------------- | ----------------------------------------------------- | ------------------------------------------------------ | ------------ |
| `SDI-12-LB-XX-YY` | 8500 mAh Li-SOCl₂ ER26500 + SPC1520; not rechargeable | AS923, AU915, EU433, EU868, KR920, US915, IN865, CN470 | M12 or M16   |
| `SDI-12-LS-XX-YY` | Solar panel + 3000 mAh rechargeable Li-ion            | same eight orderable bands                             | M12 or M16   |

Both models carry the same SIB v1.2 board and the same `+3V3_OUT`, `+5V_OUT`, `+12V_OUT`, `SDI-12_DATA`, `VDC_IN`, `IDC_IN`, `INT` and `GPIO_EXTI` terminals. The manual’s FPort 5 frequency table defines **fourteen** band codes (including KZ865, RU864, AS923-1/-2/-3 and MA869) although §1.2 and the §8 order list offer only the eight above; read the band byte rather than assuming every code is orderable.

**Not covered on this page.** The NB-IoT/LTE-M `SDI-12-CB`, `SDI-12-CS` and `SDI-12-NS` are a separate cellular family and appear in the workbook; the `-CB` and `-CS` prices are not LoRaWAN prices. The SDI-12-LB/LS also resembles the RS485-LB/LS converter mechanically, but the two use different protocols and payload commands — do not swap their documentation. There are no probe bundles: a Hygrovue10, SIL-400, TEROS-12, ENTELECHY EP, GroPoint Profile-8 or Acclima TDR probe is a separate purchase.

**Firmware generations matter.** The base manual describes v1.0.0, while datalog and several commands begin at v1.3.0 and `AT+NEWLINE` at v1.3.2. The firmware Dropbox link in §2.8 carries no change-log text, so read the installed version from FPort 5 and choose the command set that matches it. An older v1.0 unit ignores the datalog polls and `AT+DATACONVx` documented here.

### Official specifications

| Parameter             | Official figure                                                                                     |
| --------------------- | --------------------------------------------------------------------------------------------------- |
| Microcontroller       | 48 MHz ARM, 256 KB flash, 64 KB RAM                                                                 |
| Supply                | Built-in battery, 2.5–3.6 V; 5 V 300 mA and 12 V 100 mA support rails                               |
| Operating temperature | −40 to +85 °C                                                                                       |
| LoRa band             | 862–1020 MHz (“Band 1 (HF)” in §1.3); +22 dBm constant RF output; RX sensitivity down to −139 dBm   |
| SDI-12 interface      | 1200-baud SDI-12 on `SDI-12_DATA`, with switched 3.3 V, 5 V and 12 V supply outputs                 |
| Current input         | 0–20 mA; accuracy 0.02 mA; resolution 0.001 mA                                                      |
| Voltage input         | 0–30 V; accuracy 0.02 V; resolution 0.001 V                                                         |
| Battery — LB          | Li-SOCl₂, 8500 mAh, unchargeable; self-discharge <1 %/year at 25 °C; 130 mA continuous, 2 A for 1 s |
| Battery — LS          | Solar panel + 3000 mAh rechargeable Li-ion                                                          |
| Current draw          | 5 µA sleep at 3.3 V; 125 mA at +20 dBm; 82 mA at +14 dBm                                            |
| LoRaWAN               | 1.0.3 Class A, OTAA by default; BLE v5.1 configuration; wireless OTA firmware update                |

The 0–20 mA and 0–30 V inputs are **additional** channels exposed by `AT+EXT`, not the SDI-12 data line; they add 4 bytes of pulse count, 2 bytes of voltage and 2 bytes of current between the payload-version byte and the sensor returns. The 5 V and 12 V ratings are output-rail limits, not the maximum sensor current the converter can source on every rail at once.

### Specifications the manual does not publish

The manual prints no IP rating, no enclosure dimensions or weight in the text, and no values at all in the §9 packing fields (“Device Size: cm”, “Device Weight: g”). The LB and LS mechanical drawings carry dimensions, but the packing table is left blank. It also omits antenna gain/VSWR; SDI-12 cable length and bus capacitance; boost efficiency and warm-up current; the LoRaWAN regional-parameter revision; airtime tables; flash endurance; the `AT+SDITIMING` units; and firmware change logs.

The datasheet lists 0–20 mA and 0–30 V measurement inputs without explaining in §1.3 that they arrive only via `AT+EXT`. No LoRaWAN decoder is supplied for arbitrary SDI-12 data because the sensor returns are device-specific, and the repository link is a folder rather than a ready-to-use universal decoder. It gives no EN/UKCA numbers, surge/ESD rating or enclosure installation standard.

### Retailer claims versus the official manual

The 18 December 2026 comparison workbook holds EU868 listings for the LoRaWAN models from Antratek and EXP-Tech; prices are snapshots and VAT treatment differs.

| Retailer | Listing / SKU                             | Price                       | Model                       |
| -------- | ----------------------------------------- | --------------------------- | --------------------------- |
| Antratek | `SDI-12-LB-EU868-M12`                     | €65.39 incl. / €54.95 excl. | LB, M12 gland               |
| Antratek | `SDI-12-LS-EU868`                         | €71.34 incl. / €59.95 excl. | LS, solar; gland not stated |
| EXP-Tech | `SDI-12-LB-EU868-M12`                     | €45.90 excl.                | LB, M12 gland               |
| EXP-Tech | `SDI-12-LB-EU868-M16`                     | €45.90 excl.                | LB, M16 gland               |
| EXP-Tech | `SDI-12-LS-EU868-M12` (SKU `EXP-R51-209`) | €52.00 excl.                | LS, M12 gland               |
| EXP-Tech | `SDI-12-LS-EU868-M16`                     | €52.00 excl.                | LS, M16 gland               |

EXP-Tech is the cheaper LoRaWAN listing in the workbook on an ex-VAT basis, while Antratek is the only shop showing both tax treatments and the only one listing the `SDI-12-LB` with an explicit M12 SKU. The workbook also contains one IoT-Shop row titled “Dragino SDI 12 Converter” at €73.66, marked **single listing / match not confirmed** and with no SKU, so it cannot be relied on as a price for either LoRaWAN model. The `SDI-12-CB`, `-CS` and `-NS` rows in the workbook are NB-IoT/LTE-M siblings and are deliberately excluded from this LoRaWAN comparison. No retailer in the workbook lists a probe, solar-mount kit or band other than EU868.

### The official illustrations: what each figure shows

![Dragino SDI-12-LB and SDI-12-LS converters](https://wiki.dragino.com/assets/images/image-20240103165259-3-65cfc8a7eef8b333425fc475e6ea4c4e.png)

_LB (left, label and 8500 mAh pack) and LS (right, solar back), each with attachable antenna, push button / LED and cable gland. Source: Dragino SDI-12-LB/LS §1.1._

![SDI-12 sensor wiring to the converter](https://wiki.dragino.com/assets/images/1675212538524-889-3f45794d5d2c7b2099346b941c87bd4d.png)

_External sensor wiring: Sensor\_Power → +12V, Sensor\_Ground → GND and Sensor\_Data\_output → SDI-12\_DATA on the terminal strip. Source: Dragino SDI-12-LB/LS §1.4._

![SDI-12-LB and SDI-12-LS button and LED layout](https://wiki.dragino.com/assets/images/image-20250416151419-4-b3c9824e8356512944b9f193085713f1.jpeg)

_LB and LS views: antenna, push button, LED indicator / status LED, solar panel on the LS and pressure-equalisation valve. Source: Dragino SDI-12-LB/LS §1.6._

![SDI-12-LB/LS terminal pin mapping](https://wiki.dragino.com/assets/images/1675213198663-754-dc4739db81de4d6b5a6c43ce2d887c96.png)

_SIB v1.2 terminal strip: +3V3\_OUT, +5V\_OUT, GND, INT, IN1, IN2, IDC\_IN, VDC\_IN, SDI-12\_DATA, +12V\_OUT and GND. Source: Dragino SDI-12-LB/LS §1.7._

![SDI-12-LB mechanical drawing](https://wiki.dragino.com/assets/images/image-20250416151406-3-885784dc2902b3f6f6aae3e4e72ed5e6.jpeg)

_LB enclosure drawing: 117.50/127.80 mm length, 55.60 mm height, 40.50 mm width, 47 mm depth and 74 mm mounting pitch. Source: Dragino SDI-12-LB/LS §1.9.1._

![SDI-12-LS mechanical drawing](https://wiki.dragino.com/assets/images/image-20250329133856-1-c57b9093f9bf20a64df85ea4127cfee7.jpeg)

_LS enclosure drawing: 169 mm body, 102/79 mm width, 40 mm depth, 17.40 mm gland height and 53.50 mm mounting pitch. Source: Dragino SDI-12-LB/LS §1.9.2._

![SDI-12 FPort 5 status decoded in TTN](https://wiki.dragino.com/assets/images/1675215946738-635-59074ddafcda5bbedeb1f19dcf75782d.png)

_TTN live data after join: BAT 3.328, firmware 1.0.0, EU868, model SDI12-LB, sub-band NULL, with a downlink scheduled. Source: Dragino SDI-12-LB/LS §2.4.1._

![SDI-12 FPort 2 sample decoded in TTN](https://wiki.dragino.com/assets/images/1675216282284-923-0f59d2a0b7f740de1426bc3d18f53c8f.png)

_TTN FPort 2: BAT 3.328, EXTI\_trigger FALSE, Payver 1 and the DATACUT `data_sum` string from the METER TER12 example. Source: Dragino SDI-12-LB/LS §2.4.2._

![General SDI-12 command exchange in a COM terminal](https://wiki.dragino.com/assets/images/image-20230222143809-1-9cd8e29469742cc7c8546a582399c9fb.png)

_COM trace of 1I!, 1M!, 1D0!, 2M!, 2D0!, 3M!, 3D0!, 4M! and 4D0!: red arrows are SDI-12 commands and green arrows the sensor replies. Source: Dragino SDI-12-LB/LS §2.6.1._

![SDI-12 all-data-mode payload composition](https://wiki.dragino.com/assets/images/1675215782925-448-50bb02bbdacf2a0109a4eaa5df2fc0a4.png)

_AT+ALLDATAMOD=1 output: `F1 05` and `F2 15` prefixes identify COMMAND1/2 and return length; the linked payload combines all three returns. Source: Dragino SDI-12-LB/LS §2.3.4._

![Three SDI-12 sensors wired in parallel](https://wiki.dragino.com/assets/images/image-20230603122508-17-9386d156930b86a89b699b2ed5286cd7.png)

_SIL-400, TEROS-12 and Hygrovue10 on one terminal strip: all data lines to SDI-12\_DATA, all power to +12V and all grounds to GND. Source: Dragino SDI-12-LB/LS §2.6.5.2._

![LoRaWAN EU863-870 maximum payload table](https://wiki.dragino.com/assets/images/image-20240620145456-1-d8ba896c7cc286529cfea95280f90be0.png)

_RP002-1.0.3 Table 12: EU863–870 maximum application payload by data rate (N = 51 bytes at DR0–2, 115 at DR3, 222 at DR4–7, 50 at DR8). Source: Dragino SDI-12-LB/LS §7.4._

### Package contents, packing and the ACT button

The §9 packing list contains **one SDI-12-LB or SDI-12-LS converter** and nothing else: no SDI-12 probe, sensor cable, external power supply, SIM, mounting bracket or antenna cable is listed. The mechanical drawings show the attachable antenna fitted and the LB/LS labels; the text does not say whether the antenna ships detached. Size and weight fields are blank placeholders (“Device Size: cm”, “Device Weight: g”, “Package Size / pcs: cm”, “Weight / pcs: g”).

**ACT button and LEDs (§1.6).** A **1–3 s** press sends an uplink if the node is joined, blinks blue once and opens the BLE configuration window. A press **longer than 3 s** activates the node: the green LED fast-blinks five times, the radio enters OTA mode for 3 seconds and then starts an OTAA join; solid green for 5 seconds means the join succeeded. Pressing **five times** deactivates the node: red solid for 5 seconds, then deep sleep. BLE is active only after a button press or power-on/reset and shuts down after 60 seconds of inactivity. The LS model has a solar panel on its back and a pressure-equalisation valve; the LB uses the ER26500 + SPC1520 pack. There is no switch for choosing 12 V — the rail is controlled by `AT+12VT` and `AT+SETCNT`/`AT+EXT`.

### Uplink payload: bytes, sentinels and worked decodes

The converter has four uplink classes. **FPort 5** is device status, sent after join and on downlink `26 01`; its seven bytes are Sensor Model `0x17` (1) | Firmware Version (2, e.g. `0x0100` = v1.0.0) | Frequency Band (1) | Sub-band (1) | Battery mV (2, e.g. `0x0B45` = 2885 mV). Band codes are `01` EU868, `02` US915, `03` IN865, `04` AU915, `05` KZ865, `06` RU864, `07` AS923, `08` AS923-1, `09` AS923-2, `0A` AS923-3, `0B` CN470, `0C` EU433, `0D` KR920 and `0E` MA869. Sub-band is `00–08` for AU915/US915, `0B–0C` for CN470 and `00` otherwise.

**FPort 2** is the periodic sample: `Battery_mV & Interrupt_Flag` (2) | `PAYVER` (1, default `01`) | variable sensor return data. The high bit (bit 15) of the battery word marks an interruption-triggered uplink: mask the high byte with `0x80` — `0x0B45` gives `0x00` (normal) and `0x8B49` gives `0x80` (interrupt), with the low 15 bits still carrying the battery value. `AT+EXT=a,b,c` inserts a 4-byte counting channel, 2-byte `VDC_INPUT` and 2-byte `IDC_INPUT` between `PAYVER` and the sensor data. If the assembled payload is too long for the data rate, the server shows “payload not provided” (FAQ 7.4 recommends `AT+ADR=0` and `AT+DR=3`).

**FPort 100** carries the reply to a basic debug command (`AT+ADDRI`, `AT+ADDRM`, `AT+ADDRC`, `AT+ADDRR`) and to `AT+CFGDEV`, when the command’s uplink flag is set. If the probe does not answer, the node uplinks the literal `NULL` = `4E 55 4C 4C`. The basic downlinks are `AA 00 aa` (identification `aI!`), `AA 01 aa bb cc dd` (`aM!`/`aMC!`), `AA 02 ...` (`aC!`/`aCC!`) and `AA 03 ...` (`aR!`/`aRC!`); `aa` is the sensor address in ASCII in a downlink and in hex in the AT command, so `AT+ADDRI=0` sends `AA 00 30`. The `AT+CFGDEV` downlink is `A8 aa xx… bb cc dd` where `aa` is the command length, `bb` the wait in seconds (`00` = 810 ms), `cc` chooses uplink on FPort 100 and `dd` chooses whether to follow with `aD0!`; `AT+CFGDEV=0RC0!,1` is `A8 05 30 52 43 30 21 01 01`, and `AT+CFGDEV=0M!,1,1` is `A8 03 30 4D 21 01 01 01`.

**FPort 3** is the datalog reply (v1.3.0+): Unix timestamp (4) | Payload Length (1) | data, where the data itself is battery (2) + payload version (1) + sensor value. Each stored group saves at most 55 bytes of sensor data; a longer return is truncated. The manual’s example `68253B6E 12 0C7801F10D302B312E31372B32362E390D0A` decodes as timestamp `0x68253B6E` = 2025-05-15 00:55:10 UTC, length `0x12` = 18 bytes, battery `0x0C78` = 3192 mV, payload version `01`, and the ASCII value `0+1.17+26.9` with `0D 0A` line endings (`F1 0D` is the all-data-mode prefix for COMMAND1, 13 bytes).

**Worked `AT+DATACONV` example.** With `AT+ALLDATAMOD=1` and the manual’s four-command setup (`COMMAND1=0C!`, `COMMAND2=1C!`, `COMMAND3=0D0!`, `COMMAND4=1D0!`), the example uplink `0CFC 01 00C0 0102 02DD44 00FC 0001` decodes as battery `0x0CFC` = 3324 mV, `PAYVER 01`, then `0x00C0` = 192 ÷ 100 = 19.2, `0x0102` = 258 ÷ 10 = 25.8, `0x02DD44` = 187716 ÷ 100 = 1877.16, `0x00FC` = 252 ÷ 10 = 25.2 and `0x0001` = 1. The divisors are the ones used in the manual’s example: the converter transfers integers, and the decoder must apply the probe-specific scale from the sensor manual.

**Datalog fault tolerance.** Every sample is stored locally. The node sends stored records confirmed and checks for an ACK, but does not retransmit a missed record — it marks it non-ACK; once a later uplink is acknowledged it resends all non-ACK records at 10-second intervals. Capacity is 3072 groups: 3072 records for a return ≤10 bytes, 1536 for 11–25 bytes, 1024 for 26–40 bytes and 768 for 41–55 bytes. At the 20-minute default, 1536 records cover about 21 days. Poll with downlink `31 | start (4) | end (4) | interval 5–255 s (1)`, for example `31 68253B6E 68253E23 05`.

### Configuration: AT commands and downlinks

Shared DLWS-005 commands (`AT+DEUI`, `AT+APPEUI`, `AT+APPKEY`, `AT+ADR`, `AT+DR`, `AT+FCU`, `AT+PNACKMD`, `AT+SYNCMOD`, `AT+SYNCTDC`, `AT+TIMESTAMP`) are covered in the general guide; the table lists SDI-12-specific controls. Configure over BLE (60 s window after ACT), UART TTL or downlink.

| Task                           | AT command                     | LoRaWAN downlink                                  |
| ------------------------------ | ------------------------------ | ------------------------------------------------- |
| Uplink interval                | `AT+TDC=<ms>`                  | `01` + 3 bytes seconds (`0100003C` = 60 s)        |
| Interrupt mode on `GPIO_EXTI`  | `AT+INTMOD=0..3`               | `06` + 3 bytes (`06000003` = rising)              |
| Rail timing                    | `AT+3V3T`, `AT+5VT`, `AT+12VT` | `07` + rail + 2 bytes (`070301F4` = 12 V 500 ms)  |
| All data mode                  | `AT+ALLDATAMOD=1`              | `AB 01`                                           |
| Single or split uplink         | `AT+DATAUP=0\|1[,ms]`          | `AD 00`, `AD 01`, `AD 01 000014`                  |
| Payload version                | `AT+PAYVER=<n>`                | `AE 01` / `AE 05`                                 |
| Clear flash datalog            | `AT+CLRDTA`                    | `A3 01`                                           |
| SDI-12 timing                  | `AT+SDITIMING=<a>,<b>`         | `A9 0D 09`                                        |
| Pulse/voltage/current inputs   | `AT+EXT=a,b,c`                 | `0B aa bb cc`                                     |
| Set pulse count                | `AT+SETCNT=<n>`                | `0C` + 4 bytes (`0C 00000064` = 100)              |
| Newline splitting (v1.3.2)     | `AT+NEWLINE=ALL\|a+b+c\|NULL`  | `A5 01`, `A5 03 01 05 0F`, `A5 00`                |
| Time-sync interval             | `AT+SYNCTDC=a,b`               | `29 0C 00` (12 days), `29 0C 01` (12 hours)       |
| Status / configuration request | —                              | `26 01` → FPort 5; `26 02` → config on reply port |
| History poll                   | —                              | `31` + start (4) + end (4) + interval (1)         |

**Defining the SDI-12 commands.** Up to 15 commands live in `AT+COMMAND1` … `AT+COMMANDF`. The syntax is `AT+COMMANDx=<SDI-12cmd>,<wait_s>,<addrD0_mode>,<validation>`: for example `AT+COMMAND1=0RC0!,1,1,1` sends `0RC0!`, waits one second, follows with `aD0!`, and accepts only printable 0x20–0x7E replies. Mode 1 always sends `aD0!`; mode 2 (v1.3.0+) does not intercept the current return when `AT+ALLDATAMOD=1`, which lets two concurrent measurements overlap; mode 0 omits the follow-up. Validation is 0 none, 1 printable (0x20–0x7E), 2 any reply, 3 SDI-12 CRC; invalid replies trigger up to three retries. Each `AT+COMMANDx` needs `AT+DATACUTx=a,b,c`: `a` is expected length, `b=1` takes up to six single bytes and `b=2` up to three ranges, `c` lists positions. For `013METER TER12 112T12-00024895<CR><LF>`, `AT+DATACUT1=34,1,1+2+3` yields `0D 00 01 30 31 33`; `34,2,1~8+12~16` keeps two slices. Maximum return length is 100 bytes. The downlink form is `AF MM NN LL XX… YY`: `MM` is the command number 01–0F, `NN` is 1 for COMMAND or 2 for DATACUT, `LL` is the length and `YY` is 0 or 1 to uplink immediately. Adding a COMMAND without its DATACUT leaves the default cut in place. Clear entries with `AT+CMDEAR=<first>,<last>` or `09 aa bb`.

**Whole returns and numeric conversion.** `AT+ALLDATAMOD=1` (`AB 01`) uplinks every return without CRC checks and prefixes each with `FX,X` — `F1 05` means COMMAND1 returned five bytes; `AT+DATACUTx` still takes priority if set. `AT+DATACONVx=<pick>,<bytes>[+…]` (v1.3.0+, usually with `ALLDATAMOD=1`) converts up to five signed numbers into 1–4 bytes each: `AT+DATACONV1=1,2+2,2` is downlink `AC 01 01 02 02 02`; `AT+DATACONV4=1,3+2,2+3,2` (`AC 04 01 03 02 02 03 02`) keeps three values from `RETURN4`. `AT+CONVFORM=0,<text>` / `=1,<ascii>` switches ASCII/string form (max 80 bytes).

**Splicing and the extra channels.** `AT+DATAUP=0` (default) joins all returns into one uplink of battery + PAYVER + RETURN1 + RETURN2 + …; `AT+DATAUP=1` (or `1,<ms>`) sends battery (2) + PAYVER (1) + PAYLOAD COUNT (1) + PAYLOAD# (1) + data, with at most 6 bytes of valid data per uplink on US915/AU915 dwell=1 and up to 46 bytes on 51-byte bands, 15 segments and 1500 bytes total. `AT+NEWLINE` splits the `DATAUP` payload into `ALL` (all 15 separately), `a+b+c` or `NULL`, only when `DATAUP=1`. `AT+EXT=a,b,c` enables the 4-byte pulse counter on `GPIO_EXTI/3V3`, 2-byte 0–30 V input and 2-byte 0–20 mA input, with `AT+SETCNT=<n>` (`0C` + 4 bytes) presetting the count. `AT+INTMOD` sets the edge (0 off, 1 both, 2 falling, 3 rising). The output rails use `AT+3V3T` (0 = normally on, up to 65535 = normally off), `AT+5VT` (0 = normally off, up to 65535 = normally on) and `AT+12VT` (v1.2 defaults to on for 1 s; older firmware off), with `07` + rail + two bytes as the downlink.

**Datalog clock.** `SYNCMOD=1` and `PNACKMD=1` must be on. `AT+SYNCTDC` sets the time-sync period (its table maps `29 0C 00` to 12 days and `29 0C 01` to 12 hours, while §2.9.2 says 10 days); `AT+TIMESTAMP=<unix>` or `30` + 4 bytes sets the clock — `1742889625` is `3067E26299`, 2025-03-25 08:00:25 UTC. `AT+PDTA=a,b` prints pages (max 416), `AT+PLDTA=n,0|1` prints last n entries in hex or text, `AT+CLRDTA` clears flash, and `AT+SDITIMING=13,9` (`A9 0D 09`) is documented without units.

### Downloads and technical documents

| Resource                                          | Link                                                                                  |
| ------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Payload decoder repository (§2.2/§2.4.6)          | https://github.com/dragino/dragino-end-node-decoder/tree/main/                        |
| Current SDI-12-LB/LS manual                       | https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/sdi-12-lb/ |
| End-device AT and downlink reference              | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/at-commands-downlink/     |
| BLE configuration guide                           | https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/ble-configuration/        |
| OTA firmware update guide                         | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/lorawan-ota-upgrade-mode/       |
| UART TTL access and firmware update (FAQ 7.1–7.2) | https://wiki.dragino.com/docs/LoRaWAN-Firmware-Update/update-firmware-via-uart/       |
| Battery-life calculation                          | https://wiki.dragino.com/docs/FAQs/battery-life-calculation/                          |
| Firmware downloads (§2.8)                         | https://www.dropbox.com/sh/qrbgbikb109lkiv/AACBR-v\_ZhZAMengcY7Nsa1ja?dl=0            |
| LoRa Alliance RP002-1.0.3 (FAQ 7.4)               | https://lora-alliance.org/wp-content/uploads/2021/05/RP002-1.0.3-FINAL-1.pdf          |
| Dragino support                                   | support@dragino.com, Monday–Friday 09:00–18:00 GMT+8                                  |

§2.8 is a heading with only the Dropbox link and no change-log entries. The decoder link is the repository root, not a ready-made SDI-12 decoder: the sensor’s ASCII format and the chosen `DATACUT`/`DATACONV` layout determine the decode. The FAQ 7.4 table is Table 12 of RP002-1.0.3 (EU863–870 application payload by data rate), which is why the manual tells you to adjust DR when a long SDI-12 return exceeds the airtime limit.

### Frequently asked questions

**How do I activate the SDI-12-LB/LS?** Hold ACT over 3 s (§1.6): green fast-blinks five times, 3 s OTA mode, then join; solid green 5 s means joined. A 1–3 s press sends an uplink and opens the 60 s BLE window; five presses deactivate to deep sleep. §2.2’s “press for 5 seconds” describes the same gesture.

**Why is there no ready-made payload decoder?** The bytes after the FPort 2 header are the SDI-12 sensor’s own ASCII, cut and optionally converted by `AT+DATACUTx` / `AT+DATACONVx`; §2.2 and §2.4.6 leave the sensor-specific decoder to the user.

**Why does the server show `NULL`?** `NULL` (`4E 55 4C 4C`) on FPort 100 means no probe reply. Check the address (`aI!`), `SDI-12_DATA`/GND wiring, 12 V need and warm-up. If the probe needs 13 s (SIL-400/TEROS-12 + Hygrovue10 example), set `AT+12VT=13000` and matching `AT+SDITIMING`.

**Why is the uplink empty on FPort 0?** FAQ 7.4 attributes it to exceeding the data-rate payload limit. Set `AT+ADR=0` then `AT+DR=3` (AT or downlink), or shorten the return with `AT+DATACUTx`; the source table is RP002-1.0.3 Table 12.

**I defined a COMMAND but the output is still old.** `AT+DATACUTx` has priority over `AT+ALLDATAMOD=1`; adding a COMMAND needs its matching DATACUT, and the old DATACUT still applies otherwise. Clear the pair with `AT+CMDEAR` and re-check the FPort 2 bytes.

**Two sensors share address 0 — what now?** All these probes ship at address 0. Change one address with the probe’s `aAb!` command before polling concurrently; then set `AT+COMMANDx` mode 2 for both concurrent commands and `AT+ALLDATAMOD=1`. `AT+DATACUTx` must be cleared if you need the full variable-length returns.

**How do I split a long payload?** `AT+DATAUP=1` appends PAYLOAD COUNT and PAYLOAD# and caps each segment by data rate (6 bytes of data on US915/AU915 dwell=1, up to 46 on 51-byte bands); 15 segments and 1500 bytes total. `AT+NEWLINE=ALL` or `a+b+c` further separates groups on v1.3.2.

**Why is the datalog empty or timestamped 1970?** Datalog needs v1.3.0+, `SYNCMOD=1`, `PNACKMD=1` and a server answering `DeviceTimeReq` (TTN v3, ChirpStack, Loriot; TTN v2 discards it). Widen the `31` window and check `AT+TIMESTAMP` / `AT+SYNCTDC`.

**Why is the LED dead on the solar model?** The Li-ion protection circuit has latched after storage. Expose the solar panel to direct sunlight to wake the battery, then press ACT (FAQ 7.5). On the LB model, replace only with the specified ER26500 + SPC1520 pack.

**How do I change frequency band?** Flash the band-specific firmware image through OTA or UART TTL (FAQ 7.3); `XX` is fixed by the image, not by an AT command. Confirm the band byte in FPort 5 after flashing.

### Step-by-step: register and commission on a LoRaWAN network server

Dragino SDI-12-LB/LS SDI-12 to LoRaWAN converter is a LoRaWAN 1.0.3 Class A SDI-12 bridge that powers and polls external 1200-baud SDI-12 sensors, combines their returned bytes and sends the result on FPort 2, with FPort 5 status and FPort 3 stored records. The reviewed Dragino manual defines the join flow, the uplink port numbers and the payload decoder; the platform steps below describe the same flow on The Things Network v3 (TTN), The Things Stack, ChirpStack and other LoRaWAN 1.0.3-compatible servers. Read the model-specific activation table earlier on this page before touching the button: the ACT gesture changes the radio state, and pressing it repeatedly during a join does not make the join faster.

#### Step 1 — Confirm the gateway, region and antenna before registering the node

Commission the gateway first. It must be listening on the same frequency plan as the node — for example EU868 for an EU868 order code, US915 for a US915 order code, and so on. A gateway configured for the wrong regional plan can look healthy in its own Web UI while receiving nothing from the node. Confirm that the gateway EUI is registered on the network server, that its packet forwarder or Basic Station link is connected, and that the antenna connector is populated. For a Dragino SDI-12-LB/LS SDI-12 to LoRaWAN converter the receiver sensitivity is quoted down to 139 dBm and the maximum LoRa transmit power is +22 dBm constant; that is an RF specification, not a guarantee of coverage through walls, growing crops or metal cabinets.

Keep the node within a few metres of a known-good gateway for the bench commissioning. LoRaWAN link budgets can make a link work at kilometres, but a weak signal during provisioning makes join failures hard to separate from key errors. Put the node in a dry place, connect any probe or external power option before powering, and leave the enclosure closed enough to preserve the antenna and sensor geometry you plan to deploy.

#### Step 2 — Create the application and add the end device

In TTN v3, open **Applications → Create application**, give it a recognisable name such as `sdi12-node`, and choose the correct cluster for the gateway. Then use **Add end device**. For a Dragino OTAA node choose **Enter end device specifics manually** rather than auto-detecting from the EUI: manual entry makes the LoRaWAN version and regional parameters explicit. Select **LoRaWAN 1.0.3**, the regional parameters that match the gateway (for example RP002-1.0.3 for newer TTN applications or the server's 1.0.3 regional option), **OTAA**, and the exact frequency plan. Paste the **DevEUI**, **AppEUI/JoinEUI** and **AppKey** from the device label exactly as printed. Do not add spaces, change letter case inconsistently, or reuse keys from another node.

The Dragino label is the authoritative record for this unit. Photograph it before installation and store the photo with the asset record; the label is often inaccessible once the enclosure is bolted to a pole or buried at a probe head. For ChirpStack the same fields appear under **Device profiles** (LoRaWAN 1.0.3, Class A, OTAA) and **Devices → Add device**; for other servers use the equivalent OTAA registration screen. The SDI-12-LB/LS joins with OTAA and runs Class A. Register it as LoRaWAN 1.0.3, paste the DevEUI, JoinEUI and AppKey from the label, and confirm FPort 5 reports model `0x17`. It **does have an ACT button**: a 1–3 s press sends an uplink and opens the 60 s BLE window, a press longer than 3 s activates and starts OTAA (green fast-blink ×5, 3 s OTA mode, then solid green for 5 s when joined), and five presses deactivate it to deep sleep (solid red for 5 s). §2.2’s “press for 5 seconds” describes the same activation gesture loosely.

#### Step 3 — Add the payload decoder

Configure a JavaScript or Cayenne-style decoder before the first uplink so the console shows engineering units rather than raw hex. Dragino publishes decoder code in the [dragino-end-node-decoder repository](https://github.com/dragino/dragino-end-node-decoder/tree/main/); the product-specific format is documented earlier on this page. Add the decoder to the device profile or to the individual device, selecting the matching product folder and firmware-compatible version. Preserve the raw payload for troubleshooting: a decoded value of `0` can mean a legitimate zero, a missing probe or a decoder selecting the wrong byte layout, and only the hex payload distinguishes them.

**FPort 2** carries the periodic sample — battery and interrupt flag (2 bytes), payload version (1 byte) and the variable sensor return(s) — **FPort 5** is the seven-byte device status, **FPort 100** carries replies to `AT+ADDRI/ADDRM/ADDRC/ADDRR` and `AT+CFGDEV` debug commands, and **FPort 3** carries stored datalog records after a `31` poll. With no sensor reply the debug port uplinks the literal `NULL` (`4E 55 4C 4C`). Decode by FPort first: FPort 2 and FPort 3 have different headers and variable lengths. The network server should preserve the port number alongside the payload. If a decoding function ignores FPort and tries to parse every message as the sensor payload, status, command-response or history frames will produce misleading numbers. Use the manufacturer's decoder as the baseline, then add whatever asset metadata and unit conversions your dashboard needs in a separate function.

#### Step 4 — Activate the node and watch the join

Place the node near the gateway, make sure any external probe is connected, and follow the exact activation gesture in the product section above. An OTAA join is a two-way exchange: the node sends a Join Request (usually on a default join channel), the server returns a Join Accept encrypted with the AppKey, and the node derives its session keys. A gateway log that shows only repeated Join Requests and no Join Accept usually means the server rejected the keys, the DevEUI is wrong, or the gateway/server region is mismatched. A gateway log that shows nothing at all points to RF, antenna, frequency plan or an unactivated node.

On TTN v3 open **Live data** for the device and watch for the join message and the first uplink. On ChirpStack open the device's **LoRaWAN frames** and event log. Record the first uplink time, FPort, payload length, RSSI and SNR in the commissioning sheet. The first stable payload is the baseline for later comparisons; do not tune alarm thresholds or calibration until you have one clean reading.

#### Step 5 — Set the uplink interval, alarms and datalog deliberately

The reviewed manual's factory uplink period is 20 minutes by default (§2.1), changed with `AT+TDC=<ms>` or downlink `01` plus three bytes of seconds (`0100001E` = 30 s, `0100003C` = 60 s); the manual’s own `AT+TDC=?` response prints `30000` ms = 30 s, which conflicts with the 20-minute default. Long intervals preserve battery; short intervals give finer time resolution and increase airtime, duty-cycle use and (on cellular or public networks) operating cost. Change the interval with the product's documented AT command or LoRaWAN downlink, not by pressing the button repeatedly. After a downlink that changes the interval, wait for the next uplink and confirm the device reports the new value in its status or configuration response.

Alarm thresholds and datalog settings are separate from the periodic interval. Set thresholds from the actual process requirement and the sensor accuracy, not from a round number. For example, a soil-moisture alarm set at 30 % should account for the probe's stated accuracy and for the difference between mineral soil and the calibration medium. Datalog is useful when coverage is intermittent, but it only records when the feature is enabled and synchronised; the device cannot recover samples from a period when it was asleep without a time reference. The manual's datalog section explains the `SYNCMOD`, `PNACKMD`, timestamp and poll commands for each model.

#### Step 6 — Queue one downlink and confirm the return path

Class A downlinks are delivered after an uplink. Queue a harmless read-only request first — for example a request for device status or the current transmit interval — and watch the next uplink in the server's gateway or device log. Do not begin with a factory-reset or calibration command. If the request is accepted, the device replies on the documented port with the configured format. This proves both the downlink path and the server-side scheduling before you change anything that affects measurements.

For a first write test, change the interval to a temporary bench value, wait for the response, then restore the intended value. Record the exact payload you sent. If nothing arrives, check that the network server is scheduling the downlink in a Class A receive window and that the device is actually uplinking; a queued downlink is not transmitted by the gateway until the node's receive window opens.

#### Step 7 — Move to the installation site and repeat the acceptance check

After the bench join, move the node to its service location with the antenna orientation and probe depth intended for production. Trigger a manual uplink if the model supports it or wait for the scheduled one. Compare RSSI and SNR with the bench values, confirm the join survives the move (or that the gateway sees the new uplink), and verify that the payload still decodes. If the node is outside coverage, fix the antenna height, gateway placement or external antenna before changing the sensor configuration. A calibration or alarm change cannot repair a weak RF link.

#### Step 8 — Archive the asset record

Record the model, order code, band, DevEUI, join mode, frequency plan, firmware version, install date, gateway, antenna type, probe serial or type, calibration date, uplink interval, alarm thresholds, datalog status and battery type. Attach the commissioning payload and the photos of the label and enclosure. This record is what makes a later replacement possible without rebuilding the network registration from memory.

### Power, airtime and link-budget worked examples

The figures in this section are **worked engineering examples**, not manufacturer measurements. They show how to use the published numbers and where a design decision depends on assumptions the manual does not supply. The official battery-life guide is linked under **Downloads and technical documents**; use it for the manufacturer's own load model.

#### Worked example 1 — power and energy sanity check

Published figures: **5 µA** sleep at 3.3 V, **125 mA** at +20 dBm and **82 mA** at +14 dBm, with an **8500 mAh** Li-SOCl₂ LB pack. At the 20-minute default there are 72 uplinks/day. Assuming 0.3 s at 125 mA: `125 mA × 72 × 0.3 s ÷ 3600 = 0.75 mAh/day`. Sleep adds `0.005 mA × 24 h = 0.12 mAh/day`, for **0.87 mAh/day** and about `8500 ÷ 0.87 = 9,770 days` if the radio were the only load — a theoretical ceiling.

Now add the 12 V probe. If a sensor draws 50 mA from 12 V for 1 s at every 20-minute sample, the 12 V load is `50 mA × 72 s ÷ 3600 = 1.0 mAh/day` at 12 V; at 3.3 V that is about `1.0 × 12 ÷ 3.3 = 3.6 mAh/day` plus boost loss. Total ≈ `4.5 mAh/day`, or `8500 ÷ 4.5 = 1,889 days` (about 5.2 years). That is why the manual’s “up to 5 years” is plausible only for a modest probe with a short warm-up; a 13 s warm-up or an LS model with poor sun changes the result completely.

#### Worked example 2 — link budget and what it does not tell you

The published radio figures are +22 dBm constant maximum output and a receiver sensitivity of `139 dBm`. The arithmetic link budget is therefore:

`22 dBm − (139 dBm) = 161 dB` where the sensitivity figure is treated as a negative number.

The radio is a low-power LoRaWAN transmitter with a +22 dBm / −139 dBm budget; the -LB pack is an 8500 mAh Li-SOCl₂ ER26500 + SPC1520 and the -LS is a 3000 mAh Li-ion cell with solar panel. Published drain is 5 µA sleep at 3.3 V, 125 mA at +20 dBm and 82 mA at +14 dBm; the 3.3 V, 5 V and 12 V rails can supply 5 V at 300 mA and 12 V at 100 mA, and the manual says an externally powered SDI-12 sensor adds about 300 µA. The “up to 5 years” claim has no test conditions — the sensor’s 12 V warm-up time usually dominates. Every antenna cable, connector, enclosure feedthrough and mismatched antenna adds loss. At 868 MHz the free-space path loss at 1 km is approximately `32.44 + 20 log10(868) + 20 log10(1) = 91.2 dB`; at 5 km it is about `91.2 + 20 log10(5) = 105.2 dB`. The remaining budget for building penetration, foliage, ground reflection and body absorption is therefore `161 − 105.2 = 55.8 dB` at 5 km in free space. That is a planning margin, not a range claim: at ground level the Fresnel zone, terrain and clutter usually dominate, and the receiver sensitivity is quoted as a best-case downlink figure rather than a guaranteed uplink threshold at every data rate.

The internal antenna sits at the top of the enclosure beside the gland; mount it with the antenna end clear of metal and do not bury the radio. Run the SDI-12 data line, ground and 12 V supply as a shielded twisted pair kept away from mains and pump cables, and leave the pressure-equalisation valve unobstructed. The manual does not state maximum cable length or bus loading: check the probe’s current and warm-up time, give each probe a different address before concurrent polling, and expose an LS panel to light after storage.

#### Worked example 3 — duty cycle and interval choice

In the EU868 band the 1 % sub-band duty-cycle limit is a legal constraint on the transmitter, not a battery-saving suggestion. A LoRaWAN packet's airtime rises with payload length and spreading factor; the network server chooses the data rate and the node's join/retry behaviour adds traffic. A conservative design keeps the periodic payload short and leaves margin for join attempts, downlinks and retries. If the site requires 5-minute updates, check the server's airtime budget and regional limit before committing; if it needs one reading per hour, the default interval already has plenty of margin and the extra battery life can go into probe stability instead.

For a sensor with a 20-minute default, 72 uplinks per day is three per hour. For a 60-minute setting it is 24 per day, a 67 % reduction in periodic uplinks. For a 5-minute setting it is 288 per day, four times the default. The payload length also matters: a 10-byte payload is not automatically twice as efficient as a 20-byte one because LoRaWAN preamble, header, MIC and receive-window timing are fixed. Measure the actual airtime in the network server before assuming a battery-life change.

The three supply rails are the main hidden load. `AT+3V3T=0` keeps 3V3 on by default, `AT+5VT=0` keeps 5 V off by default and `AT+12VT` is on for 1 s per sample on v1.2 (off on older firmware); use the shortest warm-up the probe’s manual allows. The §2.6.5 note says an externally powered SDI-12 sensor adds about **300 µA** to the converter’s average current, and the datalog adds flash writes but no extra radio traffic until a `31` poll. Choosing 60 minutes instead of 20 cuts the periodic frames from 72 to 24 per day. `AT+DATAUP=1` does not save airtime for the same total bytes; it only fits a long return into fewer airtime-limited frames.

### Acceptance testing and performance baseline

Acceptance is a short, repeatable test that proves the node, gateway, server registration, decoder and probe are all working at the installation. Run it at the bench and repeat it at the service location. A completed test sheet should be stored with the asset record.

| Check             | How to perform it                                                                  | Pass criterion                                                                    |
| ----------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Identity          | Compare the label DevEUI and AppKey with the network-server registration           | Exact match; no duplicate DevEUI in the application                               |
| Activation        | Follow the model-specific ACT gesture from the section above                       | Join Accept visible in gateway/server log; no repeated join storm                 |
| Uplink port       | Send one normal measurement                                                        | Payload arrives on FPort 2 with the expected length for the configured mode       |
| Decode            | Inspect raw hex and decoded fields in the server                                   | Battery, sensor, counter, status and flag fields agree with the manual's byte map |
| Reference reading | Compare one reading with an independent reference meter or known condition         | Difference is within the published accuracy plus the reference's uncertainty      |
| Interval          | Observe two scheduled uplinks or read the current TDC                              | Interval matches the configured value; no unexpected join retries                 |
| Downlink          | Queue one read-only request, then one harmless setting change                      | Reply/acknowledgement arrives after the next uplink; setting can be restored      |
| Datalog (if used) | Enable, wait for at least one record, poll one page and clear the test records     | Poll reply matches the stored field order; clearing does not disable the feature  |
| Alarm (if used)   | Briefly place the probe in a condition that crosses the threshold, then restore it | Alarm flag or uplink follows the documented behaviour; no stuck latch             |
| Battery           | Read the battery field or measure the cell under the recommended method            | Voltage is above the manual's service threshold and matches the pack chemistry    |
| Enclosure         | Inspect glands, cable entries, seal and probe insertion                            | No strain on the probe cable; all entries sealed; enclosure closed                |

A pass is not a guarantee of lifetime performance. Record the first RSSI/SNR and the first battery voltage as a baseline; a gradual rise in join attempts, a falling SNR or a battery voltage that drops faster than the chemistry predicts is an early warning. For a probe or sensor installed in soil, a tank, food, a duct or outdoors, record the insertion depth, mounting angle and surrounding medium as well, because a changed backfill or a loosened probe can look like a sensor fault.

### Maintenance and inspection

The maintenance interval depends on the environment. A clean indoor installation can be checked annually; a soil probe, outdoor enclosure, cold-room probe or dusty industrial duct needs a shorter cycle. The following schedule is a practical starting point for the Dragino SDI-12-LB/LS SDI-12 to LoRaWAN converter; the formal requirements are the site's own calibration and safety plan.

| Interval                  | Tasks                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 month after install     | Confirm join stability, interval, battery voltage, probe response and enclosure sealing; check for condensation or cable strain                               |
| 3–6 months                | Inspect the probe and cable for cuts, corrosion, biofouling or soil compaction; clean per the manual; check glands and desiccant where fitted                 |
| 6–12 months               | Compare the reading with a reference; review calibration drift against the published accuracy; check firmware and security updates                            |
| Battery service           | Replace only with the specified chemistry and size; note the date; verify polarity and gasket seating; dispose of the old cell in accordance with local rules |
| After any firmware change | Re-read configuration, confirm interval and alarm settings survived, and repeat the acceptance uplink                                                         |

Do not open the enclosure routinely in humid conditions. Open it in a dry place, avoid touching the sensor element or probe connector, and reseat the gasket before closing. For an LS solar model, clean the panel with water and a soft cloth and check that the panel is not shaded by new vegetation, dust or building works. Do not recharge, puncture or short the Li-SOCl₂ LB pack, and stay below its 130 mA continuous and 2 A one-second pulse limits. The LS Li-ion pack can latch off after storage: expose its solar panel to direct sunlight to wake it before declaring the unit dead (FAQ 7.5). Replace only with the specified ER26500 + SPC1520 pack or the Dragino 3000 mAh solar cell, keep polarity correct, reseat the gasket and route the probe cable downward. Do not open the enclosure in wet conditions, and do not apply more than the rated 30 V / 20 mA to the optional inputs.

### Deployment scenarios

#### Single soil probe on a 20-minute schedule

Wire the probe’s power to `+12V_OUT`, ground to GND and data to `SDI-12_DATA`, check its address with `AT+ADDRI=0`, then define `AT+COMMAND1=0M!,2,1,1` and a matching `AT+DATACUT1` for its reply. Set `AT+12VT=2000` if the probe needs a two-second warm-up and keep `AT+TDC` at 20 minutes.

**What to verify**: FPort 5 shows model `0x17` and the fitted band, FPort 100 answers the identification before periodic polling, every FPort 2 starts with battery + `01` and the cut bytes match the probe’s manual, and RSSI is comfortable at the installed height.

#### Three concurrent probes: soil moisture, salinity and weather

Use the manual’s §2.6.5 pattern: change the three probes from the common address 0 to 1, 2 and 3, set `AT+12VT=13000` for the longest stabilisation time, use concurrent `aC!` commands with `AT+COMMANDx` var3 = 2 for the first two, then `aD0!` commands to read each result. Set `AT+ALLDATAMOD=1` and clear conflicting `AT+DATACUTx` entries.

**What to verify**: the FPort 2 payload contains all three returns in command order, the F3/F2/F1 prefixes match the command number and length, no probe’s reply is truncated at 55 bytes, and the 13 s rail pulse does not droop another probe’s reading.

#### Tank level plus pulse counter on the extra inputs

Use `AT+EXT=1,1,1` to append 4-byte count, 2-byte 0–30 V and 2-byte 0–20 mA channels, `AT+SETCNT=100` to preset the counter, and enable the datalog (`SYNCMOD=1`, `PNACKMD=1`). Set `AT+INTMOD=3` for a rising-edge event on `GPIO_EXTI` and `AT+DATAUP=1` if the combined sample exceeds the DR limit.

**What to verify**: the extra bytes appear between `PAYVER` and the SDI-12 return, the count only changes on real pulses, the voltage/current readings track a reference meter, and the FPort 3 poll returns records covering a simulated network outage.

### Troubleshooting

The table below combines the common failures with the model-specific checks documented for Dragino SDI-12-LB/LS SDI-12 to LoRaWAN converter. Work from the top down: first prove the node is activated and the gateway sees RF, then prove the server keys and decoder, then inspect the probe or power source. Do not change several settings at once.

| Symptom                                      | Likely cause                                                                             | Fix                                                                                                                                                                                                   |
| -------------------------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FPort 100 shows `NULL`                       | Probe did not answer: wrong address, wiring, no 12 V or short warm-up                    | Check `aI!`, `SDI-12_DATA`/GND, `AT+12VT` and `AT+SDITIMING` against the probe manual                                                                                                                 |
| Empty payload, FPort 0                       | Return exceeds the data-rate maximum or DR is too low                                    | Set `AT+ADR=0`, `AT+DR=3`, or shorten with `AT+DATACUTx` (FAQ 7.4)                                                                                                                                    |
| FPort 2 has only `00 60 01`                  | No `AT+COMMANDx`/`AT+DATACUTx` configured, or the command failed validation              | Add the command and cut pair, or set `AT+ALLDATAMOD=1`; confirm the probe reply on FPort 100                                                                                                          |
| `AT+COMMANDx` change ignored                 | `AT+DATACUTx` outranks `AT+ALLDATAMOD=1`                                                 | Clear or rewrite the matching `AT+DATACUTx` with `AT+CMDEAR`, then re-poll                                                                                                                            |
| Two probes give mixed readings               | Both use address 0, or concurrent commands lack mode 2                                   | Change addresses with `aAb!`; use mode 2 and `AT+ALLDATAMOD=1`                                                                                                                                        |
| 12 V sensor fails in the field               | `AT+12VT` shorter than warm-up, or long/volted cable                                     | Set `AT+12VT` to the maximum warm-up (13 s in §2.6.5), use shielded twisted pair and check droop                                                                                                      |
| Datalog empty or 1970 timestamp              | Firmware below v1.3.0, `SYNCMOD`/`PNACKMD` off, or server rejects `DeviceTimeReq`        | Upgrade, enable `SYNCMOD=1`/`PNACKMD=1`, use TTN v3/ChirpStack/Loriot, widen `31`                                                                                                                     |
| Split payload never completes                | `AT+DATAUP=1` segment size set by DR/band; too many segments                             | Use `AT+DATAUP=0` with shorter `DATACUT`, or raise DR (max 15 segments / 1500 bytes)                                                                                                                  |
| LED dead on the solar model                  | Li-ion protection latched in storage                                                     | Expose the solar panel to direct sunlight, then press ACT (FAQ 7.5)                                                                                                                                   |
| Joins but no sensor data                     | Wrong band image, FPort filter or no SDI-12 command                                      | Flash the matching band image, check FPort 5, read FPort 100 and attach the sensor decoder                                                                                                            |
| Configuration lost after reboot              | Unsaved command, firmware mismatch or downlink outside a Class A window                  | Send a read-only command on the next uplink, re-apply and verify FPort 5                                                                                                                              |
| No uplink and no gateway traffic             | Node still in deep sleep, flat battery, wrong region or inverted/flat antenna            | Follow the exact activation gesture; measure the specified battery; confirm band and antenna connector; expose an LS panel to light                                                                   |
| Join Requests visible but no Join Accept     | DevEUI/AppEUI/AppKey typo, wrong LoRaWAN version, server region mismatch                 | Re-enter keys from the label; select LoRaWAN 1.0.3 OTAA; match the server cluster and frequency plan                                                                                                  |
| Joined, but no sensor payload                | Wrong FPort filter, decoder not attached, or device still in a configuration mode        | Allow the first scheduled uplink; check FPort 2; attach the product decoder; send `26 01` and read FPort 5: model `0x17`, firmware `0x0100` = v1.0.0, band, sub-band and battery (`0x0B45` = 2885 mV) |
| Payload decodes to zero or impossible values | Wrong byte order, wrong firmware variant, missing probe or wrong external-sensor mode    | Compare raw hex with the payload table; confirm firmware and `EXT`/`MOD` setting; check probe seating                                                                                                 |
| Battery reading falls quickly                | Short uplink interval, alarm polling, cold temperature, excessive joins or degraded cell | Restore the manual's default interval; review alarm mode; warm-test the cell; replace with the specified chemistry                                                                                    |
| Downlink never arrives                       | Server queued it outside a Class A window, wrong port or malformed payload               | Wait for the next uplink; confirm the port and command length; send one read-only command first                                                                                                       |
| Reading is plausible but drifts              | Probe contamination, wrong calibration medium, cable damage or sensor ageing             | Clean and recalibrate per the manual; use the specified buffer or medium; replace the probe if the reference check fails                                                                              |
| Configuration lost after reboot              | Command not saved, wrong downlink format, or firmware update reset defaults              | Re-read settings; re-send the documented command and verify the reply; re-apply calibration after firmware update                                                                                     |
| Water ingress or condensation                | Loose gland, damaged seal, probe cable entry or pressure-equalisation valve              | Dry the enclosure, replace the seal/desiccant, reseal the gland and re-test in a dry location                                                                                                         |
| Device will not respond to ACT               | Battery protection (LS), depleted battery, or button gesture not held long enough        | For LS, expose the solar panel and wait; otherwise replace the specified battery and repeat the documented gesture                                                                                    |

### References and validation

This page was written from the Dragino Documentation Center article **SDI-12-LB/LS** (https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/sdi-12-lb/), including its introduction, features, specification, working-mode and button sections, OTAA and payload sections, datalog, configuration/AT-command and downlink sections, power/battery material, FAQ, order information and packing information where present. It was cross-checked against the Dragino retailer rows in the 18 December 2026 comparison workbook. No Dragino SDI-12-LB/LS SDI-12 to LoRaWAN converter was powered, configured, calibrated or field-tested for this page; all operating values are quoted from the reviewed manual and all calculations are labelled worked examples.

Manual inconsistencies found during this review, listed so a commissioning check can cover them:

* §2.2 says to press the button for 5 seconds; §1.6 defines activation as **longer than 3 s** (1–3 s is only an uplink + BLE window).
* §2.2 contains “The Thermostat1 uses AppEUI instead of JoinEUI”, a sentence copied from a thermostat guide; SDI-12 uses JoinEUI on TTN v3.
* §2.1 says the default uplink interval is **20 minutes**, while §3.1’s `AT+TDC=?` example answers `30000 ms = 30 s`; read the value back.
* §2.9.2 says `AT+SYNCTDC` defaults to **10 days**, while §3.13’s `AT+SYNCTDC=?` says `12,1` (12 hours; unit 1 = hours, 0 = days).
* §1.3 writes “Max +22 dBm constant RF output vs.” (incomplete sentence) and names the range “Band 1 (HF): 862 \~ 1020 MHz”; §1.2 and §8 list only eight orderable bands, while the FPort 5 map defines fourteen codes (KZ865, RU864, AS923-1/-2/-3, MA869 included).
* §2.4.4 calls the interrupt input the “Internet Pin”, and its worked mask prints `0x8B49:0x8B&0x80=0x80`; the field is two bytes (`battery & flag`), so mask the **high byte** with `0x80` and keep the low 15 bits for voltage.
* §1.9 gives LB and LS mechanical drawings with dimensions, but §9 leaves every dimension and weight field blank and calls the box contents only “SDI-12-LB or SDI-12-LS\_SDI-12 to LoRaWAN Converter x 1”.
* §2.8 is a heading with a Dropbox link and **no change-log text**, so “since v1.3.0” and “since v1.3.2” commands cannot be tied to a released file name from the page.
* `AT+SDITIMING` is documented only as “get or set the time of SDI12 timing” with default `13,9`; the units and which of the two values is the pre/post-measure delay are not stated.

**Source review date: 25 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino hub](./) · [Dragino RS485 converter](dragino-rs485-lb-rs485-ln-lorawan-converter.md) · [Dragino LA66 module](dragino-la66-lorawan-module-shield-usb-adapter.md) · [Dragino TS01 tilt sensor](dragino-ts01-tilting-sensor.md) · [Dragino DS03A door sensor](dragino-ds03a-door-sensor.md) · [Dragino SN50v3 node](dragino-sn50v3-generic-sensor-node.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
