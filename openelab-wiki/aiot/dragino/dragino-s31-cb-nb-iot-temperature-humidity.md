---
description: >-
  Dragino S31-CB, S31B-CB, S31-NB and S31B-NB guide: NB-IoT/LTE-M SHT31
  temperature and humidity sensor, 8500 mAh Li-SOCl2 battery, BG95-NGFF (CB) and
  BC660K-GL (NB) modems, band tables, SIM and APN com
keywords:
  - Dragino S31-CB
  - S31B-CB temperature sensor
  - S31-NB NB-IoT sensor
  - S31-CB payload
  - S31-CB AT commands
  - S31-CB MQTT setup
  - S31-CB dashboard
  - S31-CB datasheet
  - S31-CB manual
  - S31-CB battery life
  - SHT31 NB-IoT sensor
  - BG95-NGFF temperature sensor
  - BC660K-GL S31-NB
  - AT+SHTEMP alarm
  - AT+CLOCKLOG
  - AT+QBAND band lock
  - S31-CB vs S31-LB
---

# Dragino S31-CB / S31B-CB NB-IoT Temperature and Humidity Sensor: Payload and Setup

{% hint style="info" %}
**The Dragino S31-CB and S31B-CB are the cellular (NB-IoT / LTE-M) members of the S31 temperature-and-humidity family: an Sensirion SHT31 probe, an 8500 mAh Li-SOCl₂ pack and a BG95-NGFF modem that uplinks over CoAP, UDP, MQTT or TCP — they do not speak LoRaWAN and will not join The Things Stack.** The two models differ only in the probe: S31-CB has a 3 m cabled SHT31, S31B-CB has the SHT31 inside the enclosure. **Two conflicts matter before you buy: the workbook's S31-CB2 rows are not described on this manual page, and the manual's feature line repeats its LTE-M band list twice while its NB-IoT spec table lists B17/B70/B85 that the feature line omits.** The low-power NB-IoT sibling (S31-NB, BC660K-GL, NB-IoT only) is covered in the same guide; the LoRaWAN S31-LB/LS is a different radio and a different page.
{% endhint %}

### What the Dragino S31-CB and S31B-CB are — and what they are not

The **Dragino S31-CB** and **S31B-CB** are "NB-IoT/LTE-M Temperature and Humidity Sensor for Internet of Things solution … used to measure the surrounding environment temperature and relative air humidity precisely, and then upload to IoT server via NB-IoT or CAT-M1 network" (§1.1). The sensing element is the Sensirion **SHT31**, "fully calibrated, linearized, and temperature compensated", "fixed in a waterproof anti-condensation casing for long term use" (§1.1).

**The two physical variants.** §1.9's variant table is the only place the difference is spelled out: the **S31-CB** ships with "1 x SHT31 Probe, Cable Length: 3 meters", so the sensing head can be placed in the measurement zone while the radio stays outside it; the **S31B-CB** has "1 x SHT31 Probe Installed in device", so the radio and the sensor share one enclosure and one ambient. Everything else — envelope, battery, modem, firmware, payload layout — is common.

**The radio, and the sibling -NB model.** S31x-CB uses the Quectel **BG95-NGFF** and works on both **NB-IoT (Cat NB2) and LTE-M (Cat M1)**; it is also the pair of models that §1.2 credits with "GNSS for Location Report". The **S31-NB / S31B-NB** described on the companion page is the **NB-IoT-only** build on the **BC660K-GL** modem, with the same SHT31 probe and the same 8500 mAh pack but no GNSS bullet in its feature list. Pick the model for the network that exists on site, not for the price difference.

**What it is not.**

* **Not a LoRaWAN device.** There is no DEVEUI/AppEUI/AppKey, no OTAA or ABP, no FPort, no TTN or ChirpStack registration. `AT+DEUI` in the command table is a device identifier in the cellular payload, not a LoRaWAN DevEUI. If your gateway estate is LoRaWAN, the S31-LB/S31-LS (or the older S31) is the matching LoRaWAN part and has its own OpenELAB guide.
* **Not a phone SIM product.** §2.1 of the general -CB/-CS manual is explicit: "Get a NB-IoT or LTE-M SIM card from Service Provider. (Not the same as the SIM card we use in mobile phone)". A consumer data SIM may not attach at all.
* **Not a sensor you can command on demand from the cloud.** Uplinks are periodic (`AT+TDC`, default 2 hours) or triggered locally by the ACT button or the PB15 interrupt pin. The send path is device-initiated; downlinks arrive only in the receive window after an uplink (`AT+RXDL`).
* **Not a mains-powered logger.** The pack is a primary **Li-SOCl₂** cell ("un-chargeable") rated `<1% / Year @ 25°C` self-discharge; there is no charger and no solar input on the -CB/-NB body. Solar-charged builds are the separate **-CS/-NS** order codes (`S31-CB-GE` vs `S31-CS-GE` in the workbook).
* **Not an indoor-only or an outdoor-only product.** §1.3 gives an operating range of **−40 \~ 85 °C** and the housing is the same outdoor potted body used across the family, but the SHT31 probe itself is specified to −40 … +80 °C, and the manual publishes no IP rating for the enclosure.

![The Dragino S31-CB NB-IoT/LTE-M temperature and humidity sensor](https://docs.dragino.com/assets/images/image-20230819102136-3-f5c7f641b48242399a3dd253ca353e37.png)

_The S31-CB family body: potted Li-SOCl₂ enclosure, external antenna connector, nano-SIM slot under the cover and an ACT button with a tri-colour LED._

### Order codes, packing data and what ships in the box

§7 prints one part-number pattern per radio family: **`S31-CB-XX` / `S31B-CB-XX`** for the BG95 builds and **`S31-NB-XX` / `S31B-NB-XX`** for the BC660K builds. The suffix `XX` is the **commercial bundle, not a frequency band**:

| `XX` | Meaning in §7                                                               | What is in the box                                                                                                                  |
| ---- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `GE` | "General version ( Exclude SIM card)"                                       | Sensor, external antenna, no SIM. Configure APN and server yourself.                                                                |
| `1T` | "with 1NCE\* 10 years 500MB SIM card and Pre-configure to ThingsEye server" | Sensor pre-provisioned for 1NCE and ThingsEye (§2.1: "user just need to select the sensor type in ThingsEye and Activate S31x-CB"). |

**Packing list (§8).** "S31-CB or S31-CB Temperature & Humidity Sensor x 1" and "External antenna x 1" — nothing else. No USB cable, no SIM tool, no mounting bracket and no DS18B20 probe are listed, even though §1.10 documents a DS18B20 wiring option.

**Dimensions and weight (§8).** Device **13.0 × 5 × 4.5 cm**, device weight **150 g**, package **14.0 × 8 × 5 cm**, package weight **180 g**.

**The `-CS` / `-NS` solar siblings.** §1.2 lists "Solar panel + 3000mAh Li-ion battery (S31x-CS)" as a feature of the same document, and §4 adds power profiles for both. §7's order table does not print a `-CS` part number — the workbook does (`S31-CS-GE`, `S31B-CS` is not listed). Treat `-CS` as a distinct powered build with its own battery chemistry and its own white paper, and confirm the order code with Dragino or your retailer in writing.

**The workbook names a `CB2` build the manual does not.** The 18 December 2026 comparison workbook carries rows for `S31-CB2-GE`, `S31-CB2-1T`, `S31-CB` and `S31B-CB`, but the S31-CB manual page fetched on 27 December 2026 documents only `S31-CB`/`S31B-CB` (and the -CS/-NB/-NS notes above). The `CB2` designation is therefore **retailer-only until Dragino publishes it**; ask what the revision changes (probe, battery or modem) before ordering.

**A quick SKU decoder.**

| Order code                 | Radio                      | Probe                | Battery                     | GNSS            |
| -------------------------- | -------------------------- | -------------------- | --------------------------- | --------------- |
| `S31-CB-GE` / `S31B-CB-GE` | NB-IoT + LTE-M (BG95-NGFF) | 3 m cable / internal | 8500 mAh Li-SOCl₂           | Yes (per §1.2)  |
| `S31-CB-1T` / `S31B-CB-1T` | same                       | same                 | same + 1NCE SIM + ThingsEye | same            |
| `S31-NB-GE` / `S31B-NB-GE` | NB-IoT only (BC660K-GL)    | 3 m cable / internal | 8500 mAh Li-SOCl₂           | No              |
| `S31-NB-1T` / `S31B-NB-1T` | same                       | same                 | same + 1NCE SIM + ThingsEye | No              |
| `S31-CS-GE`                | NB-IoT + LTE-M             | 3 m cable            | solar + 3000 mAh Li-ion     | per §4 profiles |

### Official specifications: SHT31 probe, BG95-NGFF modem and 8500 mAh battery

**Common DC characteristics (§1.3).** Supply voltage **2.6 \~ 3.6 V** on the -CB page (the -NB page prints **2.1 \~ 3.6 V**); operating temperature **−40 \~ 85 °C**.

**Temperature and humidity sensor (§1.3).**

| Parameter       | Temperature       | Humidity           |
| --------------- | ----------------- | ------------------ |
| Range           | −40 to +80 °C     | 0 \~ 99.9 % RH     |
| Accuracy        | ±0.2 °C @ 0–90 °C | ±2 %RH (0–100 %RH) |
| Resolution      | 0.1 °C            | 0.01 % RH          |
| Long-term drift | <0.03 °C/yr       | <0.25 %RH/yr       |

**NB-IoT module and bands.** The -CB page names the module **BG95-NGFF**; the shared -CB/-CS configuration manual opens by saying these models "use the same NB-IoT Module **BG95-M2**". That is a documentation inconsistency across two Dragino pages, not a user-selectable option: the band list printed on the product page (below) is what the firmware uses, and the Quectel band commands (`AT+QCFG="band"`) are the ones the common manual shows.

| Mode             | Bands printed on the S31x-CB page                                             |
| ---------------- | ----------------------------------------------------------------------------- |
| NB-IoT (Cat NB2) | B1, B2, B3, B4, B5, B8, B12, B13, B18, B19, B20, B25, B28, B66, B71, B85      |
| LTE-M (Cat M1)   | B1, B2, B3, B4, B5, B8, B12, B13, B18, B19, B20, B25, B26, B27, B28, B66, B85 |

**The band-list conflict, stated plainly.** §1.2's feature list prints the LTE-M line **twice**; the §1.3 "Support Bands" table for NB-IoT additionally lists **B17 @730 MHz, B70 @2000 MHz and B85 @700 MHz**, which the §1.2 NB-IoT line omits. The §1.3 list is the longer one and matches the BC660K list used on the -NB page minus B14; treat the §1.3 table as the reference and confirm the exact firmware band set with Dragino if you are depending on B17, B70 or B71.

**The -NB (BC660K-GL) band list.** §1.3 of the S31-NB page: NB-IoT **B1, B2, B3, B4, B5, B8, B12, B13, B17, B18, B19, B20, B25, B28, B66, B70, B85 @H-FDD**. No LTE-M and no GNSS.

**Battery (§1.3).** Li/SOCl₂ "un-chargeable battery", **8500 mAh**, self-discharge "<1% / Year @ 25°C", maximum continuous current **130 mA**, maximum boost current **2 A for 1 second**. §4 names the pack as **ER26500 + SPC1520**.

**Power consumption (§1.3).** STOP mode **14 µA @ 3.3 V** on the -CB page and **10 µA @ 3.3 V** on the -NB page (the BC660K sleeps deeper); maximum transmit current **350 mA @ 3.3 V** on both.

![Pin definitions, jumper JP2, SW1 boot switch and SIM direction for the S31x-CB](https://docs.dragino.com/assets/images/image-20240617104620-1-f20d3cce3408046bd3c4b7a1caa4e405.png)

_§1.8: JP2 powers the board (fit = on, remove = off), SW1 selects ISP (firmware upgrade, no radio activity) or Flash (normal run with console output), and the SIM slides into the holder in the direction marked on the drawing._

### Retailer listings versus the official documentation (18 December 2026)

The OpenELAB Dragino retailer comparison workbook collected prices on **18 December 2026**. Antratek lists both a VAT-inclusive and a VAT-exclusive figure; EXP-Tech lists a single VAT-exclusive figure. Figures are reproduced exactly as recorded and are not converted.

| Listing (workbook) | Retailer | Price as recorded                   | Notes                                        |
| ------------------ | -------- | ----------------------------------- | -------------------------------------------- |
| `S31-CB-GE`        | Antratek | €84.43 incl. VAT / €70.95 excl. VAT | Matches the manual's `S31-CB-XX` `GE` code   |
| `S31-CB-GE`        | EXP-Tech | €65.95 excl. VAT                    | Same code, lower ex-VAT price                |
| `S31-CB-1T`        | Antratek | €108.23 incl. / €90.95 excl.        | 1NCE SIM + ThingsEye bundle                  |
| `S31B-CB-GE`       | Antratek | €83.24 incl. / €69.95 excl.         | Internal-probe build                         |
| `S31B-CB-GE`       | EXP-Tech | €60.50 excl.                        | Internal-probe build                         |
| `S31B-CB-1T`       | Antratek | €107.04 incl. / €89.95 excl.        | 1T bundle                                    |
| `S31-CB2-GE`       | Antratek | €96.33 incl. / €80.95 excl.         | **Not documented on the S31-CB manual page** |
| `S31-CB2-1T`       | Antratek | €120.13 incl. / €100.95 excl.       | **Not documented on the S31-CB manual page** |
| `S31-CS-GE`        | Antratek | €90.38 incl. / €75.95 excl.         | Solar + 3000 mAh Li-ion build                |
| `S31-NB-GE`        | Antratek | €72.53 incl. / €60.95 excl.         | NB-IoT only (BC660K-GL)                      |
| `S31B-NB-GE`       | Antratek | €71.34 incl. / €59.95 excl.         | NB-IoT only, internal probe                  |
| `S31B-NB-GE`       | EXP-Tech | €55.00 excl.                        | NB-IoT only, internal probe                  |

**What the price difference buys.** `S31-CB` is \~€11 (ex-VAT) dearer than `S31-NB` at Antratek. That premium is the BG95 dual-mode radio plus the GNSS feature. If the deployment country only has NB-IoT coverage and location is not required, the -NB build is the cheaper device with the same sensor.

**Retailer-only claims to verify.** The workbook's product titles call S31-CB "NB-IoT/LTE-M Temperature and Humidity Sensor" (correct) but do not distinguish `S31-CB` (3 m probe) from `S31B-CB` (internal probe) in the title text — only the SKU does. The `CB2` rows have no matching Dragino documentation page as of 27 December 2026.

### Sleep mode, the ACT button, LEDs, BLE and the SIM / jumper layout

**Deep sleep vs working mode (§1.5).** In deep sleep "sensor doesn't have any NB-IoT/CAT-M1 activate … used for storage and shipping to save battery life". In working mode the sensor attaches, samples and uplinks; "between each sampling/tx/rx periodically, sensor will be in IDLE mode", and in IDLE it draws "the same power consumption as Deep Sleep mode".

**ACT button behaviour (§1.6).**

| Action      | What happens                                                                                                       | LED                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| 1–3 s press | Sends an uplink if the device is already attached; activates BLE for configuration                                 | Blue blinks once                                                                     |
| >3 s press  | Activate device: enters OTA mode for 12 s, then starts attaching; BLE becomes available regardless of attach state | Green fast-blinks 5×; blue blinks once; then solid blue for 3 s once signal is found |
| 5 × press   | Deactivate device into deep sleep                                                                                  | Red solid for 5 s                                                                    |

§1.6 adds a caveat that matters when a button press "does nothing": "When the device is executing a program, the buttons may become invalid. It is best to press the buttons after the device has completed the program execution."

**BLE (§1.7).** BLE is used for remote configuration and firmware update through the Dragino mobile app, and to read the console log. It is switched on only after a button-triggered uplink, a button activation or a power-on/reset, and "if there is no activity connection on BLE in 60 seconds, sensor will shut down BLE module to enter low power mode".

**Jumpers and switches (§1.8).**

* **JP2** — "Power on Device when put this jumper. Power off device when take out this jumper." Removing it is the safe way to insert or swap the SIM.
* **SW1 (BOOT MODE)** — ISP position is the firmware-upgrade mode: "device won't have any signal in this mode … Firmware won't run". Flash is the working position ("device starts to work and send out console output").
* **Reset button** — reboots the device.

**SIM direction (§1.8.4).** The manual links a shared "How to insert SIM Card" page and shows the slot on the pin-definition drawing (§1.8). The SIM must be inserted with the device powered off and the jumper removed, then powered back on — the attach checklist in the general manual repeats this sequence in order.

![The S31-CB ACT button, LED and BLE behaviour](https://docs.dragino.com/assets/images/1675071855856-879-df7048146f1bde6c8aa0e45cd4961a18.png)

_§1.6: the same single button sends a manual uplink (1–3 s), activates the device and OTA window (>3 s) and forces deep sleep (five presses)._

### Commissioning step by step: SIM, APN, band lock and first attach

The attach sequence is common to every Dragino -CB/-CS device and is documented in the general configuration manual. The S31-CB-specific AT commands are in §3.3.

#### Step 1 — Power down and insert the SIM

Remove jumper JP2 (§1.8.1), slide a **nano-SIM** into the holder in the direction shown in §1.8, and refit JP2. The general manual's checklist is: power off → insert SIM → power on. Skipping the power cycle is the most common reason a SIM is not detected.

#### Step 2 — Confirm the module sees the SIM

Open the serial console over BLE or UART and check that an **IMSI** is reported. The §2.2 payload and §6 of the common manual both show the IMSI as the proof that the SIM is readable; a missing IMSI is a SIM-seating problem, not a network problem.

#### Step 3 — Set the APN

```
AT+APN=iot.1nce.net      // 1NCE (the -1T bundle default)
AT+APN=ctnb              // China Telecom example from the common manual table
```

The common manual prints the APN for 1NCE as `iot.1nce.net` and notes that "China Mobile" needs no APN configuration in mainland China. Use the APN your SIM vendor issued; a wrong APN produces an attach that never completes.

#### Step 4 — Decide NB-IoT or LTE-M

`AT+IOTMOD` selects the radio access technology to search (§3.18): **0 = eMTC (LTE-M), 1 = NB-IoT, 2 = eMTC and NB-IoT**. Searching both roughly doubles the scan time, which is why the common manual's "Speed Up Network Attach time" section recommends locking a band.

#### Step 5 — Extend the attach window if needed

The device "will search network for 5 minutes" by default. `AT+CSQTIME=10` "will extend the network acquisition time to 10 minutes" (§3.15; downlink `0x13 0A`). Extend this before concluding that a site has no coverage: a 5-minute window on a multi-band search is short.

#### Step 6 — Lock the band (optional but recommended)

Band locking is done with the modem's own command set after powering the modem up with `AT+QSW` (§3.21). The common manual's example for 1NCE in Australia is:

```
AT+COPS=1,2,"50501",8
AT+QCFG="band",0,0x8000000,0x8000000,1
AT+QENG="servingcell"
```

`AT+QENG="servingcell"` returns the band, EARFCN and RSRP actually in use — the manual's sample reply begins `+QENG: "servingcell","NOCONN","eMTC","FDD",505,01,...`. Remember the manual's own warning: "Remember to shut down after using the NB module command, otherwise it will consume power."

**Which band command applies to which modem — a conflict on the S31-CB page.** The S31-CB AT table lists `AT+QBAND` ("Get or set Frequency Band"), which is the BC660K-GL command used on the S31-NB; the S31-CB runs a Quectel BG95, whose band command in the common -CB/-CS manual is `AT+QCFG="band",<GSM>,<eMTC>,<NB-IoT>,<effect>`. The common manual itself shows both forms (`AT+QCFG="band",0xF,0x4,0,1` and an `AT+QBAND=<eMTC>,<NB-IoT>` example), so both may be accepted by the firmware. On a -CB part, try `AT+QCFG="band"` first, then verify with `AT+QENG="servingcell"` that the band actually changed rather than trusting the OK.

#### Step 7 — Point the sensor at your server

Set the protocol with `AT+PRO` (§2.2): **1 = CoAP, 2 = UDP, 3 = MQTT, 4 = TCP**, and the payload type as the second argument (**0 = HEX, 5 = JSON**; Type 1 ThingSpeak and Type 3 ThingsBoard are configured through the dedicated example links in the common manual §3). Set the address with `AT+SERVADDR`, plus `AT+CLIENT`, `AT+UNAME`, `AT+PWD`, `AT+PUBTOPIC`, `AT+SUBTOPIC`, `AT+MQOS` for MQTT.

#### Step 8 — Send a test uplink

Press ACT for 1–3 s, or use `AT+TDC` to shorten the interval while commissioning and restore it afterwards. `AT+LDATA` returns the last uploaded data; `AT+GETLOG` prints uplink logs (§3.23).

#### Step 9 — Set the production interval

`AT+TDC` is in seconds; §3.4: "By default, Sensor will send uplinks every 2 hours". `AT+TDC=7200` is the default; the downlink equivalent is `0x01` plus three bytes (`01 00 A8 C0` = 43200 s = 12 h).

![Network structure: S31x-CB over NB-IoT/LTE-M to the configured IoT server](https://docs.dragino.com/assets/images/image-20240611104604-2-af3b9a85f8f907230acdca35b8c3ad9d.png)

_§2.1: the sensor attaches to the operator's NB-IoT/LTE-M network, which forwards the payload to whichever server the AT configuration names — there is no gateway in the path._

### Choosing an uplink protocol: CoAP, UDP, MQTT, MQTT over TLS and TCP

`AT+PRO=a,b` is the single switch. The manual's own examples (§2.2) are the clearest summary:

| Command      | Transport | Payload | Typical use                                             |
| ------------ | --------- | ------- | ------------------------------------------------------- |
| `AT+PRO=1,0` | CoAP      | HEX     | Compact binary to a CoAP endpoint (`AT+URI1`…`AT+URI8`) |
| `AT+PRO=1,5` | CoAP      | JSON    | CoAP with the general JSON body                         |
| `AT+PRO=2,0` | UDP       | HEX     | Raw UDP to ThingsEye or a custom collector              |
| `AT+PRO=2,5` | UDP       | JSON    | Raw JSON datagrams                                      |
| `AT+PRO=3,0` | MQTT      | HEX     | Standard broker session, smallest payload               |
| `AT+PRO=3,5` | MQTT      | JSON    | Standard broker session, readable payload               |
| `AT+PRO=4,0` | TCP       | HEX     | Persistent TCP socket                                   |
| `AT+PRO=4,5` | TCP       | JSON    | Persistent TCP socket, JSON                             |

**MQTT settings (§3.3).** `AT+CLIENT` (client ID), `AT+UNAME`, `AT+PWD`, `AT+PUBTOPIC`, `AT+SUBTOPIC`, `AT+MQOS` (0–2, downlink `0x07` with one byte) and `AT+TLSMOD`.

**TLS (§3.11).** `AT+TLSMOD=0,0` disables TLS; `AT+TLSMOD=1,0` enables TLS with no authentication; `AT+TLSMOD=1,1` "perform server authentication"; `AT+TLSMOD=1,2` "perform server and client authentication if requested by the remote server". The downlink form is `0x09` + two bytes (`09 01 02` = `AT+TLSMOD=1,2`). Certificate installation is documented in the separate MQTT TLS certificate configuration page (applicable from **BG95 stack 004** and **BC660K stack 006**), where certificates are written line-by-line over the serial port with `AT+CACERT` and must be sent while the device is idle (five quick ACT presses force deep sleep). The common manual §3.4 also walks through "MQTT over TLS" step by step for brokers such as Tago.io.

**CoAP (§3.20).** For CoAP, `AT+URI1`…`AT+URI8` carry the endpoint. The manual fixes `AT+URI1=11,"i"` for -CB products and puts the endpoint URL (for example `i/13a35fbe-9515-6e55-36e8-081fb6aacf86`) in `AT+URI2`, with `AT+URI3`/`AT+URI4` for a second endpoint group. The CoAP server setup guide shows an EMQX broker with the `emqx_coap` plugin on **UDP 5683** — that UDP port must be open on the server firewall.

**DNS and IP.** `AT+IPTYPE=1` for IPv4, `AT+IPTYPE=2` for IPv6 (§3.17). `AT+DNSCFG` sets the DNS server, `AT+GDNS` toggles DNS use. Since firmware **v1.1.1** the `AT+BKDNS` command keeps a static fallback: `AT+BKDNS=1,0,3.69.98.183,1883` enables backup DNS and uses the manually set IP if the name cannot be resolved (§3.30). This addresses the common-manual FAQ "What if the signal is good but the domain name resolution fails?".

**What ships as default.** `AT+PRO` default is not printed in the S31-CB page; the -1T bundle is described as pre-pointed at ThingsEye. On a `-GE` unit, print the configuration with `AT+CFG` and record the `AT+PRO`, `AT+SERVADDR` and `AT+TDC` values before changing anything.

### Payload formats: JSON (Type 5), HEX (Type 0), ThingSpeak (Type 1) and ThingsBoard (Type 3)

The manual says the device "supports different payload type": "General JSON format payload (Type=5)", "HEX format Payload (Type=0)", "ThingSpeak Format (Type=1)" and "ThingsBoard Format (Type=3)". Two firmware milestones change the body: **since firmware V1.0.4** count mode adds a `count` field, and **since firmware V1.1.0** the **IMSI** is added.

**General JSON (Type 5) field list (§2.2.1).**

| Field                    | Example                                | Notes                                                   |
| ------------------------ | -------------------------------------- | ------------------------------------------------------- |
| `IMEI`                   | `"868508065628110"`                    | Modem IMEI                                              |
| `IMSI`                   | `"460240210507481"`                    | From firmware v1.1.0                                    |
| `Model`                  | `"S31x-CB"`                            | Fixed string on this family                             |
| `temperature`            | `25.6`                                 | °C                                                      |
| `humidity`               | `52.5`                                 | % RH                                                    |
| `interrupt`              | `0`                                    | 1 when this packet was interrupt-triggered              |
| `interrupt_level`        | `0`                                    | 0 = falling edge, 1 = rising edge                       |
| `count`                  | `0`                                    | PB15 edge count in count mode                           |
| `battery`                | `3.48`                                 | Volts                                                   |
| `signal`                 | `21`                                   | CSQ-style 0–31, or 99                                   |
| `time`                   | `"2024/12/03 03:24:54"`                | Device clock                                            |
| `latitude` / `longitude` | `0.000000`                             | 0 unless `AT+GPS=1`                                     |
| `gps_time`               | `"1970-01-01T00:00:00Z"`               | Epoch zero until a fix                                  |
| `"1"` … `"8"`            | `[24.2, 52.5, "2024-12-02T05:34:19Z"]` | Clock-log entries: temperature, humidity, sampling time |

The manual flags its own JSON quirk: the `1`–`8` keys are **arrays**, not objects — the common-manual FAQ "Why the uplink JSON format is not standard?" exists for exactly this reason. Parsers must accept that the "objects" are positional arrays.

**HEX (Type 0) frame layout.** The S31-CB page prints the layout as a field diagram; the fields and widths it shows are reproduced below, including the clock-log tail.

| Bytes | Field                    | Encoding                                                                                             |
| ----- | ------------------------ | ---------------------------------------------------------------------------------------------------- |
| 8     | `f+IMEI`                 | leading `f` then the 15-digit IMEI (`f864370064394465` = 864370064394465)                            |
| 8     | `f+IMSI`                 | leading `f` then the IMSI (`f460086860409006` = 460086860409006)                                     |
| 2     | Version                  | high byte = sensor model **`0x4a`** for S31/S31B-CB, low byte = firmware, e.g. `0x6f` = 111 → v1.1.1 |
| 2     | BAT                      | millivolts, `0x0c01` = 3073 mV                                                                       |
| 1     | Signal                   | CSQ, `0x17` = 23                                                                                     |
| 1     | Mod                      | `0x02` in the sample                                                                                 |
| 2     | DS18b20                  | optional external temperature, see below                                                             |
| 1     | PA4\_level               | 0 low / 1 high                                                                                       |
| 1     | Interrupt                | bit 0 set = interrupt uplink                                                                         |
| 1     | interrupt\_level         | 0 falling, 1 rising                                                                                  |
| 2     | adc                      | spare analog value                                                                                   |
| 4     | count                    | PB15 count, `00000032` = 50                                                                          |
| 2     | Temp                     | ÷10, sign in bit 15 (`00fd` = 25.3 °C)                                                               |
| 2     | Hum                      | ÷10 (`0308` = 77.6 %)                                                                                |
| 4     | Timestamp                | unix seconds (`6801e4d7` = 1744954583)                                                               |
| 4     | latitude                 | ×10⁻⁶ degrees                                                                                        |
| 4     | longitude                | ×10⁻⁶ degrees                                                                                        |
| 4     | gps\_timestamp           | unix seconds                                                                                         |
| 8 × n | last 1st … last 8th data | 2 B temp + 2 B hum + 4 B timestamp each                                                              |

That is **53 bytes** before the clock-log records (16 + 37 as the diagram labels it), and 53 + 8·n with `n` records. The diagram's own sample is annotated: bytes 2–5 = `0c01` → 3073 mV, `17` → 23, `02Ff ff` decomposed as DS18b20 `0x02FF`, PA4 `ff`, interrupt `00`, interrupt\_level `00`, then `0000` adc, `00000032` count = 50, `00fd` temp = 25.3 °C, `0308` hum = 77.6 %.

**ThingSpeak (Type 1) and ThingsBoard (Type 3).** Type 1 is pre-formatted for a ThingSpeak channel; Type 3 wraps the JSON in a `{"topic": "002_CB", "payload": {...}}` envelope for ThingsBoard (`topic` in the manual's sample is the device type code). Both are configured through the common manual's step-by-step ThingSpeak and ThingsBoard pages rather than by hand-editing the payload.

### Worked decoding examples for the HEX frame

These examples use only numbers printed in §2.2.2 and §2.2.1 of the manual; the arithmetic is shown so a reader can reproduce it.

#### Example 1 — temperature `0x0105`

`0x0105` = 261 decimal. Test the sign bit: `0x0105 & 0x8000 == 0`, so the value is positive. Temperature = 261 / 10 = **26.1 °C**.

#### Example 2 — temperature `0xFF3F`

`0xFF3F & 0x8000 == 0x8000`, so it is negative. Signed value = 65343 − 65536 = −193. Temperature = −193 / 10 = **−19.3 °C**. The manual's instruction is exactly this: "(FF3FH - 65536)/10 = -19.3 degrees".

#### Example 3 — humidity `0x0295`

`0x0295` = 661. Humidity = 661 / 10 = **66.1 %RH**.

#### Example 4 — battery and signal

Battery `0x0c01` = 3073 → **3073 mV**. Signal `0x17` = 23 → per the manual's CSQ table, **23 sits in the 2…30 range** ("-109 dBm… -53 dBm"); **99 means "not known or not detectable"**, i.e. not attached.

#### Example 5 — DS18B20

Positive: `0x00de` = 222 → **22.2 °C**. Negative: `0xF0AF` — "high byte 0xF0 indicates negative, low byte 0xAF = 175 → 175/10 = 17.5 → **−17.5 °C**". And the sentinel: "If the DS18B20 sensor is not connected, the hex payload is 0xFFFF and Serial port print: -409.5 ℃." Any decoder must special-case `0xFFFF`.

#### Example 6 — count and position

Count `0x00000064` = **100**. Latitude `0x015a7886` = 22 706 310 → **22.706150°**; longitude `0x06cf341e` = 114 242 590 → **114.242830°**. Timestamp `0x666A909F` = 1 718 259 871 → 13 June 2024 06:24:31 UTC (the manual tells you to feed the decimal value to an epoch converter).

#### Example 7 — the manual's own 117-byte sample

The sample string in §2.2.2 begins `f864370064394465 f460086860409006 4a6f 0c01 17 02 Ffff 00 00 00 0000 00000032 00fd 0308 6801e4d7 …`. Reading it with the table above: IMEI 864370064394465, IMSI 460086860409006, model `0x4a` (S31-CB) firmware `0x6f` (v1.1.1), battery 3073 mV, CSQ 23, DS18B20 `0xFFFF` (probe not fitted), PA4 low, not an interrupt, count 50, temperature **25.3 °C**, humidity **77.6 %**, timestamp `0x6801e4d7` = 1 744 954 583, no GPS fix (lat/long 0), followed by eight 8-byte clock-log records. That is the arithmetic a decoder must perform — and the `0xFFFF` case shows why the DS18B20 field is optional.

#### Decoder tips

* **Mask before sign-extending.** Temperature and DS18B20 both use bit 15 as the sign.
* **Divide by 10, never by 100.** The S31-CB family uses one decimal for °C and %RH.
* **Treat `signal == 99` as "no reading"**, not as a number to graph.
* **Check the payload length** before reading clock-log records: `(len - 53) / 8` must be a whole number 0–8.
* **Use the model byte** (`0x4a`) and firmware byte to route decoding; the same 53-byte shell is reused by other Dragino cellular sensors with a different model byte.

![The S31-CB HEX frame field diagram as published in §2.2.2](https://docs.dragino.com/assets/images/image-20250418141250-1-3ceb6168474a9d4e7b08c3065c5e5943.png)

_§2.2.2: the 16-byte identity block, the 37-byte live block and the optional 8-byte clock-log records. The annotated sample above is read with exactly this field order._

### AT command reference and the serial console

AT commands are reached over BLE (Dragino app) or UART TTL; §3.1 lists the configuration methods and §3.2 the serial access password. The command grammar is uniform: `AT+<CMD>?` help, `AT+<CMD>` run, `AT+<CMD>=<value>` set, `AT+<CMD>=?` read back.

| Group             | Command                                                                                                    | Purpose                                                                          |
| ----------------- | ---------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Identity          | `AT+MODEL`, `AT+DEUI`, `AT+CFG`                                                                            | Module info, device ID, dump all settings                                        |
| Network           | `AT+APN`, `AT+QSW`, `AT+QBAND`, `AT+IOTMOD`, `AT+CSQTIME`, `AT+IPTYPE`, `AT+DNSCFG`, `AT+GDNS`, `AT+BKDNS` | APN, modem power, band, RAT, attach timeout, IP version, DNS                     |
| Uplink            | `AT+TDC`, `AT+RXDL`, `AT+PRO`, `AT+SERVADDR`, `AT+GETSENSORVALUE`, `AT+LDATA`                              | Interval, receive window, protocol/payload, server, immediate read, last payload |
| Alarms            | `AT+SHTEMP`, `AT+SHHUM`                                                                                    | Temperature / humidity alarm window                                              |
| Interrupt / count | `AT+INTMOD`, `AT+CFGMOD`, `AT+EXT`                                                                         | PB15 edge mode, interrupt vs count mode, count value                             |
| Clock log         | `AT+CLOCKLOG`                                                                                              | Start second, interval minutes, records per uplink                               |
| MQTT              | `AT+CLIENT`, `AT+UNAME`, `AT+PWD`, `AT+PUBTOPIC`, `AT+SUBTOPIC`, `AT+MQOS`, `AT+TLSMOD`                    | Session and TLS                                                                  |
| CoAP              | `AT+URI1` … `AT+URI8`                                                                                      | Endpoint options                                                                 |
| GNSS              | `AT+GPS`, `AT+GTDC`, `AT+GNSST`                                                                            | On/off, interval in hours, cold-start extension                                  |
| History           | `AT+CDP`, `AT+GETLOG`, `AT+PLDTA`, `AT+PDTA`, `AT+CLRDTA`                                                  | Cached pages, uplink log, last N records, page dump, clear                       |
| Service           | `AT+FDR`, `AT+FDR1`, `AT+PWORD`, `ATZ`                                                                     | Factory reset, reset except password, password, MCU reset                        |
| Debug             | `AT+DOWNTE`, `AT+5VT`, `AT+SLEEP`                                                                          | Downlink debug mode, 5 V extension time, sleep mode                              |

**Worked session (from the manual's own examples).** `AT+TDC=?` → prints the interval; `AT+TDC=7200` → 2 h; `AT+GETSENSORVALUE` → current reading; `AT+LDATA` → last uploaded payload. Battery, signal and firmware are visible in `AT+CFG` and in every uplink.

**Console behaviour to expect.** The module sleeps between uplinks, so commands sent while it is asleep are answered slowly — the common manual FAQ "Why sometime the AT Command is slow in response?" attributes this to the module wake-up path. Persistent logging needs `AT+DOWNTE=0,1` on firmware 1.1.0+ for downstream debug text.

**The mobile app's BLE window is 60 seconds (§1.7)** and BLE is off again afterwards; if the app cannot find the device, press the button once to re-open the window.

**Reset behaviour.** `ATZ` resets the MCU only; `AT+FDR` restores all parameters to factory defaults; `AT+FDR1` does the same "except for passwords". Both are worth a note of the current `AT+CFG` before use.

### Downlink commands: the 0x00–0x13 map

Downlinks are a command code followed by a fixed number of bytes, and the manual stresses for `0x08` that "when entering the downlink payload, there must be no Spaces between bytes". The complete map printed on the S31-CB page is below.

| Code   | Length | Equivalent AT command    | Example payload    | Effect                                              |
| ------ | ------ | ------------------------ | ------------------ | --------------------------------------------------- |
| `0x01` | 3 B    | `AT+TDC`                 | `01 00 A8 C0`      | Interval 43200 s (12 h)                             |
| `0x02` | 1 B    | `AT+CFGMOD`              | `02 02`            | Count mode (1 = interrupt)                          |
| `0x03` | 3 B    | `AT+RXDL`                | `03 00 03 E8`      | Receive window 1000 ms                              |
| `0x04` | —      | `ATZ`                    | `04 FF`            | Reset MCU                                           |
| `0x05` | 3 B    | `AT+5VT`                 | `05 00 07 D0`      | 5 V on-time 2000 ms                                 |
| `0x06` | 1 B    | `AT+INTMOD`              | `06 00 00 03`      | Rising-edge trigger                                 |
| `0x07` | 1 B    | `AT+MQOS`                | `07 01`            | MQTT QoS 1                                          |
| `0x08` | 5 B    | `AT+CLOCKLOG`            | `08 01 FFFF 0F 08` | Enable, start after first packet, 15 min, 8 records |
| `0x09` | 2 B    | `AT+TLSMOD`              | `09 01 02`         | TLS with client auth                                |
| `0x0A` | 4 B    | `AT+SHTEMP` + `AT+SHHUM` | `0A 14 1E 32 50`   | T window 20–30 °C, RH window 50–80 %                |
| `0x0B` | 4 B    | `AT+EXT`                 | `0B 00 00 00 64`   | Set count to 100                                    |
| `0x10` | 2 B    | `AT+GNSST`               | `10 00 1E`         | GNSS open time 30 s                                 |
| `0x11` | 1 B    | `AT+GPS`                 | `11 01`            | GPS on                                              |
| `0x12` | 3 B    | `AT+GTDC`                | `12 00 00 18`      | GPS interval 24 h                                   |
| `0x13` | 1 B    | `AT+CSQTIME`             | `13 0A`            | Attach search window 10 min                         |
| `0x32` | 1 B    | `AT+CLRDTA`              | `32 00`            | Clear flash record                                  |

**Negative temperature in `0x0A`.** The manual gives the two's-complement rule: "65536 + temperature = FFaa … e.g. −40 °C: 65536 + (−40) = 65496 = FFD8, so send `D8` for −40 °C". To **disable** an alarm, set min = max (`AT+SHTEMP=0,0`); to watch only one bound, set the unused bound to 0 (`AT+SHTEMP=0,20`).

**Why downlinks act like commands, not messages.** The device is asleep between uplinks, so a downlink is queued at the broker or CoAP server and delivered in the receive window opened after the next uplink. Shortening `AT+TDC` temporarily during commissioning is the standard way to make a downlink land quickly.

### Alarm thresholds, count mode, the interrupt input and clock logging

**Temperature and humidity alarms (§3.16).** "On each sampling defined by `AT+CLOCKLOG=1,65535,15,8` (default 15 minutes), when the value exceeds the range, it will trigger an Alarm and immediately send an uplink." In other words the alarm is evaluated at the clock-log sampling cadence, not at the uplink cadence — a 2-hour TDC does not mean a 2-hour alarm latency. Limits are `AT+SHTEMP=min,max` (°C, the manual's example range comment mentions −40 to 125) and `AT+SHHUM=min,max`.

**Interrupt or count on PB15 (§3.8, §3.27, §3.28).** The same pin has two personalities chosen by `AT+CFGMOD`:

* `AT+CFGMOD=1` — **interrupt mode (default)**: `AT+INTMOD=0` disable, `1` both edges, `2` falling, `3` rising. An edge sends an uplink whose `interrupt` / `interrupt_level` fields say which.
* `AT+CFGMOD=2` — **count mode**: "PB15 will accumulate counts each time it is triggered", reported as the 4-byte `count` (32-bit) field from firmware V1.0.4. `AT+EXT` reads or sets the accumulator (`AT+EXT=100`), downlink `0x0B`.

**Clock logging (§3.10, §0x08).** `AT+CLOCKLOG=a,b,c,d` sets: `a` enable (0/1), `b` first sampling offset in seconds (`0…3599`, or `65535` to start after the first packet), `c` sampling interval in minutes (`0…255`), `d` records per uplink (max 32). Example from the manual: `AT+CLOCKLOG=1,65535,1,5` → record every minute, uplink the last 5 records with each TDC. **The manual's caveat:** "Users need to synchronize the server time before configuring this command. If the server time is not synchronized … the command takes effect only after the node is reset." The JSON `1`–`8` entries (and the HEY log tail) are these records; a wrong `b` produces entries stamped hours off.

**A worked clock-log sanity check.** With `c = 15` minutes and `d = 8`, the eight records span 7 × 15 = **105 minutes** of history, which is just under the 2-hour default TDC. Increase `d` or shorten `c` if you need a full two hours of history in one packet: `c = 15, d = 8` covers 105 min, `c = 15, d = 9` covers 120 min but the manual caps `d` at 32.

![Clock-log configuration example from §3.10](https://docs.dragino.com/assets/images/image-20240315141254-1-47df85d5954b0ea8fef9245801364c45.png)

_§3.10: `AT+CLOCKLOG=1,65535,1,5` — record every minute after the first packet and attach the last five records to each TDC uplink._

### GNSS on the -CB: AT+GPS, AT+GTDC and the location fields

GNSS is a **-CB feature only**. §1.2 lists "GNSS for Location Report", §6.4 confirms "this device supports GPS function and can report latitude and longitude coordinates in the uplink payload", and the JSON carries `latitude`, `longitude` and `gps_time`. The **-NB** page has none of this.

**Defaults.** The manual's payload note is blunt: "The default is `AT+GPS=0` — the GPS function is not enabled. Therefore, the GPS collection time in the following example payload does not follow the system time, and the latitude and longitude are 0." A `0.000000` fix in your dashboard is the shipped state, not a fault.

**Settings.**

* `AT+GPS=1` / `AT+GPS=0` — on / off; downlink `0x11 01` / `0x11 00`.
* `AT+GTDC=<hours>` — "when GPS is enabled, the node automatically locates and uplinks each time it passes GTDC time after activation"; downlink `0x12` + 3 bytes (`12 00 00 18` = 24 h).
* `AT+GNSST=<seconds>` — "extend the time to turn on GNSS … extended when the node is activated", e.g. `AT+GNSST=30`; downlink `0x10 00 1E`.

**Power cost.** §4's own power-analysis table lists "GSP positioning current & duration: 87.0756 mA, 44.162 seconds" — a GNSS fix is roughly an order of magnitude more charge than a sample (compare "Timed Acquisition Current & Duration: 8.78151 mA, 0.125338 s"). A daily fix at 44 s is a small but real share of the budget; a fix every uplink would not be. That is why the design separates `AT+TDC` (uplink) from `AT+GTDC` (fix).

**Indoor reality.** A GNSS fix needs sky view. A potted outdoor enclosure on a pole with a clear horizon will fix; inside a plant room it will not, and the payload will carry whatever the last fix was (or zeros). The `gps_time` field tells you _when_ the coordinates were valid, so a decoder should always present the pair with its timestamp rather than as a live position.

### Battery life: a worked power budget

§4 gives the measured current profile for the family (per protocol, per sample, GPS) and two worked AI-driven examples: one for the CB (BG95) and one for the CS (solar) build. The numbers below are the §4 table for **CB devices** as printed, used with the manual's own scenario: "acquisition every 120 minutes, launch once, GPS positioning once a day, 15 minutes timed acquisition once".

| Activity          | Current    | Duration   | Charge per event (mA·s) |
| ----------------- | ---------- | ---------- | ----------------------- |
| Sleep             | 19.618 µA  | continuous | 0.0196 × elapsed s      |
| Sampling          | 20 mA      | 10 s       | 200                     |
| UDP tx/rx         | 58 mA      | 36 s       | 2088                    |
| MQTT tx/rx        | 63 mA      | 41 s       | 2583                    |
| TCP tx/rx         | 62 mA      | 41 s       | 2542                    |
| GNSS fix          | 87.0756 mA | 44.162 s   | 3845                    |
| Timed acquisition | 8.78151 mA | 0.125338 s | 1.10                    |

**Worked example — MQTT at 2-hour TDC with one GNSS fix per day (assumptions stated).** Take one day = 86 400 s, 12 uplinks, 12 samples, 1 fix.

1. Sleep charge = 19.618 µA × 24 h = **0.4708 mAh**.
2. Sampling = 12 × 200 mA·s ÷ 3600 = **0.667 mAh**.
3. MQTT uplinks = 12 × 2583 ÷ 3600 = **8.61 mAh**.
4. GNSS = 1 × 3845 ÷ 3600 = **1.07 mAh**.
5. Timed acquisitions (if enabled at 15 min) ≈ 96 × 1.10 ÷ 3600 = **0.03 mAh**.
6. Daily total ≈ 0.47 + 0.67 + 8.61 + 1.07 + 0.03 = **10.85 mAh/day**.

At an 8500 mAh pack with **<1 %/year self-discharge** per §1.3 (≈ 0.23 mAh/day at 8500 mAh; §4's AI prompt instead says `<2%/year`, see conflict 14), usable energy is not 8500 mAh — the manual's AI example asks the reader to add the self-discharge term; assume 80 % usable to be conservative → 6800 mAh. Then **6800 ÷ (10.85 + 0.23) ≈ 614 days ≈ 1.7 years** at MQTT and 2-hour uplinks. With **UDP** (2088 mA·s): 12 × 2088 ÷ 3600 = 6.96 mAh → ≈ 10.85 − 8.61 + 6.96 = 9.2 mAh/day → ≈ 720 days. With **TCP** (2542 mA·s) ≈ 8.47 mAh → daily ≈ 10.7 → ≈ 620 days. These are worked estimates with stated assumptions (80 % usable, one fix/day, no alarm uplinks, 2-hour TDC) — the manual itself does not print a single "years" figure for the CB; it prints a table and an AI prompt to generate one per scenario.

**What moves the number most.** Uplink count: doubling TDC to 4 h roughly halves the dominant term. Alarm uplinks: every threshold crossing adds a full tx/rx cycle. GNSS: 24 h `AT+GTDC` is the default design; per-uplink fixes would add \~12 × 1.07 = 12.8 mAh/day and roughly halve the life.

**The -CS (solar) build (§4).** The -CS profile lists "sleep current: 50.409 µA" and a 3000 mAh Li-ion pack; the manual instructs the same AI calculation with that profile. §6.3 says that if "the LED does not light up when you press the button" on a solar model "it may be because the battery has entered protection mode" — expose the panel to direct sunlight to reactivate. That protection behaviour belongs to the Li-ion build, not the primary-cell -CB.

### Deployment scenarios

**Greenhouse or cold store (S31-CB with 3 m probe).** Mount the body on a shaded wall and run the 3 m probe into the crop canopy or the cold-room return. Clock-log at 15 min with `d = 8` gives 105 minutes of history in each 2-hour uplink, which is enough to see a cold-store defrost cycle without changing TDC. Use the `AT+SHTEMP` alarm for a door-left-open excursion; it is evaluated at the 15-minute sampling cadence.

**Server room or telecom cabinet (S31B-CB).** The internal probe is the right choice where the ambient you care about is the ambient the radio sits in and where a cable would be a trip hazard or a penetrant. Rack-top mounting, 15-minute `AT+CLOCKLOG`, alarm bands set 2 °C inside the facility's own threshold so the alarm arrives before the facilities system does.

**Tank or borehole headworks (S31B-NB, NB-IoT only).** Where LTE-M is not deployed but NB-IoT is, the BC660K build covers the same measurement. Band-lock with `AT+QBAND` to the operator's band (`AT+QBAND=1,20` style) to cut attach time; set `AT+CSQTIME=10` for weak sites.

**Mobile or trailer asset with location (S31-CB + GNSS).** Enable GNSS with a daily fix: location arrives in the same JSON/HEX uplink with `gps_time`, so no second telemetry path is needed.

**Cold-chain proof-of-excursion.** Count mode on PB15 (`AT+CFGMOD=2`) is not needed for temperature but is used as a door-open counter when a reed switch is wired to the interrupt input; the count is then validated against the temperature peak.

### Commissioning checklist and acceptance testing

#### Checklist before leaving site

1. SIM fitted with power off; IMSI visible in the console; APN set with `AT+APN`.
2. `AT+IOTMOD` matches the network (1 NB-IoT, 0 LTE-M, 2 both); `AT+QBAND` or `AT+QCFG="band"` locked where coverage is weak; `AT+CSQTIME` extended if needed.
3. `AT+PRO` and `AT+SERVADDR` (plus MQTT topic/credentials, or CoAP URI) match the server; a test uplink is decoded by the receiver.
4. `AT+TDC` set to production value; `AT+CLOCKLOG` set if history is required; alarm bands set (`AT+SHTEMP`, `AT+SHHUM`); `AT+GPS`/`AT+GTDC` set if location is required.
5. `AT+CFG` captured to the work order before the cover is closed.
6. Button test: 1–3 s gives one blue blink and one uplink; 5 presses gives the 5 s red LED and deep sleep.

#### Acceptance tests (pass/fail)

* **Attach:** `AT+CSQ` first field between 2 and 31 (99 = fail); `AT+QENG="servingcell"` shows a band that the device supports.
* **Payload:** one uplink decodes to the expected field set; `temperature` and `humidity` are within a sanity window (e.g. −20…60 °C, 5…98 % RH) and `battery` is above 3.4 V on a fresh pack.
* **Interval:** two consecutive uplinks arrive `AT+TDC` seconds apart ± the transmit duration; the device is back in IDLE/sleep between them.
* **Downlink:** a `01 …` TDC downlink changes the observed interval; a `0A …` alarm downlink produces an immediate uplink when the threshold is crossed.
* **Clock log:** eight records decode with monotonically spaced timestamps covering the configured window.
* **GNSS (CB only):** after enabling, `gps_time` advances and latitude/longitude are non-zero with plausible decimals.
* **Battery delta:** measured pack voltage falls by no more than the worked budget predicts over 48 h.

### Troubleshooting

| Symptom                                               | Likely cause                                                                                    | Fix                                                                                                                                                         |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AT+CSQ` returns 99,99; signal 99 in the payload      | Not attached: wrong SIM type, APN, band, antenna, or attach window too short                    | Check IMSI is readable (§6 of the common manual), set `AT+APN`, extend `AT+CSQTIME`, lock the band with `AT+QBAND`/`AT+QCFG="band"`, check the antenna path |
| No IMSI shown                                         | SIM inserted with power on, wrong direction, or not seated                                      | Power off (remove JP2), re-seat the nano-SIM per §1.8.4, power on                                                                                           |
| No LED response on a solar model                      | Battery protection mode                                                                         | Expose the solar panel to direct sunlight (§6.3)                                                                                                            |
| AT commands are slow to answer                        | Module is asleep between uplinks                                                                | Wait for the wake/attach window; this is expected behaviour (common-manual FAQ)                                                                             |
| Attach takes many minutes and then fails              | Multi-band scan on both RATs                                                                    | `AT+IOTMOD` to one RAT, `AT+QBAND`, `AT+CSQTIME=10`                                                                                                         |
| Uplink reaches the server but the JSON will not parse | The `1`–`8` entries are arrays, not objects (common-manual FAQ)                                 | Parse positionally: `[temperature, humidity, timestamp]`                                                                                                    |
| DNS fails while signal is good                        | Name resolution blocked/slow                                                                    | `AT+BKDNS=1,0,<ip>,<port>` static fallback DNS, or use an IP in `AT+SERVADDR`                                                                               |
| Downlink never arrives                                | Device asleep; downlink queued outside the receive window                                       | Shorten `AT+TDC` temporarily; verify `AT+RXDL` window and that the downlink matches the byte lengths in the 0x00–0x13 table                                 |
| Alarm never fires                                     | Alarm window set to min = max (disabled) or sampling not reached                                | Set `AT+SHTEMP=min,max` with min < max; verify `AT+CLOCKLOG` sampling interval                                                                              |
| DS18B20 shows −409.5 °C or 0xFFFF                     | No DS18B20 connected                                                                            | Expected sentinel; ignore or decode as "not fitted"                                                                                                         |
| Clock-log timestamps are wrong                        | Server time was not synchronised before `AT+CLOCKLOG` was set                                   | Reset the node after time sync, or set `AT+CLOCKLOG` after the first successful uplink                                                                      |
| Battery drains much faster than the budget            | GNSS every uplink, very short TDC, many alarm uplinks, or the modem left powered after `AT+QSW` | `AT+GTDC` daily, raise `AT+TDC`, check `AT+GPS`, toggle `AT+QSW` off                                                                                        |
| Device will not respond at all                        | SW1 in ISP (upgrade) position                                                                   | Move SW1 to Flash; ISP "won't have any signal … firmware won't run" (§1.8.2)                                                                                |
| BLE invisible after configuration                     | 60-second inactivity timeout                                                                    | Press the button once to reopen the BLE window                                                                                                              |

### Frequently asked questions

**Does the S31-CB work on LoRaWAN?** No. It is an NB-IoT/LTE-M device on the BG95-NGFF. Use the S31-LB/LS for LoRaWAN — different firmware, different radio, different guide.

**What is the difference between S31-CB and S31B-CB?** Only the probe mounting (§1.9): S31-CB has a 3 m cabled SHT31, S31B-CB has the SHT31 installed inside the enclosure. Same radio, payload and order suffix.

**S31-CB or S31-NB?** -CB is NB-IoT **and** LTE-M on the BG95-NGFF and includes GNSS. -NB is NB-IoT only on the BC660K-GL with no GNSS; it is cheaper and sleeps at 10 µA instead of 14 µA.

**Which SIM do I need?** A **NB-IoT or LTE-M** SIM from an operator or MVNO (the 1NCE APN is `iot.1nce.net`). A normal phone SIM is not the same product (§2.1 of the common manual).

**What is the default uplink interval?** 2 hours (`AT+TDC=7200`). `AT+TDC=?` returns the current value. Set it in seconds; downlink `0x01` takes three bytes.

**What is the payload format by default?** The manual lists JSON (Type 5), HEX (Type 0), ThingSpeak (Type 1) and ThingsBoard (Type 3), selected together with the transport via `AT+PRO=a,b`. Print `AT+CFG` to see what a `-GE` unit was shipped with.

**How do I change the payload from JSON to HEX?** `AT+PRO=3,0` for MQTT+HEX (or the matching protocol number: 1 CoAP, 2 UDP, 4 TCP).

**Why are my JSON keys `1`–`8` arrays?** That is the documented clock-log form: each entry is `[temperature, humidity, timestamp]`. The common manual has an FAQ entry for this exact quirk.

**How many clock-log records fit in one uplink?** `AT+CLOCKLOG` parameter `d` allows up to 32; the JSON example shows eight, and each HEX record is 8 bytes.

**Can I alarm on temperature without waiting for the 2-hour TDC?** Yes — the alarm is evaluated at the clock-log sampling cadence (default 15 minutes) and "immediately sends an uplink" when the threshold is crossed.

**Does it report location?** On the -CB only, and only after `AT+GPS=1`. Default is off with latitude/longitude 0. Set a daily interval with `AT+GTDC=24`.

**How do I put it into deep sleep, and how do I wake it?** Five presses on ACT → red LED solid 5 s → deep sleep. A >3 s press activates the device again (green blink 5×, OTA window 12 s, then attach).

**What antenna does it need?** The box includes one external antenna (§8); the SMA connector is shown in §1.8's pin drawing. Dragino publishes band-specific antenna options, and the manual's troubleshooting checklist asks you to check the antenna path first when CSQ is 99.

**What is the S31-CB2 in the price list?** A workbook-only SKU on 18 December 2026 that is not described on the S31-CB manual page; ask the retailer what it changes before ordering.

### Downloads and technical documents

| Resource                                 | Link                                                                                                                                                                                                                                                     | Purpose                                                                        |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| S31-CB / S31B-CB documentation page      | [https://docs.dragino.com/docs/NB-IoT/temperature-humidity-sensors/s31-cb/](https://docs.dragino.com/docs/NB-IoT/temperature-humidity-sensors/s31-cb/)                                                                                                   | Primary source for this guide (§1–§9, figures, payload tables, downlink map)   |
| S31-NB / S31B-NB documentation page      | [https://docs.dragino.com/docs/NB-IoT/temperature-humidity-sensors/s31-nb/](https://docs.dragino.com/docs/NB-IoT/temperature-humidity-sensors/s31-nb/)                                                                                                   | The BC660K-GL NB-IoT-only sibling                                              |
| -CB & -CS general configuration          | [https://docs.dragino.com/docs/NB-IoT/general-configuration/cb-cs-models-nb-iot-lte-m/](https://docs.dragino.com/docs/NB-IoT/general-configuration/cb-cs-models-nb-iot-lte-m/)                                                                           | APN table, attach checklist, band lock, server guides, network troubleshooting |
| -NB & -NS general configuration          | [https://docs.dragino.com/docs/NB-IoT/general-configuration/nb-ns-models-nb-iot/](https://docs.dragino.com/docs/NB-IoT/general-configuration/nb-ns-models-nb-iot/)                                                                                       | `AT+QBAND` band table and `AT+QENG=0`, mobile-network troubleshooting          |
| Signal issue CSQ 99,99                   | [https://docs.dragino.com/docs/NB-IoT/faqs/signal-issue-csq9999/](https://docs.dragino.com/docs/NB-IoT/faqs/signal-issue-csq9999/)                                                                                                                       | The four-step attach checklist                                                 |
| Specify NB-IoT band                      | [https://docs.dragino.com/docs/NB-IoT/faqs/specify-nb-iot-band/](https://docs.dragino.com/docs/NB-IoT/faqs/specify-nb-iot-band/)                                                                                                                         | Band-lock procedures for BC95-G and BC660K families                            |
| NB-IoT deployment bands                  | [https://docs.dragino.com/docs/NB-IoT/faqs/nb-iot-deployment-bands-operator-list/](https://docs.dragino.com/docs/NB-IoT/faqs/nb-iot-deployment-bands-operator-list/)                                                                                     | Operator/band reference charts                                                 |
| MQTT TLS certificate configuration       | [https://docs.dragino.com/docs/NB-IoT/network-communication-cloud-integration/mqtt-tls-certificate-configuration-for-nb-cb/](https://docs.dragino.com/docs/NB-IoT/network-communication-cloud-integration/mqtt-tls-certificate-configuration-for-nb-cb/) | `AT+CACERT` line-by-line certificate upload (stack 004/006+)                   |
| CoAP server setup guide                  | [https://docs.dragino.com/docs/NB-IoT/network-communication-cloud-integration/coap-server-setup-guide/](https://docs.dragino.com/docs/NB-IoT/network-communication-cloud-integration/coap-server-setup-guide/)                                           | EMQX CoAP/MQTT bridge on UDP 5683                                              |
| Dragino NB-IoT/LTE-M product list        | [https://docs.dragino.com/docs/NB-IoT/](https://docs.dragino.com/docs/NB-IoT/)                                                                                                                                                                           | Index of all -CB/-CS/-NB/-NS documentation                                     |
| Battery and power analysis               | [https://docs.dragino.com/docs/FAQs/battery-life-calculation/](https://docs.dragino.com/docs/FAQs/battery-life-calculation/)                                                                                                                             | The calculator and the §4 AI prompt                                            |
| Decode examples (AI prompt / calculator) | [https://www.dragino.com/](https://www.dragino.com/)                                                                                                                                                                                                     | Product pages and firmware archives                                            |
| Dragino Support                          | [mailto:support@dragino.com](mailto:support@dragino.com)                                                                                                                                                                                                 | Monday–Friday 09:00–18:00 GMT+8                                                |

### References and validation

**Sources read on 27 December 2026.** The Dragino documentation pages `https://docs.dragino.com/docs/NB-IoT/temperature-humidity-sensors/s31-cb/` and `.../s31-nb/` in full (§1 to §9), the -CB/-CS and -NB/-NS general configuration pages (attach, band lock, server guides, troubleshooting), the CSQ 99,99 FAQ, the band-specification FAQ and the MQTT TLS certificate page. Prices: the OpenELAB 18 December 2026 retailer comparison workbook, S31 rows.

**What was checked.** Every number above was copied from the page cited in the section that uses it: sensor ranges and accuracies (§1.3), band tables (§1.2 and §1.3 verbatim), power figures (§1.3, §4), the HEX field order and widths against the §2.2.2 field diagram (16-byte identity block + 37-byte live block + 8-byte records = 53 + 8n bytes), the arithmetic of examples 1–7 (0x0105 → 26.1 °C; 0xFF3F → −19.3 °C; 0x0295 → 66.1 %; 0x0c01 → 3073 mV; 0xF0AF → −17.5 °C; 0x015a7886 → 22.706150°), the downlink byte lengths (each is "command + N bytes" from §3), the alarm two's-complement rule (−40 → `D8`), and the battery budget arithmetic (recomputed line by line).

**Conflicts and gaps in the official sources, flagged for the reader.**

1. **Module name** — the S31-CB page says **BG95-NGFF**; the shared -CB/-CS configuration page says the models "use the same NB-IoT Module **BG95-M2**". Both are Quectel BG95 family; confirm which variant your unit carries with the Quectel revision command.
2. **Duplicated band line** — §1.2's feature list prints the LTE-M band list twice. The NB-IoT band list in §1.3 (which includes B17, B70, B85) is longer than the §1.2 NB-IoT feature line.
3. **Supply voltage** — 2.6 \~ 3.6 V on the -CB page, 2.1 \~ 3.6 V on the -NB page, for the same 8500 mAh chemistry.
4. **`CB2` SKUs in the workbook** — `S31-CB2-GE` / `S31-CB2-1T` / `S31-CB2-IT` appear in the December 2026 comparison but not on the S31-CB documentation page; no specification, payload or band change is published.
5. **`-CS` part number** — §1.2 mentions the -CS build and §4 gives its power profile, but §7 lists no `-CS` order code; the workbook does (`S31-CS-GE`).
6. **`AT+SHTEMP` example mixes alarm directions** — `AT+SHTEMP=0,30` is described as ">30 °C" while `AT+SHTEMP=20,0` is "<20 °C"; the manual's own note clarifies that 0 means "unused bound", so a single-bound window is `min,max` with one side 0.
7. **Default `AT+PRO` / default server** — not printed on this page; the -1T bundle is "pre-configured to ThingsEye" but the `-GE` default protocol and address must be read from `AT+CFG`.
8. **JSON is not standard JSON typing** — the `1`–`8` entries are arrays; the common manual acknowledges the quirk in its FAQ.
9. **No IP rating and no datasheet PDF** — the page publishes neither an IP rating nor a static datasheet link ("Download PDF" is a print button on the documentation center). Dimensions, weights, band tables, power table and the field diagram are the only mechanical/electrical data published.
10. **GNSS on -CB only** — the -NB page's feature list has no GNSS bullet; do not assume the S31-NB reports location.
11. **`AT+GTDC` default and GNSS timing** — the page gives the command and an example (24 h) but not a shipped default; the payload note confirms `AT+GPS=0` is the shipped state.
12. **The alarm evaluation cadence** — §3.16 ties it to the clock-log sampling interval, whose factory value the page describes only through the example `AT+CLOCKLOG=1,65535,15,8`; verify with `AT+CLOCKLOG=?`.
13. **`AT+QBAND` vs `AT+QCFG="band"`** — the S31-CB AT list prints the BC660K-style `AT+QBAND` although the -CB build is a Quectel BG95, and the shared -CB/-CS manual uses `AT+QCFG="band"` (with an `AT+QBAND` example also shown). Prefer `AT+QCFG="band"` on a -CB unit and confirm the result with `AT+QENG="servingcell"`.
14. **Self-discharge rate** — §1.3 gives the Li-SOCl₂ pack as "<1 % / Year @ 25°C" while §4's CB AI prompt says to assume "self-discharge <2%/year". The budget in this guide uses the §1.3 figure of 1 %/year and states that choice.
15. **-CS battery capacity in §4** — the sentence that introduces the CS example says "Battery capacity is 8500 mAh", but §1.3 and the rest of the §4 CS profile describe the -CS (solar) build as a 3000 mAh Li-ion pack. Treat 3000 mAh as the -CS figure and 8500 mAh as the -CB/-NB Li-SOCl₂ figure.

**Source review date: 27 December 2026.** No hardware testing was performed; all values should be confirmed against the current Dragino documentation before procurement or deployment.

**Related OpenELAB guides:** [Dragino documentation hub](./) · [Dragino S31 / S31B-LB LoRaWAN temperature and humidity sensor](dragino-s31-s31b-temperature-humidity-sensor.md) · [Dragino LHT65N temperature and humidity sensor](dragino-lht65n-lht65s-temperature-humidity-sensor.md) · [Dragino D20 / D20S / D22 / D23 temperature sensor](dragino-d20-d22-d23-temperature-sensor.md) · [Dragino SE01 soil moisture and EC sensor](dragino-se01-soil-moisture-ec-sensor.md) · [Dragino SN50v3 sensor node](dragino-sn50v3-generic-sensor-node.md) · [Dragino CPL03-CB pulse and dry-contact sensor](dragino-cpl03-nb-iot-pulse-contact.md) · [AIoT documentation overview](../aiot-wiki-home-page.md)
