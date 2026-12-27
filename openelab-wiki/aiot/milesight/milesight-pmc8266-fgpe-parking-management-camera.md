---
description: >-
  Milesight PMC8266-FGPE AI 5G parking management Pro Bullet Plus camera guide:
  4K, 3.6–10 mm zoom, 65 m IR, 100-space occupancy, LPR, violation detection,
  5G/4G, GNSS, storage, PoE/DC power, commission
keywords:
  - Milesight PMC8266-FGPE
  - PMC8266-FGPE
  - AI 5G Parking Management camera
  - PMC8266 datasheet
  - parking management camera
  - outdoor parking camera
  - LPR parking camera
  - parking occupancy camera
  - parking violation detection
  - Milesight 5G parking
  - 4K parking camera
  - 65m Smart IR
  - PMC8266 manual
  - IP67 IK10 camera
  - parking MQTT report
  - PoE parking camera
  - MIL-PMC8266-FPE
  - AI parking analytics
  - OpenELAB wiki
  - smart parking
---

# Milesight PMC8266-FGPE AI 5G Parking Management Pro Bullet Plus Camera: Outdoor Parking Occupancy, L

{% hint style="info" %}
**The Milesight PMC8266-FGPE is an outdoor 4K parking-management bullet camera with a 5G/4G/3G cellular modem, GNSS, a 3.6–10 mm motorized lens, 65 m Smart IR, IP67 and IK10 protection, 100-space occupancy analytics, plate recognition and parking-violation detection. The official page and datasheet use PMC8266-FGPE; the retailer workbook lists MIL-PMC8266-FPE.**
{% endhint %}

### What this camera is — and what it is not

The **PMC8266-FGPE** is a parking-operation camera. It is designed to look at outdoor parking bays, car parks, loading zones and access roads, count occupancy, read plates, detect violations and send events or periodic reports to a parking platform. It is a 4K AI security camera with cellular backhaul, but its differentiators are the parking analytics, long-range IR, rugged enclosure and embedded junction-box installation options.

| Not this                                              | Consequence                                                                                                                       |
| ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| A barrier or payment system                           | The camera detects and reports; gate control, tariff calculation, payment and enforcement need separate systems and permissions.  |
| A LoRaWAN camera                                      | It uses 5G/4G/3G and local IP protocols; it is not a LoRaWAN endpoint.                                                            |
| A wireless-only power device                          | PoE 802.3af or 12 VDC is required; 5G is data backhaul.                                                                           |
| A general-purpose wide-area overview                  | The lens is motorized 3.6–10 mm and the mounting should be chosen for the parking zone; a separate overview camera may be needed. |
| A guaranteed LPR system at any range                  | Plate recognition depends on pixels, angle, lighting, speed, occlusion, jurisdiction and firmware.                                |
| A certified fall-protection or traffic-control device | The bracket and mounting must be engineered for the site; the camera is not a barrier or a safety device.                         |

### Model-code conflict and variant checks

The retailer workbook row 53 uses **MIL-PMC8266-FPE**. The reviewed Milesight product page and datasheet use **PMC8266-FGPE**. This is a material purchasing conflict: the retailer string is not the official model code and should not be copied into an order without confirmation. Confirm the exact camera code, cellular regional variant, lens/zoom configuration, accessory set and licence/firmware edition with the distributor.

The reviewed product page also references the **PMC8266-FGPE** as the AI 5G parking-management model and lists parking occupancy up to **100 spaces**, LPR up to **6 spaces** on the current page, and parking violation detection in **two zones** with multiple vehicles. The generic intelligent-traffic manual is older/generic and describes up to **four spaces** with LPR in section 4.7.5. Keep that conflict visible: the current model page/datasheet supports six in the reviewed materials, but a site that depends on more than four should obtain written confirmation for the ordered firmware.

### Imaging, optics, zoom and low-light design

The camera uses a **1/1.8″ progressive CMOS** sensor with **4K 3840 × 2160 at up to 30 fps**. The motorised **3.6–10 mm** lens has aperture **F1.4** and field of view approximately **H116°–48°, D134°–55°, V65°–27°**. The minimum illumination is documented at **0.009 lux at F1.4**, with **0 lux B/W with IR on**. WDR is **120 dB** and the shutter range is **1/100000–1 s**.

| Parameter     | Documented value                          | Design implication                                                                               |
| ------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Resolution    | 3840 × 2160, 30 fps                       | 4K is useful for plates across a wide parking field, but bitrate and storage rise sharply.       |
| Sensor        | 1/1.8″ progressive CMOS                   | Good low-light potential; the scene lighting and exposure still dominate.                        |
| Lens          | 3.6–10 mm motorized, F1.4                 | Set the wide end for area coverage or the long end for plate detail; do not expect both at once. |
| Field of view | H116°–48°, D134°–55°, V65°–27°            | Check the far bay and near bay at the chosen zoom; parallax and plate angle change with height.  |
| IR            | Up to 65 m Smart IR                       | Useful for night occupancy, but a bright plate can bloom; use exposure and angle tests.          |
| WDR           | 120 dB                                    | Helps with shadow and headlights; direct glare can still defeat recognition.                     |
| Streams       | Three                                     | Choose the main stream for recording/analytics and lower streams for live view.                  |
| Compression   | H.265+/H.265/H.264+/H.264/MJPEG           | Match the VMS and confirm the actual codec support at the chosen bitrate.                        |
| Bitrate       | 16 kbps–16 Mbps                           | The upper end is not a cellular service guarantee.                                               |
| Privacy / ROI | Up to 28 privacy masks; up to 8 ROI areas | Mask private windows/doors; use ROI for quality or analytics only after checking pixel density.  |

The product page highlights a **4K starlight sensor** and **65 m Smart IR**. Those are useful features, but parking recognition should be designed around the plate or vehicle's pixel footprint. Wide-angle 3.6 mm coverage of a 100-space lot may make individual plates too small; a narrower 10 mm view can read plates but reduces the number of spaces in one image. Use multiple cameras, mount closer to the row, or separate occupancy and LPR into different views. Record the actual pixel height of a plate at the far bay during acceptance.

### Parking analytics: occupancy, LPR and violations

The reviewed materials document:

| Function                    | Documented capability                                                                | Commissioning caution                                                                                                  |
| --------------------------- | ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| Parking occupancy           | Up to 100 spaces on the current product page/datasheet                               | Confirm the maximum for the installed firmware and the actual scene; the maximum is not a license to skip a site test. |
| Parking detection with LPR  | Up to 6 spaces on the current page/datasheet; generic manual says 4 in section 4.7.5 | Treat the difference as an official-source conflict; obtain written confirmation for the ordered build.                |
| Parking violation detection | Up to 2 zones, each supporting multiple vehicles                                     | Define dwell time, zone geometry and exclusion areas; verify the event definition.                                     |
| Accuracy claim              | >98%                                                                                 | Manufacturer claim; test local plates, lighting, rain, night and obstructed vehicles.                                  |
| Reporting                   | Triggered and interval reports                                                       | The receiver must deduplicate and monitor last-seen time; interval reports are not the same as a state-change event.   |
| Attributes                  | Plate and vehicle-related attributes as documented in the parking analytics          | Confirm the exact fields in the current firmware; do not assume every attribute is available in every region.          |

The manual's parking settings include sensitivity **1–10** with a default of **5**, area names of **1–10 letters/digits**, planned spaces **1–99**, horizontal/vertical distribution, numbering scheme, a maximum of **100 spaces** and a minimum recognition pixel size of **90 × 50 at 8 MP**. Not every one of these limits applies unchanged to the 4K model or the installed firmware; they are useful evidence of the configuration model and should be matched against the current UI. The JSON report formats for triggered and interval reports are documented in the manual; capture the actual output before building an integration.

Parking violation detection is not the same as occupancy. A violation zone may detect a vehicle stationary or dwelling in a prohibited area for a configured time, or a vehicle in a reserved/accessible bay without the expected eligibility. The camera can report the event, but it cannot determine whether a vehicle is authorised to use a bay unless the platform correlates the plate with a permit list. Define the rule, the dwell threshold, the time zone, the evidence image and the appeal/human-review process before going live.

### Cellular, GNSS, network and protocols

The camera supports **5G/4G/3G** with **one Nano SIM** and GNSS (GPS/GLONASS/BeiDou/Galileo). The product page/datasheet lists cellular bands; confirm the regional model and antenna kit rather than assuming a global band set. GNSS is useful for commissioning and asset location, not for parking detection. The Ethernet port is **1 × RJ45 10/100 Mbps**; power is **PoE 802.3af or DC 12 V ±10%**. The audio interface is **1/1**, alarm I/O **1/1**, and the camera supports two-way audio, G.711/AAC/G.722/G.726.

Network and storage features documented in the reviewed material include microSD/SDHC/SDXC up to **256 GB**, NAS (NFS/SMB/CIFS), ANR, HTTP/HTTPS, TCP, MQTT, RTSP/RTMP and related protocols. ONVIF Profile G/S/T and a camera API are listed by Milesight; confirm the exact profile and firmware with the VMS vendor. A 4K stream over a congested cellular link is a planning hazard: use a lower-resolution live stream, event-driven main-stream recording, H.265 where the VMS supports it, and a realistic bitrate/retention calculation. Do not size a 100-space lot from a 5G logo alone.

### Mounting, power, enclosure and installation accessories

The camera is a **320 × 134 × 126 mm** bullet, **320 × 134 × 208 mm with antennas**, weight **1650 g**. The body is **IP67** and the product page also states **IK10**; the datasheet lists **4 kV surge protection**. Operating temperature is **−40 to 60 °C**, humidity **0–95% non-condensing**. The quoted warranty is **3/5 years** depending on the sales programme; verify the quotation.

Power consumption is documented as **min 5.22 W DC / 6.28 W PoE** and **max 11.22 W DC / 12.91 W PoE**. Confirm that the PoE source and cable support the actual maximum with IR and heater/load conditions, not just the minimum. The camera has a clamshell/integrated junction-box design and is shown with an integrated cable-management bracket. Documented accessories include:

| Accessory                   | Purpose               | Installation check                                                          |
| --------------------------- | --------------------- | --------------------------------------------------------------------------- |
| A02 V2 pole mount           | Pole mounting         | Confirm pole diameter, band fixings, wind load and cable entry.             |
| A03 external corner bracket | Corner mounting       | Check the wall corner geometry, pull-out strength and field of view.        |
| A62 junction box            | Protected connections | Use the correct gasket, glands and drainage; do not leave spare ports open. |

The unit is designed for outdoor parking, but outdoor does not mean “install and forget”. Aim the camera away from direct low sun, wet-road reflection and headlights. Keep the antenna clear of metal and check the polarisation and spacing. Use a drip loop, seal connector faces and avoid a mounting height that lets a canopy or roof box obscure plates. The lens should have a maintenance path for cleaning, because dust, pollen and salt can reduce contrast and plate legibility within weeks.

### First access, Web GUI and storage

The reviewed intelligent-traffic manual uses default IP **192.168.5.190**. First login is **admin** with a custom password; change it immediately and record the owner. The Web GUI includes live view, playback, storage, network, event/parking, audio and system pages. The camera is typically integrated through the parking platform (HTTP/TCP/MQTT) and/or a VMS (RTSP/ONVIF). Verify both paths separately: a successful live view does not prove that parking events are reaching the platform.

Storage planning should cover:

1. **MicroSD** — format in the camera, use a surveillance-grade card, and monitor free space.
2. **NAS** — confirm protocol, share permissions, network route and write performance.
3. **ANR** — verify that the camera can record locally during a network outage and restore the missing recordings as documented.
4. **Cloud/platform** — define retention, image/video access, export and deletion rights.

Keep the camera clock accurate. Parking timestamps and dwell calculations are only as good as the time source. Use NTP from a trusted server and confirm the time zone and daylight-saving rule. Record a test event before and after a clock change, and monitor for drift after a reboot.

### Site design and acceptance

The camera should be mounted so that the parking row is seen at a consistent angle and the plate is large enough. At a large site, use a site plan to map each camera's coverage, space numbering, plate approach direction, field of view and the nearest obstruction. Check night illumination, rain, glare, tree shade and parked vans that hide adjacent bays. Decide whether the camera is responsible for occupancy, LPR, violation detection or all three; adding functions increases configuration and acceptance work.

Acceptance should include:

1. A day/night wide view and a zoomed view of the furthest and nearest plate.
2. Each occupancy area with a real vehicle and an empty bay.
3. Plate recognition for local plate styles, including dirty/damaged and angled plates.
4. A valid and a non-valid vehicle in a violation zone, with the dwell-time boundary tested.
5. A triggered report and a periodic report captured from the real endpoint.
6. Playback, SD/NAS recording, ANR and export.
7. A reboot, network loss and recovery test.
8. Confirmation of the exact model code, firmware, cellular band, IMEI, SIM ICCID, APN, antenna, camera height and mounting bracket.

### Ordering and integration checklist

Before purchase or deployment, confirm:

* Official model **PMC8266-FGPE** and not the workbook typo **MIL-PMC8266-FPE**.
* Cellular regional variant, antenna set and operator/band support.
* PoE/DC supply and maximum power budget, plus A02/A03/A62 accessories if needed.
* Current firmware's occupancy, LPR and violation limits; specifically resolve the 4-vs-6 LPR-space documentation conflict.
* Platform event schema, report interval, MQTT/HTTP/TCP support and authentication.
* microSD/NAS capacity and retention; ANR behaviour.
* Privacy masks, site signage, access control and data-retention obligations.

### Camera architecture, imaging pipeline and analytical scope

**The official model is PMC8266-FGPE.** The retailer workbook row 53 lists MIL-PMC8266-FPE; the reviewed product page and datasheet use PMC8266-FGPE. Treat the retailer string as an unconfirmed alias until the supplier confirms it in writing. The camera is a 4K outdoor parking-management bullet with 5G/4G/3G cellular, GNSS, a 3.6–10 mm motorised lens, 65 m Smart IR, IP67 body, IK10 claim, PoE 802.3af or 12 VDC, microSD up to 256 GB, NAS, ANR, audio/alarm I/O, ONVIF Profile G/S/T and an API.

**A network security camera has two data planes.** The live-view path carries video for monitoring and recording; the event path carries analytics metadata, snapshots, alarms and integrations. A deployment can look healthy on the video wall and still fail every automation rule because the analytical region, schedule, object class, minimum pixel size or report destination is wrong. Commission the stream, analytics and event transport separately, then prove the complete path with a controlled vehicle, person or object. Do not assume that a higher resolution or a wider lens improves recognition: target pixels, mounting angle, lighting, compression, motion blur and scene clutter determine the usable result.

**The optical system balances area coverage and plate detail.** The 1/1.8″ sensor records 3840 × 2160 at up to 30 fps. The 3.6–10 mm lens has F1.4 and a field of view of roughly H116°–48°, D134°–55°, V65°–27°. Minimum illumination is 0.009 lux at F1.4 and 0 lux B/W with IR on. The wide end sees many spaces but makes a plate small; the long end reads plates but excludes context. Record the plate's pixel height at the furthest bay and do not assume that a 100-space occupancy claim means one zoom setting can also identify every plate.

| Analytics element | What to define before tuning                                 | Common failure mode                                                  |
| ----------------- | ------------------------------------------------------------ | -------------------------------------------------------------------- |
| Scene geometry    | Mounting height, tilt, working distance, lane and bay layout | Pole is too low or too close, so vehicles leave the frame or overlap |
| Region or space   | Exact polygon, direction, dwelling time, parking-space count | Region includes road edge, shadows or adjacent property              |
| Object filter     | Vehicle, plate, person, colour, type or movement class       | Wrong class or size threshold suppresses valid detections            |
| Trigger           | Schedule, interval, line crossing, dwell time or event rule  | Continuous triggers flood storage and the platform                   |
| Illumination      | IR, white light or ambient scene, WDR and glare controls     | Plate overexposure or shadowed bay at night                          |
| Output            | Snapshot, metadata, alarm, audio or relay action             | Receiver expects a different field, format or protocol               |

**The analytics are occupancy, LPR and violation detection.** Current product material states up to 100 spaces for occupancy, up to 6 spaces with LPR, and violation detection in up to 2 zones, each supporting multiple vehicles, with an accuracy claim of >98%. The generic intelligent-traffic manual's section 4.7.5 says up to 4 spaces with LPR. That conflict is material: use the current page for a 4K model but obtain written confirmation from Milesight for any design above four. Triggered and interval reports are both documented; capture the actual schema, timestamps and counts.

**The camera is a detection device, not an enforcement system.** Occupancy is a space state; LPR is a plate read; a violation is a rule combining zone, dwell time and sometimes permit eligibility. The platform must add permit checks, review, evidence retention and appeal workflows. A single inaccurate plate read must not automatically issue a fine or open a barrier. Keep human review and a documented correction path for any consequential action.

**Power and storage are site infrastructure.** PoE 802.3af or DC 12 V ±10% is required; quoted consumption is 5.22 W min DC / 6.28 W min PoE and 11.22 W max DC / 12.91 W max PoE. With IR and cold weather, verify the supply and cable budget at maximum. MicroSD/NAS and ANR support recording, but retention and uplink bandwidth must be planned. The camera body is 320 × 134 × 126 mm (208 mm with antennas), 1650 g, −40 to 60 °C, 0–95% RH non-condensing, IP67 and IK10 as stated by the product page, with 4 kV surge protection.

**Privacy and access are engineering requirements.** Select a field of view that does not collect unnecessary homes, screens or people, apply masks to fixed private areas where supported, and restrict live view, playback and exported images to named roles. Keep credentials out of URLs and public documentation. A camera that stores plates and images is processing personal data in many jurisdictions; confirm retention, access, signage, export and deletion duties with the site owner before commissioning. Where recordings are evidence, protect their integrity through time synchronisation, restricted administration, backup and a documented export chain.

### Site survey, mounting, power and network infrastructure

**Survey the parking lot before choosing the pole.** Mark the camera's intended zone: number of spaces, lane width, vehicle flow, plate direction, sun path, nearest trees/buildings and the vertical height needed to see plates. A camera mounted too high can see every bay but see only the roof of each car; too low loses the far row and exposes the lens to vandalism. The lens is motorised 3.6–10 mm, so start with a wide view for context, zoom to the required plate size and verify the wide view after zoom.

**Use the proper outdoor mounting hardware.** The reviewed accessories are A02 V2 pole mount, A03 external corner bracket and A62 junction box. Select the bracket for the actual structure, check the pole diameter and wind load, and use the A62 where connections or spare cable need protection. The unit weighs 1650 g and carries four antennas; tighten the bracket and fasteners properly and keep antennas vertical and clear of metal. Do not mount an outdoor camera on a temporary pole without checking sway and cable movement.

**Power and cabling.** PoE 802.3af or DC 12 V ±10% is documented. The power budget must allow for the maximum 11.22/12.91 W with IR. Use a suitable PoE injector or switch, check cable length and voltage drop, and keep the power and network connections in the documented junction area. Route cable with a drip loop, seal unused ports, and protect the gland from UV and mechanical strain. Surge protection of 4 kV is a feature of the camera, not a replacement for a proper site earth and bonding.

**Optical and IR commissioning.** At night, the 65 m Smart IR can illuminate a wide lot, but a plate at the far end may still be blurred by motion, rain or reflection. Set shutter and exposure for the moving vehicle, not just for a static test car. Check the WDR scene at sunset and at night with headlights. Clean the lens and IR window at handover and add the camera to the site maintenance plan. Confirm that the IR illuminator does not attract insects that obscure the lens in the local environment.

**A security camera is an outdoor or industrial networked appliance.** Its reliability depends on the mounting steel, cable gland, surge path, earth bond, PoE budget, maintenance access and network route as much as on the camera itself. Keep documented bend radii and connector clearances; support long cable runs independently; use the specified weatherproof junction or mounting accessory where a connection is exposed. Seal unused ports, route drip loops below entries, check that the sunshade does not trap heat, and leave clear access for cleaning, focus, SD-card service and reset. On a pole or gantry, confirm that the structure, wind load and fastener class suit the camera and bracket.

**Acceptance evidence.** Capture wide/zoom images at day and night, every occupancy area with a vehicle and empty, a valid and invalid violation-zone case, a local plate sample, a triggered report and an interval report. Record the mounting height, zoom, focus, field of view in metres, power voltage, cellular signal, GNSS fix and storage retention. Leave a labelled site map so a later installer does not move a camera that is deliberately aimed at a specific row.

**Commissioning needs both images and metadata.** Record the lens direction, focus position, field of view in metres at the working distance, analytics polygons, privacy masks, resolution, frame rate, bitrate, storage policy and alarm destinations. Capture a daytime and a low-light sample, then test each analytics rule with a controlled subject. Confirm that the network route supports the required live view, playback and event traffic; a low-bandwidth cellular link may carry metadata reliably while struggling with a high-bitrate main stream. Reserve capacity rather than assuming that a “4G” or “5G” label removes the need to measure uplink throughput.

### First access, live view, analytics and storage commissioning

**First login and network.** The reviewed intelligent-traffic manual uses default address 192.168.5.190. First login is admin with a custom password; change it immediately, set security questions if available, set the time zone and NTP, and confirm the exact firmware. Configure the Nano SIM, APN, authentication, band policy, DNS and cellular route. Test both the local Ethernet/PoE path and the cellular path; if both are present, verify which one the camera uses for live view, reports and updates.

**Live view and storage.** Confirm the main, sub and third stream settings and the H.265/H.264/MJPEG codec compatibility with the VMS. Configure microSD and/or NAS, format the card in the camera, and test playback and export. Test ANR or local recording after an intentional network loss. Check that a 4K main stream at the planned bitrate fits the cellular data allowance and the VMS storage budget. A lower live stream plus event-driven main recording is often more sustainable than streaming 4K continuously.

**Parking analytics.** Set the country/region, plate format and minimum plate pixel size. Draw occupancy spaces and violation zones. Configure sensitivity, area names, space numbering and dwell time as documented. The manual shows parameters such as sensitivity 1–10 (default 5), planned spaces 1–99, a maximum of 100 spaces and a minimum recognition pixel of 90 × 50 at 8 MP; reconcile those with the 4K model and current firmware. Test each zone at the boundary and with a vehicle that stops just long enough to trigger, then one that leaves before the threshold.

**Reporting.** Configure triggered and interval reports to HTTP, TCP, MQTT or the chosen platform. Use a unique device ID, a topic/URL per site, TLS where supported, per-device credentials and a clear retry/deduplication policy. Capture a real trigger and interval payload and confirm the field names for occupancy, plate, zone, dwell time, timestamp and vehicle attributes. The reviewed manual documents the JSON formats; use the installed firmware's actual output, not an assumption from a generic manual.

**Handover.** Save the official model code, serial, IMEI, SIM ICCID, APN, firmware, lens zoom/focus, mounting height, bays/zones map, plate region, report endpoints, interval, storage/ANR policy, power supply, accessory model, final images and owner contact. Provide a recovery procedure for power, network and credential loss. Clear test vehicles and test reports so that the production dashboard starts from the true current state.

**Acceptance should be rule-by-rule.** For each enabled analytics function, record a positive test, a negative test and a boundary case such as a vehicle at the far edge of the zone. Confirm the event text, snapshot, timestamp, channel, zone and plate or vehicle attribute at the receiving system. Check that playback aligns with the recorded event and that a network outage leaves the intended local recording or ANR behaviour. Export a configuration backup without credentials if the platform supports a sanitised copy, list the exact firmware and optional licence state, and record who owns the camera, storage medium and integrations. This is more useful than a generic “camera online” note.

### VMS, ONVIF, RTSP, API and event-platform integration

**The parking platform is the system of record.** The camera reports space state, plate, violation and attributes; the platform correlates a plate with a permit, calculates duration, displays availability, directs drivers and manages review. Freeze the data contract: camera ID, site, space/zone, state, plate, timestamp/time zone, event type, evidence image and confidence. Confirm whether the camera sends state changes, periodic reports or both; make the receiver idempotent and alert on stale data and missing heartbeats.

**Protocol choice.** ONVIF Profile G/S/T and an API are listed, as are HTTP/HTTPS, TCP, MQTT, RTSP/RTMP, NFS/SMB/CIFS and ANR. Use RTSP/ONVIF for live view and recording, and a proper event path for parking analytics. Verify the actual ONVIF profile, codec, port and authentication with the VMS vendor. A camera that works in a browser is not automatically compatible with an NVR, a parking platform or a cloud VMS.

**Cellular and data planning.** 5G/4G/3G can carry video, events and remote management, but 4K streams consume bandwidth. Use a sub-stream for live viewing, H.265 where supported, event-driven recording and a documented retention policy. Test the link with the real SIM, band and antennas; record signal quality, throughput and latency. If the camera is on a public road or shared site, keep the management plane behind a VPN or secure platform and do not expose RTSP directly to the internet.

| Integration      | What the camera exposes                                                 | What the integrator must verify                                                      |
| ---------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Live view        | RTSP/ONVIF stream with main, sub and additional profiles                | Codec, frame rate, bitrate, authentication and port reachability                     |
| Recording        | Local SD/NAS storage, playback and export                               | Retention, capacity, time accuracy, encryption or access control and archive custody |
| Analytics event  | Metadata or snapshot over HTTP(S), TCP, MQTT, alarm output or VMS event | Event name, schema, time zone, deduplication and acknowledgment                      |
| Control          | CGI/API, ONVIF, relay and audio output                                  | Firmware support, permissions, command format and safe fallback state                |
| Fleet management | Configuration and firmware tools, device inventory and update process   | Credential ownership, staged rollout, rollback and asset reconciliation              |

**Audio, alarm and action outputs.** Audio I/O 1/1, alarm I/O 1/1, relay actions and two-way audio are documented. Define what a relay controls and what happens when the camera loses network or power. Do not let an analytics event directly control a safety barrier without an independent safety design and human override. Audio messages must be lawful and appropriate for the site; avoid automatic enforcement or public shaming based on a single unverified plate read.

**Security and privacy.** Use separate roles for camera administrator, VMS/security operator and parking-platform service, change defaults, disable unused services, protect SIM and platform credentials, and retain only what the operation needs. Plate and vehicle images are personal data in many jurisdictions; define signage, lawful basis, access, deletion and export controls with the site owner. Keep firmware, gateway configuration and privacy masks under change control.

**Integration is a contract, not a checkbox.** Freeze the event schema, topic naming, authentication method, retry policy, clock source and retention rule in writing. Use a unique account per integration and remove temporary test accounts. Where a third-party platform is involved, verify the camera's current firmware support and the exact ONVIF profile, codec or API version; generic marketing support is not enough to guarantee playback or analytics transfer. Keep an isolated lab endpoint for firmware validation, and compare an exported image and event payload before and after upgrade.

### Acceptance, lifecycle and operational troubleshooting

**Acceptance:** official model PMC8266-FGPE and label; PoE/DC power and maximum load; cellular SIM/APN/band/signal; GNSS; NTP/time; 4K/zoom/focus and 65 m IR day/night; microSD/NAS/ANR; occupancy, LPR and violation tests; triggered/interval reports; receiver schema; admin password and privacy masks; mounting/accessory record; final photos and configuration backup.

**Maintenance:** clean the lens, IR window and antenna, inspect pole/wall bracket, junction box, glands and cables, check for water or insect intrusion, review storage/ANR and retention, and verify the camera time, cellular signal, event heartbeat and report rate. Re-test the furthest plate after any camera movement, cleaning or firmware update. If the lighting changes with a new building or lamp, rerun the night test.

**Security and privacy:** use named accounts, change default passwords, restrict management to trusted networks, use TLS and secure platform credentials, disable unused protocols, and keep firmware under a tested rollout. Protect plate data and evidence images; set retention and access rules with the site owner. Do not publish an unredacted plate image or camera IP in a public ticket.

**Fault-finding order.** Start with supply and PoE class, then link LEDs and network addressing, then the local live image, then lens focus and exposure, then analytics geometry and sensitivity, then storage and playback, then event reporting and finally the VMS or application. Save a screenshot of the configuration and the corresponding test event. A day/night difference points to illumination, exposure or IR reflection; a near/far difference points to focus, pixel density or lens angle; a single-bay failure points to region geometry or obstruction. Do not change lens, resolution, bitrate, analytics threshold and firmware all at once: one controlled change gives a defensible result.

**Fault-finding:** no power: PoE/DC supply, cable, IR load; no image: lens, focus, exposure, network path; poor plate: pixel size, zoom, angle, shutter, headlights, rain or dirt; occupancy wrong: space polygon, vehicle occlusion, sensitivity or camera shift; violation wrong: zone geometry, dwell time, permit rule; no event: endpoint, TLS, credentials, schema or firewall; 4K stream stalls: bitrate, cellular capacity, codec or storage; camera offline: SIM/APN, antenna, power, PoE or network. Capture the actual raw report and camera settings before changing thresholds.

**FAQ.** What is the official model? PMC8266-FGPE; the workbook's MIL-PMC8266-FPE is a likely typo. How many spaces? Product page/datasheet: up to 100 occupancy and up to 6 with LPR; generic manual says 4 LPR spaces, so confirm the firmware. What power? PoE 802.3af or DC 12 V ±10%. Is it outdoor? IP67 body and IK10 claim, −40 to 60 °C. Does it need a SIM? Yes for cellular; it also has Ethernet. What is the default IP? 192.168.5.190. Does it have LoRaWAN? No; the MS-C8266 is the camera with the LoRaWAN gateway.

![Milesight PMC8266-FGPE AI 5G parking management camera](https://www.milesight.com/static/pc/en/security/product/ai-5g-parking-management-pro-bullet-plus-camera/2026/banner/2.png)

_The PMC8266-FGPE is an outdoor 4K parking-management bullet camera with cellular backhaul, antennas and a weather-sealed junction-box design. Confirm the official code; the workbook's MIL-PMC8266-FPE differs from the product page. Image: Milesight._ ![Milesight parking management analytics interface](https://www.milesight.com/static/pc/en/security/product/ai-5g-parking-management-pro-bullet-plus-camera/2026/1/1.png)

_The parking-management view combines live video, space/zone rules and event data. The camera report is not a payment or enforcement record until the platform adds business rules and review. Image: Milesight._ ![Milesight live parking surface and zone configuration](https://www.milesight.com/static/pc/en/security/product/ai-5g-parking-management-pro-bullet-plus-camera/2026/2/parking-management.png)

_Occupancy areas and violation zones must be drawn to match the actual bays and road markings. Test the far bay, near bay, boundary and a vehicle crossing the zone edge. Image: Milesight._ ![Milesight 4K parking image quality](https://www.milesight.com/static/pc/en/security/product/ai-5g-parking-management-pro-bullet-plus-camera/2026/4/configurable.png)

_4K imaging improves detail, but plate legibility depends on pixel size, zoom, angle, shutter and lighting. Check the furthest target and the widest view separately. Image: Milesight._ ![Milesight IP67 and IK10 outdoor camera protection](https://www.milesight.com/static/pc/en/security/product/ai-5g-parking-management-pro-bullet-plus-camera/2026/6/1.png)

_The product page states IP67 and IK10 for the outdoor unit and the datasheet lists 4 kV surge protection. Installation must still use proper glands, a drip loop and a supported bracket. Image: Milesight._ ![Milesight integrated junction box and cable management](https://www.milesight.com/static/pc/en/security/product/ai-5g-parking-management-pro-bullet-plus-camera/2026/7/background.png)

_The clamshell junction-box design is intended to protect connections at the pole or wall. Confirm gasket, glands, unused-port seals and service access. Image: Milesight._ ![Milesight camera interface and power connections](https://www.milesight.com/static/pc/en/security/product/ai-5g-parking-management-pro-bullet-plus-camera/2026/7/1.png)

_Check PoE 802.3af or DC 12 V ±10% against the actual power budget, including IR and maximum consumption. The camera also has alarm I/O and audio I/O. Image: Milesight._ ![Milesight A02 pole mount accessory](https://www.milesight.com/static/pc/en/security/product/ai-5g-parking-management-pro-bullet-plus-camera/2026/7/2.png)

_The A02 V2 pole mount is one of the reviewed accessories, alongside the A03 external corner bracket and A62 junction box. Confirm pole diameter, wind load and fastener class. Image: Milesight._

### Official downloads and reference conflicts

| Official source                                       | Link                                                                                                                                                                                                          |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AI 5G Parking Management Pro Bullet Plus product page | https://www.milesight.com/security/product/ai-5g-parking-management-pro-bullet-plus-camera                                                                                                                    |
| Product datasheet                                     | https://resource.milesight.com/milesight/security/document/datasheet/ipc/traffic/parking-management/milesight-ai-5g-parking-management-pro-bullet-plus-camera-datasheet-en.pdf                                |
| Quick start guide                                     | https://resource.milesight.com/milesight/security/document/user-manual/intelligent-traffic/milesight-ai-pro-bullet-plus-network-camera-quick-start-guide.pdf                                                  |
| Outdoor parking installation guide                    | https://resource.milesight.com/milesight/security/document/user-manual/intelligent-traffic/milesight-intelligent-traffic-cameras-installation-guide-outdoor-parking-management.pdf                            |
| Intelligent-traffic user manual                       | https://resource.milesight.com/milesight/security/document/user-manual/intelligent-traffic/milesight-intelligent-traffic-network-camera-user-manual.pdf                                                       |
| Release note                                          | https://resource-milesight-com.oss-cn-hongkong.aliyuncs.com/milesight/security/document/release-note/intelligent-traffic/milesight\_release\_note\_for\_intelligent\_traffic\_camera\_po\_61.8.0.4-r1\_en.txt |

**Documented conflicts and gaps.**

1. **Workbook row 53 says `MIL-PMC8266-FPE`; Milesight says `PMC8266-FGPE`.** Use the official code on the purchase order and verify the label. This is a likely retailer typo, not a licence to ignore the model.
2. **LPR space limit differs by source.** The current product page and datasheet say up to 6 spaces with LPR; the generic intelligent-traffic manual's section 4.7.5 says up to 4. Confirm the installed firmware and obtain written confirmation for a design above the lower figure.
3. **The manual is generic across intelligent-traffic cameras.** Menu paths, labels and maximum values can vary by model and firmware. Use the current product page/datasheet as the model source and capture the running configuration during acceptance.
4. **The release-note URL is a third-party-hosted Milesight file.** It is included because it is linked from the official documentation trail; verify the file and revision against the Milesight product page before use.
5. **Accuracy and occupancy limits are manufacturer claims.** Test local plates, lighting, weather and obstruction; a 100-space figure is not a guarantee of one-camera coverage in every lot.
6. **Power, mounting and accessory compatibility must be confirmed.** The datasheet's PoE/DC ranges, bracket loads and antenna clearances are installation conditions.
7. **No hardware testing was performed for this guide.** All specifications and procedures are documentary and should be confirmed against the ordered unit and current official sources.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will never publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [PM3322 indoor parking camera](milesight-pm3322-e-parking-guidance-camera.md) · [MS-C8266 5G AIoT camera](milesight-ms-c8266-x4gopc-5g-ai-camera.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
