---
description: >-
  Dragino D20-CB, D20S-CB, D22-CB, D23-CB and D20-NB / D20S-NB / D22-NB / D23-NB
  guide: NB-IoT and LTE-M DS18B20 temperature sensor family, BG95-NGFF and
  BC660K-GL modems, band tables, order codes, reta
keywords:
  - Dragino D20-CB
  - D20-NB temperature sensor
  - D22-CB DS18B20
  - D23-CB three probe
  - D20-CB payload
  - D20-CB AT commands
  - D20-CB temperature alarm
  - D20-CB datasheet
  - D20-CB manual
  - D20-CB battery life
  - DS18B20 NB-IoT sensor
  - BG95-NGFF temperature sensor
  - BC660K-GL D20-NB
  - AT+TEMPALARM
  - AT+CLOCKLOG
  - AT+NOUD
  - D20-CB vs D20-LB
---

# Dragino D20-CB / D20-NB NB-IoT Temperature Sensor: DS18B20 Payload and Setup

{% hint style="info" %}
**The Dragino D20-CB, D20S-CB, D22-CB and D23-CB are the NB-IoT / LTE-M temperature sensors of the D2x family: one, two or three Dallas DS18B20 probes, an 8500 mAh Li-SOCl₂ pack and a Quectel BG95-NGFF modem. The D20-NB, D20S-NB, D22-NB and D23-NB are the NB-IoT-only builds on the BC660K-GL. None of them speaks LoRaWAN.** **Four conflicts matter: the -CB page prints "29 bytes" for the uplink but its own clock-log frame diagram totals 49 bytes because it adds IMSI, latitude, longitude and gps\_timestamp; the −409.5 °C "probe disconnected" value is said to be `0xFFFF` although the manual's own formula gives −0.1 for `0xFFFF` and −409.5 for `0xF001`; the -NB page uses downlink `0x0A` for both the temperature alarm (6 bytes) and clock logging (5 bytes); and the -NB page's "D20-CB" module statement does not match the -CB page's BG95-NGFF part number wording.** The LoRaWAN D20-LB/LS is a different radio and has its own OpenELAB guide.
{% endhint %}

### What the Dragino D2x-CB and D2x-NB are — and what they are not

The **Dragino D2x-CB** is "a NB-IoT/LTE-M Temperature Sensor for Internet of Things solution … D2x-CB has 1 \~ 3 temperature probes … convert the Temperature reading to upload the sensor data … via NB-IoT/CAT-M1 network" (§1.1). The sensing element is the **Dallas DS18B20** digital probe: "Range: -55 to +125°C, Accuracy ±0.5°C (max ±2.0 °C)" (§1.3). The **D2x-NB** is the same product on an NB-IoT-only modem, and both families share one enclosure, one 8500 mAh Li-SOCl₂ pack and one AT command set.

![Dragino D2x-CB NB-IoT and LTE-M temperature sensor with external DS18B20 probe](https://docs.dragino.com/assets/images/D2x-fb79d052d787b3796f539d5372365316.jpg)

_§1.1 product photograph: the sealed D2x body, external antenna port and potted DS18B20 temperature probe; the probe count is the only visible difference between D20, D22 and D23._

**Four model names, one board.** The `D2x` prefix covers four probe configurations (§1.9):

| Model      | Probes                                              | Cable           | Typical placement                              |
| ---------- | --------------------------------------------------- | --------------- | ---------------------------------------------- |
| **D20-x**  | 1 × DS18B20                                         | 2 m             | duct, pipe surface, cold room                  |
| **D20S-x** | 1 × DS18B20 "Suitable for bury in soil", TPE sheath | 2 m             | soil, road sub-base, compost                   |
| **D22-x**  | 2 × DS18B20                                         | 1.5 m per probe | two-point thermal survey, flow/return          |
| **D23-x**  | 3 × DS18B20                                         | 1.5 m per probe | three-phase cabinet, chiller skin temperatures |

![Dragino D20S-CB with soil-grade TPE DS18B20 probe](https://docs.dragino.com/assets/images/image-20250416094645-4-c145aaf1e672234e79d914c9fdc67013.png)

_D20S variant: the single DS18B20 is built into a TPE-sheathed probe intended for soil or road sub-base burial. Source: §1.9._

![Dragino D22-CB with two DS18B20 temperature probes](https://docs.dragino.com/assets/images/image-20250416094630-3-d4fe845d3926ea49c63de25afd047aaa.png)

_D22 variant: two labelled DS18B20 leads (White = C1, Red = C2) for two-point temperature monitoring. Source: §1.9._

![Dragino D23-CB with three DS18B20 temperature probes](https://docs.dragino.com/assets/images/image-20250416094613-2-88357a2a5eea9e8b47d54041d3ceab98.png)

_D23 variant: three DS18B20 leads (White = C1, Red = C2, Black = C3), the configuration used by the §2.2.1 JSON and §2.2.2 HEX samples. Source: §1.9._

The column suffixes then select the radio: **-CB** = NB-IoT **and** LTE-M on the BG95-NGFF with GNSS; **-NB** = NB-IoT only on the BC660K-GL with no GNSS. There is no LoRaWAN model in this family — the LoRaWAN D20 is the `D20-LB` / `D20-LS`, a separate product with a separate OpenELAB guide and a completely different payload (FPort, CayenneLPP/HEX payloads, `AT+TDC` in a LoRa AT set).

**What it is not.**

* **Not a LoRaWAN device.** No DevEUI, AppEUI, AppKey, OTAA/ABP, FPort, TTN or ChirpStack. `AT+DEUI` here is a device identifier in the cellular payload, not a LoRaWAN DevEUI.
* **Not a consumer-SIM product.** The general -CB/-CS manual requires "a NB-IoT or LTE-M SIM card from Service Provider (Not the same as the SIM card we use in mobile phone)". Ordinary phone data SIMs usually refuse to attach.
* **Not a thermocouple or PT100 logger.** The DS18B20 is a 1-Wire digital sensor fixed to the probe; there is no interchangeable probe type and no −200 °C range.
* **Not a logger you retrieve with a cable.** History is read over the air (clock logging, `AT+CDP`, datalog poll) — the enclosure is sealed for outdoor mounting and the USB/UART is for factory use.

**Compared with the S31-CB.** The D2x family adds **more probe points (up to three) and a wider probe range (−55…125 °C)** at the price of no humidity measurement; the SHT31-based S31-CB stops at 125 °C too but also reads RH. If you need "temperature plus humidity in one body", read the [S31-CB guide](dragino-s31-cb-nb-iot-temperature-humidity.md); if you need "three probes on 1.5 m leads", this is the family.

### Order codes, variants and what ships in the box

§7 prints the order patterns:

* **CB (NB-IoT + LTE-M + GNSS):** `D20-CB-XX` / `D20S-CB` (the page adds "designed for used in Soil or Road") / `D22-CB-XX` / `D23-CB-XX`.
* **NB (NB-IoT only):** `D20-NB-XX` / `D20S-NB` / `D22-NB-XX` / `D23-NB-XX`.

`XX` is the **bundle**, not a band: **`GE`** = "General version (Exclude SIM card)", **`1T`** = "with 1NCE\* 10 years 500MB SIM card and Pre-configure to ThingsEye server". A `-1T` unit arrives already pointed at ThingsEye; a `-GE` unit needs the AT steps in the commissioning section.

**Packing list (§8).** One D2x-CB (or -NB) sensor and **one external antenna**. §8's dimension and weight lines are printed as empty placeholders ("Device Size: cm", "Device Weight: g"), so Dragino publishes no mechanical envelope, weight or IP rating for this family. Plan the enclosure/mounting bracket from the drawing in §1.8 and ask the distributor if your installation needs a certified figure.

**Which probe goes with which model.** Only the four model codes above exist; there is no "2-probe D20" and no field conversion. If you need three points buy D23, if you need only two buy D22 — the third channel on a D23 reads `0xFFFF` / `0xF001` when nothing is connected and `-409.5 °C` in the decoders (see the conflicts below: the sentinel value is not self-consistent in the manual).

**Workbook-versus-manual gaps (18 December 2026).** The December retailer comparison lists `D20-CB-GE`, `D20-CB-1T`, `D20-NB-GE`, `D20S-CB-GE`, `D20S-NB-GE`, `D22-CB-GE` and `D22-CB-1T`. It lists **no D23-CB, D23-NB, D22-NB or D20S-1T**. Absence from the workbook is a retail-listing gap, not a statement that the model does not exist — Dragino's order-info block names all eight.

### Official specifications: DS18B20 probes, BG95-NGFF / BC660K-GL modems and the 8500 mAh pack

Everything in this table is copied from §1.2 and §1.3 of the two product pages; where the two pages differ, both values are shown.

| Item                  | D2x-CB                                                                       | D2x-NB                 |
| --------------------- | ---------------------------------------------------------------------------- | ---------------------- |
| Sensor                | Dallas DS18B20, −55…125 °C, ±0.5 °C typ., ±2.0 °C max                        | same                   |
| Probe count           | 1–3 external                                                                 | 1–3 external           |
| Modem                 | Quectel **BG95-NGFF**                                                        | **BC660K-GL**          |
| Radio                 | NB-IoT (Cat NB2) **and** LTE-M (Cat M1)                                      | NB-IoT only            |
| GNSS                  | "GNSS for Location Report" in §1.2                                           | not listed             |
| Supply voltage        | 2.6 – 3.6 V                                                                  | 2.5 – 3.6 V            |
| Operating temperature | −40 … 85 °C                                                                  | −40 … 85 °C            |
| Sleep (STOP) current  | 10 µA @ 3.3 V                                                                | 10 µA @ 3.3 V          |
| Max transmit current  | 350 mA @ 3.3 V                                                               | 350 mA @ 3.3 V         |
| Battery               | Li/SOCl₂ **8500 mAh**, "<1 %/Year @ 25 °C", 130 mA continuous, 2 A boost 1 s | same                   |
| Battery pack          | ER26500 + SPC1520 (§4)                                                       | ER26500 + SPC1520 (§4) |
| Protocols             | CoAP, UDP, MQTT, MQTTS, TCP                                                  | same                   |
| Configuration         | BLE v5.1 and UART; OTA over BLE                                              | same                   |

**Band tables as printed.**

* **-CB, NB-IoT (§1.2):** B1, B2, B3, B4, B5, B8, B12, B13, B18, B19, B20, B25, B28, B66, B71, B85.
* **-CB, LTE-M (§1.2):** B1, B2, B3, B4, B5, B8, B12, B13, B18, B19, B20, B25, B26, B27, B28, B66, B85.
* **-CB, NB-IoT (§1.3 table, longer):** B1, B2, B3, B4, B5, B8, B12, B13, **B17**, B18, B19, B20, B25, B28, B66, **B70**, B85.
* **-NB (§1.2 and §1.3 agree):** B1, B2, B3, B4, B5, B8, B12, B13, B17, B18, B19, B20, B25, B28, B66, B70, B85.

Note that the §1.2 feature line for the -CB lists **B71 but not B17/B70**, while the §1.3 table lists **B17/B70 but not B71**; the -NB page lists B17/B70 and no B71. Treat the §1.3 table as the marketing-reference band set and confirm the firmware band mask with `AT+QCFG="band"` / `AT+QENG="servingcell"` on a real unit if you depend on B17, B70 or B71.

**What Dragino does not publish.** No IP rating, no dimensions or weight (the §8 fields are blank), no ATEX/CE certificate text on the page, no battery-life chart for this model, and no current-profile table. The only electrical figures are the STOP/transmit currents and the battery specification above.

### Retailer listings versus the official documentation (18 December 2026)

The prices below are the 18 December 2026 retailer comparison workbook rows for this family, reproduced without currency conversion. Antratek shows the gross price including VAT next to the net price; EXP-Tech shows the net price only.

| SKU          | Antratek incl. VAT | Antratek excl. VAT | EXP-Tech excl. VAT | IoT-Shop |
| ------------ | ------------------ | ------------------ | ------------------ | -------- |
| `D20-CB-GE`  | €80.86             | €67.95             | —                  | —        |
| `D20-CB-1T`  | €104.66            | €87.95             | —                  | —        |
| `D20-NB-GE`  | €68.96             | €57.95             | €45.70             | —        |
| `D20S-CB-GE` | €86.81             | €72.95             | —                  | —        |
| `D20S-NB-GE` | €74.91             | €62.95             | —                  | —        |
| `D22-CB-GE`  | €86.81             | €72.95             | —                  | —        |
| `D22-CB-1T`  | €110.61            | €92.95             | —                  | —        |

**Reading the table.** No portal in the workbook carries a D23-CB, a D23-NB, a D22-NB or a "S"-less D20S suffix — those four manual part numbers had no retailer row on 18 December 2026. The `-1T` uplift (1NCE SIM plus ThingsEye pre-configuration) is about **€20–24 net** over the `-GE` part in these rows, which is roughly the cost of the bundled 10-year SIM; if you already run a SIM estate, the `-GE` SKU plus your own SIM is the cheaper path.

**Retailer wording to ignore.** The workbook's prose calls the D20-CB an "Outdoor Temperature Sensor" and the D20S-CB a "Waterproof Temperature Sensor". Dragino's own page makes the distinction by probe construction (TPE cable for burial on the S model) and publishes **no IP rating** for the body. The body is the same enclosure in every row; do not buy the D20S thinking it is a different, sealed enclosure for permanent submersion, and do not read "waterproof" as an IP68 claim.

### Hardware: the ACT button, LEDs, BLE, JP2, SW1 and the SIM holder

**Button and LED behaviour (§1.6).** The single ACT button does three jobs:

| Action          | Result                                                                                                                                                                                                |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Press **1–3 s** | Sends an uplink if the unit is already attached. Blue LED blinks once. BLE is active for configuration.                                                                                               |
| Press **>3 s**  | "Active Device": green LED fast-blinks 5 times, the unit enters OTA mode for 12 seconds, then attaches. Blue LED blinks once at power-on; when a signal is found the blue LED is solid for 3 seconds. |
| Press **5×**    | Deactivate: red LED solid for 5 seconds → Deep Sleep Mode.                                                                                                                                            |

§1.6's note: "When the device is executing a program, the buttons may become invalid. It is best to press the buttons after the device has completed the program execution." Press once, wait for the LED finish, then press again.

![D2x-CB ACT button, LED states and BLE activation timing](https://docs.dragino.com/assets/images/image-20250416094301-1-8125e2d6b78784cd3ed64acf5e87d363.jpeg)

_§1.6: a 1–3 s press sends an uplink and opens the BLE configuration window, a >3 s press activates the device and OTA window, and five presses force deep sleep._

![D2x-CB JP2 power jumper, SW1 ISP/Flash boot switch and nano-SIM insertion direction](https://docs.dragino.com/assets/images/image-20240716143323-1-f20d3cce3408046bd3c4b7a1caa4e405.png)

_§1.8: JP2 powers the board, SW1 selects ISP (firmware upgrade) or Flash (normal operation) and the nano-SIM slides into the holder only with the unit powered off._

**BLE (§1.7).** BLE v5.1 is used for configuration and OTA. It is enabled only (a) on a button-triggered uplink, (b) on activation, or (c) at power-on/reset, and after 60 seconds with no connection the module is shut down to save power. Use the Dragino BLE app (or a BLE-to-UART bridge) to reach the AT console; the serial access password is printed on the box label as `AT+PIN= xxxxxx` (§3.2).

**Jumper, boot switch, reset (§1.8).**

* **JP2** — "Power on Device when put this jumper." Remove it before inserting the SIM.
* **SW1 / BOOT** — `ISP` is the firmware-upgrade mode (no signal, LEDs dead, firmware idle); `Flash` is normal working mode with console output. **A unit left in ISP boots silently: no uplink, no attach.** Check SW1 before declaring a dead module.
* **Reset button** — reboots the device (the AT equivalent is `ATZ`; the downlink is `0x04 FF`).
* **SIM holder** — nano-SIM, direction shown in §1.8.4.

Once the unit is awake the BLE console prints the AT banner and the same commands described in the AT reference section below work over BLE or UART.

### Commissioning step by step: SIM, APN, RAT and first attach

The attach sequence is common to the Dragino -CB/-CS platform and is documented in the shared general-configuration manual. The D2x-specific commands are in §3 of each product page.

#### Step 1 — Power off, fit the SIM, power on

Remove **JP2**, slide a nano-SIM into the holder, refit JP2. The general manual's order is power off → insert SIM → power on; skipping the power cycle is the most common cause of "SIM not seen".

#### Step 2 — Prove the SIM is readable

Connect over BLE (ACT 1–3 s) or UART, enter the PIN, and check that an **IMSI** is printed by `AT+CFG` and appears in the payload. A blank IMSI is a seating or orientation problem; the common manual has a whole page on "How to insert SIM card".

#### Step 3 — Set the APN

```
AT+APN=iot.1nce.net        // 1NCE (the -1T default)
AT+APN=ctnb                // China Telecom example from the common manual
```

Use the APN your SIM vendor issued. A wrong APN produces an attach attempt that never completes and a payload that never arrives; there is no error message.

#### Step 4 — Choose the radio access technology

`AT+IOTMOD` (§3.18): **0 = eMTC (LTE-M), 1 = NB-IoT, 2 = eMTC and NB-IoT**. An -NB unit is NB-IoT only regardless. Searching both RATs roughly doubles the scan time; on a site with one good RAT, set it explicitly.

#### Step 5 — Give the attach enough time

Default search window is 5 minutes; `AT+CSQTIME=10` extends it to 10 minutes (§3.15; downlink `13 0A`). Extend before you conclude the site has no coverage.

#### Step 6 — Lock the band (optional)

The common -CB/-CS manual's band-lock example is:

```
AT+COPS=1,2,"50501",8
AT+QCFG="band",0,0x8000000,0x8000000,1
AT+QENG="servingcell"
```

Band locking is done with the modem powered up via `AT+QSW` (§3.21). `AT+QENG="servingcell"` shows the band, EARFCN and RSRP actually in use. Remember the manual's warning that the NB module burns power while awake — power it down again when you have finished.

#### Step 7 — Point the unit at your server

`AT+PRO` (§2.2): **1 = CoAP, 2 = UDP, 3 = MQTT, 4 = TCP**, with the second argument selecting the payload: **0 = HEX, 5 = JSON**. Then `AT+SERVADDR` for the host/port, and for MQTT `AT+CLIENT`, `AT+UNAME`, `AT+PWD`, `AT+PUBTOPIC`, `AT+SUBTOPIC`, `AT+MQOS`. CoAP endpoints use `AT+URI1=11,"i"` and `AT+URI2=11,"<endpoint>"` (§3.20). TLS is `AT+TLSMOD=1,0` (no auth), `1,1` (server auth) or `1,2` (mutual) (§3.11).

#### Step 8 — Send a test uplink

Press ACT for 1–3 s. `AT+LDATA` prints the last uploaded frame; `AT+GETLOG` prints the uplink log (§3.23); `AT+GETSENSORVALUE` returns the live probe reading.

#### Step 9 — Set the production interval

`AT+TDC` is in seconds, default **7200 s (2 h)**. The downlink equivalent is `0x01` + 3 bytes: `01 00 A8 C0` = 43200 s = 12 h (§3.4). Then set the alarm thresholds (next sections) and leave the unit alone.

### Uplink protocols, payload types and the JSON (Type 5) body

§2.2 lists four payload encodings, chosen as the second argument of `AT+PRO`:

* **Type 5 — General JSON** (human-readable, self-describing, \~2× the airtime of HEX)
* **Type 0 — HEX** (compact binary; the format in §2.2.2 and §2.3)
* **Type 1 — ThingSpeak** (field mapping for ThingSpeak, §2.2.4)
* **Type 3 — ThingsBoard** (JSON shaped for ThingsBoard's telemetry ingest, §2.2.3)

```
AT+PRO=1,0   // CoAP + HEX        AT+PRO=1,5   // CoAP + JSON
AT+PRO=2,0   // UDP  + HEX        AT+PRO=2,5   // UDP  + JSON
AT+PRO=3,0   // MQTT + HEX        AT+PRO=3,5   // MQTT + JSON
AT+PRO=4,0   // TCP  + HEX        AT+PRO=4,5   // TCP  + JSON
```

**The Type 5 JSON body**, as published in §2.2.1 for a D23-CB (reflowed here for readability):

```json
{
  "IMEI": "868508065628110",
  "IMSI": "460240210507481",
  "Model": "D23-CB",
  "temperature1": 28.1, "temperature2": 28.7, "temperature3": 28.5,
  "interrupt": 0, "interrupt_level": 0,
  "battery": 3.15, "signal": 23,
  "time": "2024-12-09T08:02:48Z",
  "latitude": 0.000000, "longitude": 0.000000,
  "gps_time": "1970-01-01T00:00:00Z",
  "1": [204.8, 1.0, 0.4, "2024-12-09T07:47:05Z"],
  "2": [204.8, 1.0, 0.4, "2024-12-09T07:32:05Z"],
  "3": [23.3, 54.2, 0.4, "2024-12-09T06:09:17Z"],
  "4": [23.1, 53.9, 0.4, "2024-12-09T05:54:17Z"],
  "5": [22.5, 54.8, 0.4, "2024-12-09T05:39:17Z"],
  "6": [21.6, 55.2, 1.3, "2024-12-09T05:24:17Z"],
  "7": [21.8, 55.1, 1.3, "2024-12-09T05:09:17Z"],
  "8": [21.7, 55.4, 1.3, "2024-12-09T04:54:17Z"]
}
```

Dragino's own note on the body: "Temperature1, Temperature2, Temperature3, Interrupt, Interrupt\_level, Battery, Signal, Latitude, Longitude & GPS\_time are the value at uplink time. Json entry 1~~8 are the last 1~~8 sampling data as specified by `AT+CLOCKLOG=1,65535,15,8`. Each entry includes, from left to right: Temperature1, Temperature2, Temperature3, Sampling time."

**Decode notes for the JSON body.** `battery` is in **volts** (3.15 V), whereas the HEX `BAT` field is in **millivolts** (0x0C92 = 3218). `signal` is the raw CSQ-style index (23 means −111 + 2×(23−1) ≈ −67 dBm; 99 means "not known"). `latitude` and `longitude` are zeros and `gps_time` is the epoch until a GNSS fix happens. The numbered entries are **arrays, not objects**, and the keys are the decimal strings `"1"`…`"8"`: they are not valid positional JSON for strict schema validators, so parse them as a map of string → array. The sample's cached values (204.8, 1.0, 0.4) are not physical temperatures — 204.8 is the `0x0800` invalid marker — so treat the `"1"`–`"8"` block in the vendor sample as a formatting illustration rather than a measurement record.

**Which type to choose.** MQTT to a modern broker: Type 5 for the first integration week, then Type 0 to cut the payload from roughly 700 bytes to 29–129 bytes if the SIM data plan or the battery matters. UDP/CoAP: Type 0 (CoAP with a JSON body is legal but wasteful). ThingSpeak or ThingsBoard: use the dedicated Type 1 / Type 3 shapes rather than trying to map Type 5.

### The HEX frame (Type 0) field by field

§2.3 introduces the frame as "Uplink payload includes in total 29 bytes", then reproduces the field order. The columns of the table are:

| Bytes | Field             | Meaning                                                           |
| ----- | ----------------- | ----------------------------------------------------------------- |
| 8     | `f+IMEI`          | BCD IMEI prefixed with `0xF`; e.g. `f868508065628110`             |
| 2     | `Ver`             | high byte = model, low byte = firmware; **0x49** = D2x-CB         |
| 2     | `BAT`             | battery in mV, e.g. 0x0C92 = 3218 mV                              |
| 1     | `Signal`          | 0…31 (0 = −113 dBm or less, 31 = −51 dBm or better), 99 = unknown |
| 1     | `Mod`             | modem/RAT status byte as printed                                  |
| 2     | `ADC`             | ADC reading in mV (0x0000 with a \~50 mV error floor)             |
| 1     | `PA4_level`       | level of the PA4 pin, 0 = low, 1 = high                           |
| 1     | `Interrupt`       | bit 0 set → this frame was triggered by the interrupt input       |
| 1     | `Interrupt_level` | 0 = falling edge, 1 = rising edge                                 |
| 2     | `Temp1 (PC13)`    | DS18B20 #1, signed, ÷10                                           |
| 2     | `Temp2 (PB9)`     | DS18B20 #2, signed, ÷10                                           |
| 2     | `Temp3 (PB8)`     | DS18B20 #3, signed, ÷10                                           |
| 4     | `Timestamp`       | Unix seconds                                                      |

That table adds up to **29 bytes**. But §2.2.2's frame diagram ("HEX Format for D2X-CB (AT+NOUD8) (AT+CLOCKLOG=1,65535,15,8)") shows a different, longer live block: `f+IMEI` (8) + `f+IMSI` (8) + `Version` (2) + `BAT` (2) + `Signal` (1) + `Mod` (1) + `ADC` (2) + `PA4_level` (1) + `Interrupt` (1) + `Interrupt_level` (1) + `Temp1` (2) + `Temp2` (2) + `Temp3` (2) + `Timestamp` (4) + `latitude` (4) + `longitude` (4) + `gps_timestamp` (4) = **49 bytes**, followed by **8 × 10-byte records** of `ds18b20` (2) + `ds18b20(2)` (2) + `ds18b20(3)` (2) + `timestamp` (4).

![Dragino D2x-CB HEX frame diagram with live values and eight clock-log records](https://docs.dragino.com/assets/images/image-20241226095653-1-e9479d4006ed5ab8b4e382da15f2e604.png)

_§2.2.2: the published `AT+NOUD8` / `AT+CLOCKLOG=1,65535,15,8` frame. The live block totals 49 bytes and each of the eight cached records adds 10 bytes, which is why the 29-byte §2.3 summary cannot describe the complete frame._

**Reconciling the two.** Read the §2.3 table as the _minimum_ frame and the §2.2.2 diagram as the _clock-logging_ frame that the firmware actually sends once `AT+CLOCKLOG` is enabled (which is the shipped multi-sampling mode). A robust decoder therefore has to **look at the length**: 29 bytes = short frame; 49 bytes = live block only; 49 + 10n = live block plus n records. The JSON body in §2.2.1 confirms IMSI, latitude, longitude and gps\_time are transmitted, so the 29-byte table cannot be the whole story.

**The probe colour map (§2.3).** D20: Red ↔ C1. D22: White ↔ C1, Red ↔ C2. D23: White ↔ C1, Red ↔ C2, Black ↔ C3. In the JSON and in the HEX field order, `Temp1`/`temperature1` is C1 (the White lead on D22/D23), so a "temperature1" that tracks the white probe is correct, not a wiring fault.

**Worked check of the §2.2.2 example.** The published frame opens `f868508065628110 f460240210507481 496e 0c92 18 01 0000 00 00 00 011c 0127 0120 6756a565 00000000 00000000 00000000`:

* `0x496e` → model 0x49 (D2x-CB), firmware 0x6e = 110 → v1.1.0.
* `0x0c92` → 3218 mV. `0x18` → signal 24. `0x01` → Mod 1.
* `0x011c` = 284 → **28.4 °C**; `0x0127` = 295 → **29.5 °C**; `0x0120` = 288 → **28.8 °C**.
* `0x6756a565` = 1 733 731 685 → **2024-12-09 08:08:05 UTC** — the same minute as the JSON sample's `time`, which is the cross-check that both samples describe the same uplink.
* latitude/longitude/gps\_timestamp all zero → no fix yet.
* First record: `0800 000a 0004 6756a079` → 204.8 (invalid), 1.0, 0.4, timestamp 1 733 730 425 = 2024-12-09 07:47:05 UTC — the same timestamp as JSON entry `"1"`.

**Absolute-temperature decoding.** The temperature fields are 16-bit two's complement in tenths:

* `0x0105`: high bit clear → 261 ÷ 10 = **26.1 °C**.
* `0xFF3F`: high bit set → (65343 − 65536) ÷ 10 = **−19.3 °C**.
* `0xF001`: (61441 − 65536) ÷ 10 = **−409.5 °C** — the "no probe / no data" marker used in cached records.
* `0xFFFF`: by the same formula −0.1 °C, **not** −409.5 as §2.3 states — see conflict 2 below. Treat both `0xF001` and `0xFFFF` as invalid, and prefer `0xF001` as the cached-data marker.

### Worked decoding examples

These examples use the published rules and the published sample bytes; every division is shown so you can reproduce it in a spreadsheet or decoder.

#### Example 1 — live temperatures from the §2.2.2 frame

`011c 0127 0120` → 0x011C = 284 → **28.4 °C**; 0x0127 = 295 → **29.5 °C**; 0x0120 = 288 → **28.8 °C**. None has the high bit set, so all three are positive.

#### Example 2 — a negative temperature

`FF3F` → high bit set → 0xFF3F = 65343 → (65343 − 65536) = −193 → **−19.3 °C**.

#### Example 3 — disconnected probe

`F001` → (61441 − 65536) = −4095 → **−409.5 °C** → report `null`, not a number. `FFFF` → −0.1 °C by the formula, which is why it must be caught by the sentinel test, not by arithmetic.

#### Example 4 — battery and signal

`0c92` → 3218 mV = **3.218 V** (about 76 % of a fresh 3.6 V-class Li-SOCl₂ reading; the manual's own example is `0x0cea` = 3306 mV). `18` → **24** → roughly −67 dBm by the 3GPP table (0 = ≤ −113 dBm, 31 = ≥ −51 dBm, step 2 dBm).

#### Example 5 — a clock-log record

`0800 000a 0004 6756a079` → 204.8 (invalid → `null`), 1.0 °C, 0.4 °C, timestamp 1 733 730 425 → **2024-12-09 07:47:05 UTC**. A plausible field record reads `0082 0084 0081 6756a079` → 13.0 °C, 13.2 °C, 12.9 °C at the same timestamp.

#### Example 6 — the interrupt flag

If the `Interrupt` byte is `01`, the frame was caused by the external input, not by TDC. `bit0 = 1` is the manual's test (`byte[0] & 0x01`); `Interrupt_level` says whether the edge that woke the unit was falling (0) or rising (1).

#### Example 7 — a full decoder skeleton (Python)

```python
import struct, datetime

def dec(payload: bytes):
    n = len(payload)
    out = {'raw_len': n, 'imei': payload[0:8].hex().lstrip('0f')[:15]}
    if n >= 49:                       # clock-log frame from §2.2.2
        out['imsi'] = payload[8:16].hex()[1:]
        ver, bat, sig, mod, adc = struct.unpack('>HBB BH'.replace(' ', ''), payload[16:24])
        ...
    else:                             # 29-byte short frame from §2.3
        ...
    # temps are big-endian signed sixteenths held as tenths:
    t = (struct.unpack('>h', payload[off:off+2])[0]) / 10.0
    if t == -409.5 or t == -0.1: t = None
    return out
```

The point of the skeleton is the length switch and the sentinel test; the exact offsets depend on which frame you received.

### AT command reference

The full command list is in §3.3 of both pages. The console is reached over BLE (recommended) or UART; `AT+<CMD>?` gives help, `AT+<CMD>=?` reads, `AT+<CMD>=<value>` sets. The login slogan is the `AT+PIN` printed on the box (§3.2).

| Group          | Commands                                                                                        | Notes                                                                         |
| -------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| General        | `AT`, `AT?`, `ATZ`, `AT+MODEL`, `AT+CFG`, `AT+CFGMOD`, `AT+FDR`, `AT+FDR1`, `AT+PWORD`          | `AT+CFG` dumps all settings; `ATZ` reboots the MCU; `AT+FDR1` keeps passwords |
| Network        | `AT+APN`, `AT+PRO`, `AT+SERVADDR`, `AT+IOTMOD`, `AT+CSQTIME`, `AT+QSW`, `AT+QBAND`, `AT+IPTYPE` | 0 eMTC / 1 NB-IoT / 2 both; `AT+QSW` powers the modem                         |
| Timing         | `AT+TDC`, `AT+RXDL`, `AT+5VT`, `AT+CLOCKLOG`, `AT+TR`, `AT+NOUD` (NB), `AT+POWER_SAVE` (NB)     | TDC in seconds, default 7200; TR/NOUD are the multi-sampling pair             |
| I/O and alarms | `AT+INTMOD`, `AT+EXT`, `AT+TEMPALARM1/2/3`, `AT+GETSENSORVALUE`                                 | alarm thresholds per probe; `AT+EXT` count mode                               |
| GNSS (-CB)     | `AT+GPS`, `AT+GTDC`, `AT+GNSST`                                                                 | GPS on/off, fix interval in hours, extended GNSS-on time                      |
| MQTT           | `AT+CLIENT`, `AT+UNAME`, `AT+PWD`, `AT+PUBTOPIC`, `AT+SUBTOPIC`, `AT+MQOS`, `AT+TLSMOD`         | QoS 0–2; TLS 0,0 / 1,0 / 1,1 / 1,2                                            |
| CoAP           | `AT+URI1` … `AT+URI8`                                                                           | `AT+URI1=11,"i"` then the endpoint URI                                        |
| DNS and data   | `AT+DNSCFG`, `AT+GDNS`, `AT+BKDNS`, `AT+LDATA`, `AT+CDP`, `AT+GETLOG`                           | `AT+LDATA` = last uplink; `AT+CDP` = cached records (max 32)                  |
| Downlink debug | `AT+DOWNTE=0,1`                                                                                 | since firmware v1.1.0; no downlink equivalent                                 |

**Five commands worth knowing by heart.**

1. `AT+CFG` — prints the whole configuration. Read it before changing anything: the `-1T` bundle is pre-pointed at ThingsEye and a reset `AT+FDR` wipes that.
2. `AT+TDC=7200` — the default 2-hour uplink interval; shorten during commissioning and restore it.
3. `AT+GETSENSORVALUE` — the live DS18B20 reading, without waiting for an uplink.
4. `AT+LDATA` — the exact bytes of the last uplink, for decoder debugging.
5. `AT+QSW` — powers the BG95/BC660K modem on and off manually; use it before any modem AT command, and switch it off afterwards.

**The `AT+QBAND` caveat.** Both D2x pages print `AT+QBAND` in the command table, which is the BC660K-style band command, while the shared -CB/-CS manual uses the Quectel `AT+QCFG="band"` for BG95-equipped units. On a -CB part, try `AT+QCFG="band"` first and verify with `AT+QENG="servingcell"`; on a -NB part `AT+QBAND` is the native form.

### Downlink commands: the 0x01–0x14 map

Downlinks are sent as hex bytes to the same CoAP/UDP/MQTT/TCP topic the device publishes on. Every command is "code + fixed number of bytes", so a truncated downlink is ignored.

| Code   | Bytes after code | Command                                              | Example                                  |
| ------ | ---------------- | ---------------------------------------------------- | ---------------------------------------- |
| `0x01` | 3                | `AT+TDC` interval (s)                                | `01 00 A8 C0` → 43200 s = 12 h           |
| `0x03` | 3                | `AT+RXDL` receive window (ms)                        | `03 00 03 E8` → 1000 ms                  |
| `0x04` | 0                | reset MCU                                            | `04 FF`                                  |
| `0x05` | 3                | `AT+5VT` 5 V output hold (ms)                        | `05 00 07 D0` → 2000 ms                  |
| `0x06` | 3                | `AT+INTMOD` interrupt mode                           | `06 00 00 01` → both edges               |
| `0x07` | 1                | `AT+MQOS`                                            | `07 01` → QoS 1                          |
| `0x08` | 5                | `AT+CLOCKLOG=a,b,c,d` (-CB)                          | `08 01 FF FF 0F 08` → 1,65535,15,8       |
| `0x09` | 2                | `AT+TLSMOD`                                          | `09 01 02` → TLS, mutual auth            |
| `0x0A` | 6                | temperature alarm, 3 probes × (min,max)              | `0A F6 1E 14 14 00 23`                   |
| `0x10` | 2                | `AT+GNSST` GNSS warm-up (s)                          | `10 00 1E` → 30 s                        |
| `0x11` | 1                | `AT+GPS` on/off                                      | `11 01` → on                             |
| `0x12` | 3                | `AT+GTDC` fix interval (h)                           | `12 00 00 18` → 24 h                     |
| `0x13` | 1                | `AT+CSQTIME` attach window (min)                     | `13 0A` → 10 min                         |
| `0x14` | 3                | `AT+POWER_SAVE=a,bb,cc` (-NB, v1.3.4+)               | `14 00 08 10` → transmit 08:00–16:00 UTC |
| `0x31` | 8                | datalog poll: start and end Unix time (-NB, v1.3.4+) | `31 6888 41A0 6888 4380`                 |

**The alarm downlink in detail (`0x0A`, 6 bytes).** Byte order is probe 1 min, probe 1 max, probe 2 min, probe 2 max, probe 3 min, probe 3 max. Negative limits are encoded as **256 + x**: −10 °C → 246 = `0xF6`; −25 °C → 231 = `0xE7`. The manual's worked example:

```
AT+TEMPALARM1=-10,30     // alarm when < -10 or > 30
AT+TEMPALARM2=20,20      // disabled (min = max)
AT+TEMPALARM3=0,35       // alarm when > 35
→ downlink  0A F6 1E 14 14 00 23
```

**Conflict on the -NB page: `0x0A` is used twice.** §2.6 of the -NB page defines `0x0A` as the 6-byte temperature-alarm command (as above); §2.8 of the same page defines `0x0A` as the 5-byte clock-log command (`0A 01 FF FF 0F 08` = `AT+CLOCKLOG=1,65535,15,8`). The byte count distinguishes them (5 vs 6 bytes after the code), and on the -CB page clock logging is `0x08` while `0x0A` is only the alarm. If you drive -NB devices from a script, send the length you intend and check the reply; do not assume `0x0A` is unambiguous across firmware.

**Downlink transport notes.** Over MQTT the downlink must arrive on the subscribed topic (`AT+SUBTOPIC`); over CoAP the device observes its endpoint; over UDP/TCP the server replies to the socket the uplink came from. The device has to be awake: downlinks queued while it sleeps are delivered on the next `AT+RXDL` window after an uplink. `AT+DOWNTE=0,1` prints the raw downlink at the console while you are debugging.

### Temperature alarms, the interrupt input and clock logging

**Temperature alarm (§3.16).** Each probe has an independent window set with `AT+TEMPALARM1/2/3 index=min,max` where index 1 = Red (C1), 2 = White (C2), 3 = Black (C3). The rules as printed:

* `min = max` → alarm **disabled**;
* `min = 0`, `max ≠ 0` → alarm when **above** max;
* `min ≠ 0`, `max = 0` → alarm when **below** min;
* both non-zero → alarm on **either** side.

When a reading crosses a threshold the unit sends an **alarm uplink immediately**, in addition to the periodic TDC uplink, and the TDC schedule is not shifted. This is the feature that makes the D20 usable for cold-chain and cold-room limits: you do not have to wait up to two hours for the next scheduled frame.

**The interrupt input (§3.8).** PB15 (changed to **PA8 from firmware v1.3.3 on the -CB**, and **v1.1.2 on the -NB**) can trigger an uplink on an edge: `AT+INTMOD=0` off, `1` rising **and** falling, `2` falling, `3` rising. The uplink then carries `Interrupt = 1` and the level that caused it. The pin has a 5 V-tolerant input arrangement and the `AT+5VT` command can hold the +5 V rail for a period for an external sensor; `AT+EXT` maintains a pulse count. This turns the D20 into a door-contact or relay-change reporter without extra hardware — the temperature reading rides along in the same frame.

**Clock logging (§3.10, `AT+CLOCKLOG=a,b,c,d`).** The point of clock logging is to sample several times between uplinks and send the history in one frame:

| Parameter | Meaning                     | Range                                                           |
| --------- | --------------------------- | --------------------------------------------------------------- |
| `a`       | 0 = disable, 1 = enable     | —                                                               |
| `b`       | first sampling start second | 0–3599, or **65535** = start after the first post-attach uplink |
| `c`       | sampling interval           | 0–255 minutes                                                   |
| `d`       | records per uplink          | max **32**                                                      |

Example `AT+CLOCKLOG=1,65535,15,8` gives "the last 8 memory records (payload + timestamp)" in every TDC uplink, 15 minutes apart → 8 × 15 min = **120 minutes of history per uplink**, matching the default 2-hour TDC exactly, with no gaps. §3.10's diagram shows the same thing: attached 10:34:35 → first sample 11:00:00 → nine samples by 13:00:00 → the second uplink carries 8 records plus the live sample.

![Dragino D2x-CB clock-logging schedule diagram](https://docs.dragino.com/assets/images/image-20240315141254-1-47df85d5954b0ea8fef9245801364c45.png)

_§3.10: first sample at the configured wall-clock boundary, then one sample every `c` minutes; each TDC uplink carries the latest `d` records plus the live reading._

**Two operational notes from the manual.** (1) "Users need to synchronize the server time before configuring this command. If the server time is not synchronized before this command is configured, the command takes effect only after the node is reset." (2) To stop logging: `AT+CLOCKLOG=1,65535,0,0`. Cached records can be read locally with `AT+CDP` ("up to 32 groups of data, each group … a maximum of 100 bytes", §3.22) and the last uplink with `AT+LDATA`.

**What the records cost in airtime.** Each record is 10 bytes (three probes + 4-byte timestamp). Sixteen records = 160 bytes, so `d = 16` roughly doubles the frame and the tx/rx energy of every uplink — the reason the default `d` is 8 rather than 32.

### Multi-sampling, the datalog and power-save mode on the -NB firmware

The -NB page documents several features that the -CB page either describes under a different name or does not print at all. They are the practical difference between the two documentation sets.

**Multi-sampling, `AT+TR` and `AT+NOUD` (§2.5).** "To save battery life, D2x-NB will sample temperature data every 15 minutes and send one uplink every 2 hours. So each uplink it will include 8 stored data + 1 real-time data." `AT+TR=900` sets the record interval in seconds (default 900, minimum 180); `AT+NOUD=8` sets how many records ride in the uplink (default 8, maximum 32). This is the same behaviour as `AT+CLOCKLOG` with `c = 15, d = 8`; the manual says explicitly that "the AT+NOUD feature is upgraded to Clock Logging".

**Datalog poll and retransmission (§2.9, firmware v1.3.4+).** The -NB stores samples locally (up to **1504 sets**) and can be asked for a time range:

* **Downlink `0x31`**: 1 byte code + 4-byte start Unix time + 4-byte end Unix time, e.g. `31 6888 41A0 6888 4380` = "2025/7/29 03:36:00 to 2025/7/29 03:44:00".
* **Reply format**: 2-byte Temp1, 2-byte Temp2, 2-byte Temp3, 4-byte Timestamp = **10 bytes per record**; "one uplink packet can send 64 groups of stored data totaling 512 bytes".
* **`AT+REDPT`**: 0 = off (default), 1 = enable retransmission after the network comes back, up to 1504 sets, in the same 10-byte record format.

Worked decode from the manual's own reply: `0x0105` → 26.1 °C, `0x0104` → 26.0 °C, `0x0102` → 25.8 °C, `0x688841bf` = 1 753 760 191 → 2025-07-29 03:36:31 UTC.

**Power-save window (§2.20, firmware v1.3.4+).** `AT+POWER_SAVE=a,b,c`: `a = 0` **enables** the schedule, `a = 1` disables it (default `1,0,0`); `b` = start hour, `c` = end hour in UTC, `c` must be later than `b`. With `AT+POWER_SAVE=0,8,16` the unit transmits **only** between 08:00 and 16:00 UTC and blocks everything — "including alarms" — outside the window. Downlink: `0x14 aa bb cc`, e.g. `14 00 08 10`. Read that carefully: a temperature alarm configured with power-save on will **not** be delivered at 03:00. If a cold-store limit must alarm overnight, leave power-save disabled (`1,0,0`).

**Caveat on the parameter order.** `a = 0` meaning "enable" is the opposite of the usual convention elsewhere in the Dragino AT set (where `1` is usually "on"). Read the value back with `AT+POWER_SAVE=?` after setting it.

### Battery life: a worked power budget

Dragino does not publish a current-profile table or a life estimate for the D2x family. The only figures on the product pages are the sleep current (10 µA), the transmit current (350 mA) and the 8500 mAh / <1 %-per-year cell. For a worked estimate, the -CB/-CS platform battery calculator prompt (published on the Dragino documentation centre and reproduced on the S31-CB page) supplies a family-level profile: sleep 19.618 µA, sampling 20 mA for 10 s, UDP 58 mA for 36 s, MQTT 63 mA for 41 s, TCP 62 mA for 41 s, GNSS 87.0756 mA for 44.162 s. Those are _envelope_ numbers for the CB board, not D2x measurements — but they are the only published figures, and they make the arithmetic checkable.

**Assumptions:** 2-hour TDC (12 uplinks/day), MQTT + JSON, `AT+CLOCKLOG=1,65535,15,8` (8 records per frame), one GNSS fix per day, no alarm uplinks, 80 % of 8500 mAh usable = **6800 mAh**, self-discharge 1 %/year ≈ 0.23 mAh/day.

1. Sleep: 19.618 µA × 24 h = **0.4708 mAh**.
2. Sampling: 12 × (20 mA × 10 s) ÷ 3600 = 12 × 200 ÷ 3600 = **0.667 mAh**.
3. MQTT uplinks: 12 × (63 mA × 41 s) ÷ 3600 = 12 × 2583 ÷ 3600 = **8.61 mAh**.
4. GNSS: 1 × (87.0756 mA × 44.162 s) ÷ 3600 = 3845 ÷ 3600 = **1.07 mAh**.
5. Daily total ≈ 0.47 + 0.67 + 8.61 + 1.07 = **10.82 mAh/day** → 10.82 + 0.23 = 11.05 mAh/day with self-discharge.
6. Life ≈ 6800 ÷ 11.05 ≈ **615 days ≈ 1.7 years**.

**Sensitivity.** With UDP instead of MQTT (2088 mA·s per uplink → 6.96 mAh/day) the total falls to ≈ 9.2 mAh/day → ≈ **722 days**. With TCP (2542 mA·s → 8.47 mAh/day) it is ≈ 10.7 mAh/day → ≈ **620 days**. Doubling `AT+TDC` to 4 h halves the uplink term → roughly **2.8 years**. Turning on `AT+GPS=1` with `AT+GTDC=1` (a fix every hour, 24 per day) adds 24 × 1.07 = 25.7 mAh/day → **\~0.5 years**; leave `AT+GTDC=24` unless you really need hourly positions.

**What the numbers really mean for a D20-CB.** The dominant term is the uplink, not the sensor: the DS18B20 conversion is microseconds and the sample term is under 1 mAh/day. Every extra clock-log record adds bytes, not conversions. If the cell is expected to last five years, the only levers that matter are TDC, protocol (UDP < TCP < MQTT), GNSS interval and the number of alarm uplinks per day.

### Deployment scenarios

**Cold room and chiller monitoring (D23-CB).** Three probes on 1.5 m leads: one in the return air, one between pallets, one clipped to the evaporator. `AT+TDC=7200`, `AT+CLOCKLOG=1,65535,15,8` to capture the defrost cycle between uplinks, `AT+TEMPALARM1=0,8` for the upper limit (the `0` disables the lower bound) and a matching lower alarm `AT+TEMPALARM2=-25,0` on a probe that should never go below −25 °C. Send the alarm downlink `0A 00 08 E7 00 00 00` once and verify with an alarm test (below). Leave `AT+POWER_SAVE=1,0,0` — power save would silence the overnight alarm.

**Soil and road sub-base temperature (D20S-CB or D20S-NB).** The TPE-sheathed probe is the burial variant. Note that Dragino publishes no IP rating for the body: bring the cable into a sealed junction or a buried duct, keep the enclosure above grade, and use the `AT+CLOCKLOG` history to see the daily thermal wave at 15-minute resolution. Choose `-NB` where LTE-M is not deployed; the -NB build is NB-IoT only.

**Three-phase cabinet or busbar thermal survey (D23-CB).** Three clamp-on probes on the three phases; alarm limits set 10 °C below the switchgear rating. The natural cadence is 15-minute sampling with 2-hour uplinks, plus alarm uplinks on excursion. The DS18B20's ±0.5 °C typical accuracy is adequate for trend and limit alarms; do not use it as a calibrated reference thermometer (max error ±2.0 °C).

**Duct and pipe-surface monitoring with a location tag (D22-CB + GNSS).** When the asset moves (a trailer-mounted chiller, a hire generator), enable `AT+GPS=1` with `AT+GTDC=24`: latitude, longitude and `gps_time` ride in the same frame, and the decoder must present the pair with its timestamp because the fix can be up to 24 h old.

### Commissioning checklist and acceptance testing

#### Checklist before leaving site

1. SIM inserted with JP2 removed and refitted; **SW1 in Flash, not ISP**.
2. `AT+CFG` captured to the job file (IMEI, IMSI, APN, server, TDC, alarm, clock-log settings).
3. `AT+APN` matches the SIM vendor; `AT+IOTMOD` set to the RAT the site actually has (0 LTE-M, 1 NB-IoT, 2 both for an -CB).
4. `AT+CSQTIME=10` if `AT+CSQ` shows a weak or unknown signal (99).
5. `AT+PRO` protocol and payload type written down (e.g. `AT+PRO=3,0` for MQTT + HEX).
6. `AT+TDC` at the production value; `AT+CLOCKLOG` at the agreed interval and record count.
7. Alarm windows set per probe (`AT+TEMPALARM1/2/3`), including the "disabled" probes (`min=max`).
8. `AT+GPS` / `AT+GTDC` only if location is required; otherwise explicitly off (`AT+GPS=0`).
9. `AT+POWER_SAVE=1,0,0` on -NB unless a transmit window is a deliberate requirement.
10. Antenna fitted; the enclosure closed and the probe leads strain-relieved.

#### Acceptance tests (pass/fail)

* **Attach:** `AT+CSQ` first field 2–31 (not 99) within the CSQTIME window; `AT+QENG="servingcell"` shows a supported band.
* **Uplink:** ACT 1–3 s → one frame received at the broker; `AT+LDATA` equals the broker's last payload.
* **Decode:** the decoded temperature matches `AT+GETSENSORVALUE` within 0.1 °C after the ÷10.
* **Alarm:** hold the probe in ice water (0 °C) with `AT+TEMPALARM1=0,5` set → an alarm uplink arrives **without** waiting for TDC. Restore the production window afterwards.
* **Clock log:** with `AT+CLOCKLOG=1,65535,15,8`, one uplink carries eight records whose timestamps are 15 minutes apart and end within 15 minutes of the live `time`.
* **Cold start:** power-cycle (remove JP2) and confirm re-attach and one uplink without any console intervention.
* **Battery:** `BAT` in mV on the first and last frame of the day; a drop of more than \~20 mV/day at 2-hour TDC means something is waking the modem.

### Troubleshooting

| Symptom                                               | Likely cause                                                                                | Check / fix                                                                                              |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| No LED, no BLE, no attach                             | SW1 left in **ISP**; JP2 removed; battery flat                                              | Move SW1 to Flash, fit JP2, power-cycle; if still dead measure the pack                                  |
| `AT+CSQ` = 99,99; `signal` = 99 in payload            | Not attached: wrong SIM type, APN, band, antenna, or attach window too short                | Confirm IMSI, set `AT+APN`, `AT+IOTMOD` to one RAT, `AT+QCFG="band"`, `AT+CSQTIME=10`, check the antenna |
| Attach takes minutes then fails                       | Multi-band scan on both RATs                                                                | `AT+IOTMOD=1` (NB-IoT) or `0` (LTE-M); lock the band; `AT+CSQTIME=10`                                    |
| Uplink arrives but temperature is 204.8 or −409.5     | Probe disconnected or the cached record is an invalid marker (`0x0800`, `0xF001`, `0xFFFF`) | Check the probe connector; decode by sentinel, not by arithmetic                                         |
| `temperature2`/`temperature3` always wrong on D20/D22 | Reading a channel with no probe attached                                                    | Use the probe colour map: D20 = C1 only, D22 = C1+C2, D23 = C1+C2+C3                                     |
| No clock-log entries in the frame                     | `AT+CLOCKLOG` not enabled, or server time not synced before setting it                      | Set `AT+CLOCKLOG=1,65535,15,8`, reboot the node, re-check                                                |
| Alarm never fires                                     | `min = max` (disabled), window on the wrong probe index, or power-save blocking the window  | Re-read with `AT+TEMPALARM1=?`; check `AT+POWER_SAVE=?` on -NB                                           |
| -NB ignores a clock-log downlink                      | `0x0A` collides with the alarm command in the -NB page                                      | Send the 5-byte form (`0A 01 FF FF 0F 08`) and verify the record count in the next frame                 |
| `AT+QCFG="band"` returns ERROR on a -NB unit          | -NB is BC660K-GL, not Quectel                                                               | Use `AT+QBAND` instead                                                                                   |
| Downlink accepted but setting unchanged               | Unit asleep; downlink was queued and dropped, or byte count wrong                           | Send during the RX window after an uplink; check the "bytes after code" column                           |
| Battery drains fast                                   | `AT+GPS=1` with short `AT+GTDC`, TCP/JSON, or the modem left on with `AT+QSW`               | `AT+GPS=0` unless needed; UDP + HEX; `AT+QSW` to power the modem down                                    |
| `AT+CDP` shows no history                             | Cache emptied by `AT+CDP` clear, or buffer full                                             | `AT+CLOCKLOG` re-enabled; pull the data and clear                                                        |
| Frame length is 49 not 29                             | Normal for a clock-logging -CB                                                              | Decode by length; 49 = live block with IMSI/GNSS, plus 10n for records                                   |
| GNSS fields are zero                                  | `AT+GPS=0`, no sky view, or `AT+GTDC` not elapsed                                           | `AT+GPS=1`, `AT+GTDC=24`, mount with sky view; read `gps_time`                                           |

### Frequently asked questions

**Does the D20-CB work on LTE-M only, or NB-IoT only?** Both. §1.2 lists NB-IoT and LTE-M bands; `AT+IOTMOD` selects 0 = eMTC, 1 = NB-IoT, 2 = both. The -NB build is NB-IoT only and cannot be switched to LTE-M.

**Which SIM do I need?** An NB-IoT or LTE-M (Cat M1) data SIM from an operator that has the RAT on your site. A phone SIM will not attach. The `-1T` SKU ships with a 1NCE 10-year 500 MB SIM pre-pointed at ThingsEye and APN `iot.1nce.net`.

**Can I read the temperature without sending an uplink?** Yes — `AT+GETSENSORVALUE` over BLE or UART while the unit is awake.

**How many probes can I read?** Three (D23). The firmware always sends three temperature fields; channels without a probe report the invalid sentinel (204.8 in cached records, −409.5 / `0xF001` in the live field per the manual's rule).

**Do I have to use clock logging?** No, but the shipped multi-sampling mode sets `AT+CLOCKLOG=1,65535,15,8`; each uplink then carries eight records plus the live reading. Set `AT+CLOCKLOG=1,65535,0,0` to turn it off.

**Why is my payload 49 bytes when the manual says 29?** The §2.3 table is the short frame; §2.2.2's diagram is the clock-log frame and adds IMSI (8), latitude (4), longitude (4) and gps\_timestamp (4). Decode by length.

**What is the real accuracy?** ±0.5 °C typical, ±2.0 °C maximum, over −55…125 °C. The DS18B20's resolution is 0.0625 °C but the firmware reports 0.1 °C steps.

**Is there a D20-CB datasheet PDF?** No static datasheet link is published on the product page ("Download PDF" is the documentation centre's print button). The specification tables in §1.3 and the payload diagrams in §2.2 are the authoritative data.

**Can the D20-CB report location?** Yes — the -CB has GNSS ("GNSS for Location Report") with `AT+GPS`, `AT+GTDC`, `AT+GNSST`, and latitude/longitude/gps\_time in the payload. The -NB has no GNSS.

**What is the difference between the D20 and the D20S?** Only the probe: the S has the TPE-sheathed DS18B20 "suitable for bury in soil" (2 m). The body, battery, radio and firmware are identical, and Dragino publishes no separate IP rating for either.

**How long will the battery last?** Dragino publishes no figure. The worked estimate in this guide (2-hour MQTT, one GNSS fix/day, 80 % usable, 8500 mAh) is ≈1.7 years; UDP ≈2 years; 4-hour TDC ≈2.8 years. Every alarm uplink or hourly GNSS fix shortens it.

**Can I use the interrupt input as a door contact?** Yes: `AT+INTMOD=1/2/3` on PB15 (PA8 on newer firmware) triggers an uplink with `Interrupt = 1`; wire per §1.8 and enable the 5 V / count features with `AT+5VT` / `AT+EXT` if the contact needs them.

**How do I update firmware?** OTA over BLE (§5) — press ACT >3 s for the 12-second OTA window, or flash over UART per Dragino's UART guide.

**What is `AT+DEUI` on a cellular device?** A device identifier printed in the payload — not a LoRaWAN DevEUI. Nothing in this family joins a LoRaWAN network.

### Downloads and technical documents

**Official pages read for this guide (27 December 2026).**

| Resource                                    | Link                                                                                                                                                                           | Purpose                                                   |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| D20/D20S/D22/D23-CB product manual          | [https://docs.dragino.com/docs/NB-IoT/temperature-humidity-sensors/d20-d22-d23-cb/](https://docs.dragino.com/docs/NB-IoT/temperature-humidity-sensors/d20-d22-d23-cb/)         | §1–§9: specs, payload, AT, downlinks, order info          |
| D20/D20S/D22/D23-NB product manual          | [https://docs.dragino.com/docs/NB-IoT/temperature-humidity-sensors/d20-d22-d23-nb/](https://docs.dragino.com/docs/NB-IoT/temperature-humidity-sensors/d20-d22-d23-nb/)         | §1–§9 incl. multi-sampling, datalog 0x31, power save 0x14 |
| -CB/-CS general configuration manual        | [https://docs.dragino.com/docs/NB-IoT/general-configuration/cb-cs-models-nb-iot-lte-m/](https://docs.dragino.com/docs/NB-IoT/general-configuration/cb-cs-models-nb-iot-lte-m/) | APN, band lock, attach, server guides                     |
| -NB/-NS general configuration manual        | [https://docs.dragino.com/docs/NB-IoT/general-configuration/nb-ns-models-nb-iot/](https://docs.dragino.com/docs/NB-IoT/general-configuration/nb-ns-models-nb-iot/)             | BC660K attach, `AT+QBAND`, network troubleshooting        |
| Battery life calculation FAQ                | [https://docs.dragino.com/docs/FAQs/battery-life-calculation/](https://docs.dragino.com/docs/FAQs/battery-life-calculation/)                                                   | The AI prompt and the family current table                |
| Dragino documentation centre (NB-IoT index) | [https://docs.dragino.com/docs/NB-IoT/](https://docs.dragino.com/docs/NB-IoT/)                                                                                                 | All -CB/-CS/-NB/-NS manuals                               |
| Dragino firmware / support                  | [mailto:support@dragino.com](mailto:support@dragino.com)                                                                                                                       | Monday–Friday 09:00–18:00 GMT+8                           |

### References and validation

**Sources read on 27 December 2026.** `https://docs.dragino.com/docs/NB-IoT/temperature-humidity-sensors/d20-d22-d23-cb/` and `.../d20-d22-d23-nb/` in full (§1–§9), the shared -CB/-CS and -NB/-NS general-configuration manuals, the battery-life-calculation FAQ, the band-specification FAQ and the CSQ 99,99 FAQ. Prices: the OpenELAB 18 December 2026 retailer comparison workbook, D2x rows.

**What was checked.** Every number above was copied from the page cited in the section that uses it: probe range and accuracy (§1.3), the band tables (§1.2 and §1.3 verbatim, differences preserved), the battery and power figures (§1.3), the 29-byte field table (§2.3), the 49-byte clock-log frame and its 10-byte records (§2.2.2 diagram, summed by hand), the JSON body (§2.2.1), the arithmetic of the decode examples (0x011C → 28.4 °C; 0xFF3F → −19.3 °C; 0xF001 → −409.5 °C; 0x0C92 → 3218 mV; 0x6756a565 → 2024-12-09 08:08:05 UTC), the downlink byte counts and the two's-complement alarm rule (256 + x), and the battery budget, recomputed line by line.

**Conflicts and gaps in the official sources, flagged for the reader.**

1. **Uplink length** — §2.3 says "in total 29 bytes" and omits IMSI, latitude, longitude and gps\_timestamp; §2.2.1 (JSON) and §2.2.2 (HEX diagram) both include them, and the diagram totals 16 + 33 = 49 bytes before records. The 29-byte table cannot be the complete clock-log frame.
2. **−409.5 °C sentinel** — §2.3 says `0xFFFF` → "(FFFFH − 65536)/10 = −409.5", but that expression is −0.1; the manual's own cached-data rule gives `0xF001` → −409.5. Treat both as invalid; prefer `0xF001`.
3. **`0x0A` used twice on the -NB page** — §2.6 defines it as the 6-byte temperature alarm, §2.8 as the 5-byte clock-log command. On the -CB page clock logging is `0x08`.
4. **Band lists disagree** — the -CB §1.2 feature line lists **B71** and no B17/B70; the -CB §1.3 table lists **B17 and B70** and no B71; the -NB page lists B17/B70. Confirm the firmware mask on a live unit.
5. **Supply voltage** — 2.6–3.6 V on the -CB page, 2.5–3.6 V on the -NB page for the same cell and chemistry.
6. **`AT+QBAND` on a Quectel modem** — both D2x pages print `AT+QBAND`, the BC660K command; the shared -CB/-CS manual uses `AT+QCFG="band"` for the BG95.
7. **Order code with no suffix** — §7 prints `D20S-CB` / `D20S-NB` without `-XX` while the other three models carry `-XX`; the workbook lists `D20S-CB-GE` / `D20S-NB-GE`.
8. **Workbook coverage** — no retailer row for D23-CB, D23-NB, D22-NB or a `-1T` on D20S; absence is a listing gap, not a product statement.
9. **No IP rating, no dimensions, no weight** — §8's dimension fields are blank placeholders and §1 publishes no ingress rating. The D20S is described by probe construction only.
10. **No D2x-specific power table or life figure** — the battery budget here uses the family -CB/-CS calculator profile and states that assumption.
11. **JSON `"1"`–`"8"` arrays** — the entries are arrays keyed by decimal strings, not objects; strict JSON-schema validators reject the shape.
12. **Sample values in §2.2.1** — the cached entries (204.8, 1.0, 0.4) are invalid markers, not physical readings; the sample illustrates format only.
13. **Interrupt pin change** — PB15 → PA8 from firmware v1.3.3 (-CB) / v1.1.2 (-NB); older units and older drawings disagree.
14. **`AT+POWER_SAVE` polarity** — `a = 0` enables the schedule (default `1,0,0`), the opposite of the usual Dragino convention; read back with `AT+POWER_SAVE=?`.
15. **Datalog command byte** — §2.9's table shows the poll command as `31` followed by two 4-byte timestamps while the surrounding text shows a 3-byte code prefix; use `31` + start + end (9 bytes) and verify against a reply.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino D20 / D20S / D22 / D23 LoRaWAN temperature sensor](dragino-d20-d22-d23-temperature-sensor.md) · [Dragino LHT65N temperature and humidity sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino S31-CB NB-IoT temperature and humidity sensor](dragino-s31-cb-nb-iot-temperature-humidity.md) · [Dragino SE01-CB soil moisture and EC sensor](dragino-se01-nb-iot-soil-moisture-ec.md) · [Dragino CPL03-CB pulse sensor](dragino-cpl03-nb-iot-pulse-contact.md) · [Dragino SN50v3-CB sensor node](dragino-sn50v3-nb-iot-sensor-node.md)
