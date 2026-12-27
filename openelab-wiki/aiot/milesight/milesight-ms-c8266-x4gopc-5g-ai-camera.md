---
description: >-
  Milesight MS-C8266-X4GOPC 5G AIoT 4X Pro Bullet Plus camera guide: 4K imaging,
  4× zoom, 180 m IR, 5G/4G cellular, GNSS, built-in LoRaWAN gateway, AI
  analytics, PoE/DC power, storage, RTSP/ONVIF, commi
keywords:
  - Milesight MS-C8266
  - MS-C8266-X4GOPC
  - 5G AIoT camera
  - 5G AI camera
  - LoRaWAN gateway camera
  - Milesight 4K bullet camera
  - MS-C8266 datasheet
  - AIoT Pro Bullet Plus
  - 4G 5G security camera
  - 180m IR camera
  - 5G parking camera
  - LoRaWAN network server
  - MS-C8266 user manual
  - PoE bullet camera
  - IP67 4K camera
  - AI edge analytics
  - ANR camera
  - OpenELAB wiki
  - Milesight AIoT
  - camera gateway
---

# Milesight MS-C8266-X4GOPC 5G AIoT 4X Pro Bullet Plus Camera: 4K AI Video and an Integrated LoRaWAN G

{% hint style="info" %}
**The Milesight 5G AIoT 4X Pro Bullet Plus is an outdoor 4K security camera with 4G/5G cellular backhaul, GNSS and a built-in LoRaWAN gateway. The reviewed official model is MS-C8266-X4GOPC; the retailer workbook lists MS-C8266-X4GPC. The camera combines an 8–32 mm 4× optical-zoom lens, 180 m IR, 120 dB WDR, edge AI analytics, microSD/NAS recording and a LoRaWAN network server with MQTT/HTTP APIs.**
{% endhint %}

### What this model is — and what it is not

The **MS-C8266-X4GOPC** is a PoE or 12 VDC outdoor bullet camera for sites where a camera must operate without a wired data network and where LoRaWAN sensors also need local gateway coverage. It is a 4K security camera first: live video, recording, playback, ONVIF/RTSP and edge analytics. The LoRaWAN gateway and built-in network server are an additional capability, not a replacement for a dedicated carrier-grade LoRaWAN concentrator in every deployment. A site that needs long-range, high-capacity LoRaWAN coverage should verify the gateway's channels, antenna, backhaul and supported region before treating the camera as its only gateway.

| Not this                              | Consequence                                                                                                                        |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| A LoRaWAN end device                  | The camera can host a LoRaWAN gateway; it does not behave like a battery-powered LoRaWAN sensor.                                   |
| A wireless-only camera                | PoE 802.3at or 12 VDC power is still required; 5G is the data path, not a power source.                                            |
| A general-purpose router              | It exposes network protocols and a gateway function, but its primary role and user interface are camera/video and IoT integration. |
| A replacement for a site survey       | Cellular bands, GNSS and LoRaWAN region must be checked against the actual installation.                                           |
| A guaranteed 5G service               | The modem supports 5G/4G/3G, but throughput and coverage depend on the operator, band, antenna and site.                           |
| A device with unlimited local storage | microSD/NAS capacity and retention are finite; plan for the recording period and archive.                                          |

### Critical order-code conflict: X4GOPC versus X4GPC

The retailer comparison workbook row 2 uses **MS-C8266-X4GPC**. The reviewed Milesight product page and datasheet use **MS-C8266-X4GOPC**. The difference is not cosmetic: confirm the exact manufacturer order code on the quotation, carton and camera label before procurement. The product page also lists the **MS-C2966-X12TGPE** 12× variant in the same family; do not infer that a 4× or 12× model is included by default. The guide uses the official **MS-C8266-X4GOPC** spelling, while retaining the workbook conflict so that a purchasing team does not silently order the wrong part.

### Imaging, optics and low-light performance

The camera uses a **1/1.8″ progressive CMOS** sensor and records **4K 3840 × 2160 at up to 30 fps**. Its **8–32 mm motorized lens** offers **4× optical zoom**, aperture **F1.6–F1.7**, with field of view approximately **H44°–13°, D51°–15°, V25°–7°** depending on zoom. That is a relatively narrow telephoto range: it is intended for targeting a lane, gate, parking area or perimeter segment, not for a wide room overview.

| Imaging parameter    | Documented value                               | Deployment implication                                                                           |
| -------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Sensor               | 1/1.8″ progressive CMOS                        | Larger sensor helps low-light signal, but focus and exposure still decide the usable image.      |
| Maximum resolution   | 3840 × 2160, 30 fps                            | High resolution increases bitrate, storage and CPU load; use a lower stream for live preview.    |
| Minimum illumination | 0.009 lux at F1.6; 0 lux B/W with IR on        | Confirm the practical scene at night with the IR illuminator and no direct reflection.           |
| WDR                  | 120 dB                                         | Helps with bright entrances and deep shade, but extreme contrast can still clip plates or faces. |
| Shutter              | 1/100000–1 s                                   | Fast shutter freezes vehicles; too fast a shutter in low light can underexpose.                  |
| IR distance          | Up to 180 m                                    | The installed scene, lens zoom, rain and dirt determine actual range.                            |
| Lens                 | 8–32 mm, 4× optical zoom, F1.6–F1.7            | Set focus and zoom at the final mounting position and lock the adjustment.                       |
| Streams              | Three streams, H.265+/H.265/H.264+/H.264/MJPEG | Choose codec compatibility with the VMS and the available cellular uplink.                       |
| Bitrate              | 16 kbps–16 Mbps                                | Do not quote the maximum as a sustainable cellular rate.                                         |
| Privacy mask / ROI   | Up to 28 privacy areas; up to 8 ROI areas      | Use masks for private property and ROI for image quality or analytics tuning.                    |

The 180 m IR figure is an optical specification, not a guarantee that a plate or face is identifiable at that distance. Recognition needs a minimum pixel count on the target, plus suitable shutter and lighting. At the far end of a 180 m scene, an 8–32 mm lens may see only a small part of the target; if plate recognition is the goal, the camera must be positioned for the plate's pixel size. Use the web live view and recorded test images to measure the actual target, not the scene width.

### Edge AI analytics and event design

The AI-series manual and datasheet document a broad set of analytics: region entrance/exiting, advanced motion, tamper detection, line crossing, loitering, object left/removed, face detection and people counting in up to four areas. Event actions can include FTP upload, SMTP email, SD recording, external output, SIP call and HTTP notification. Those capabilities are valuable only when the scene geometry and rules are designed for the site. A line-crossing rule on a road edge can trigger on shadows; a face detector at a gate cannot recognise a face that is too small; a people-count zone that includes a doorway can double-count.

Before enabling rules, set the camera clock, draw the region tightly, choose the object class and minimum size, set the schedule, and record a positive and negative test. Review the event JSON or platform view to confirm that the event contains the fields the application expects. If the event action is an FTP upload or HTTP notification, use a dedicated account, TLS where supported, and a retention policy. Do not expose the camera's management interface to the public internet merely to make a notification work.

### Cellular, GNSS and network architecture

The MS-C8266 supports **5G/4G/3G** cellular with **one Nano SIM**. The product page and datasheet list regional bands, but the safe procurement rule is to confirm the exact model variant and band table for the country of deployment. The camera also provides GNSS (GPS, GLONASS, BeiDou and Galileo) for location metadata or installation records. GNSS is not a substitute for surveying the mounting position, and a fixed installation does not need to stream coordinates continuously unless the application explicitly requires them.

Network protocols documented in the reviewed material include IPv4/IPv6, RTSP, RTMP, HTTP/HTTPS, FTP, NTP, SMTP, SNMP, SIP, VLAN and QoS, among others. The camera has one RJ45 10/100 Mbps port, audio I/O 1/1 and alarm I/O 1/1. The Ethernet port is useful for local commissioning and PoE, while cellular is the wide-area backhaul. Where both are connected, verify the routing/priority policy rather than assuming that the camera will use the desired path. A 10/100 Mbps LAN port is sufficient for many 4K streams only if the bitrate and stream count stay inside the effective throughput; it is not a multi-gigabit backbone.

### Integrated LoRaWAN gateway and network server

This is the distinguishing capability of the MS-C8266. The reviewed datasheet lists:

| LoRaWAN gateway item | Documented detail                                                                             |
| -------------------- | --------------------------------------------------------------------------------------------- |
| Antenna              | 1 × 50 Ω SMA female                                                                           |
| Channels             | 8 channels simultaneously                                                                     |
| Demodulation         | 1 MHz                                                                                         |
| Regional bands       | CN470, IN865, EU868, RU864, US915, AU915, KR920, AS923, AS923-2 (confirm the ordered variant) |
| Sensitivity          | −140 dBm at 292 bps                                                                           |
| Maximum output       | 27 dBm                                                                                        |
| Protocol/Classes     | LoRaWAN v1.0/v1.0.2, Class A/B/C                                                              |
| Network server       | Built in; MQTT/HTTP/HTTPS APIs                                                                |

The gateway is attractive for a site that wants camera video and LoRaWAN sensor telemetry in one enclosure. It is not automatically a complete LoRaWAN deployment: antenna placement, regional duty cycle, channel plan, gateway ID, network-server join procedure, downlink scheduling and backhaul capacity must be designed. A camera mast may be a poor antenna position if it is surrounded by metal or points into a building. Check the gateway's actual received signal and packet loss at the target sensor locations. The built-in network server may be adequate for a small local deployment; a larger multi-gateway network should be evaluated against the platform's roaming, redundancy and operations requirements.

### Storage, recording and resilience

The camera supports **microSD/SDHC/SDXC up to 256 GB**, **NAS (NFS/SMB/CIFS)** and **ANR** according to the reviewed documents. Use a surveillance-grade card, format it in the camera, and plan retention around bitrate, frame rate, motion/event recording and the number of streams. NAS adds a single point of failure unless the NAS itself is redundant; ANR can help recover recordings after an interruption, but it is not a substitute for a tested archive.

The camera is **IP67** for the body and is documented with **4 kV surge protection**. Power is **PoE 802.3at or DC 12 V ±10%**, with quoted consumption around **10/12 W** and up to **16/18 W** with IR. Confirm the PoE injector/switch can supply the class and budget, especially if the camera is at the end of a long cable. Operating temperature is **−40 to 60 °C**, humidity **0–90% non-condensing**, weight **1636 g**, and dimensions **320 × 134 × 126 mm** (320 × 134 × 292 mm with antennas). The warranty is quoted as 3/5 years depending on the sales programme; verify the quotation.

### First access, Web GUI and commissioning

The reviewed camera manual uses default address **192.168.5.190**. At first login the username is **admin** and a custom password is set; do not leave a default or shared password in place. The Web GUI includes live view, playback, storage, network, event, audio, ONVIF and system pages. The RTSP paths shown in the reviewed material are:

| Stream | RTSP path             |
| ------ | --------------------- |
| Main   | `rtsp://IP:554/main`  |
| Sub    | `rtsp://IP:554/sub`   |
| Third  | `rtsp://IP:554/third` |

HTTP port 80 and RTSP port 554 are the usual defaults, but confirm the installed firmware and any custom port. Set NTP/time zone, change the admin password, configure cellular APN and band policy, test DNS and NTP over the cellular path, and then configure recording and event destinations. The camera manual is a general network-camera/AI-series manual rather than a single-model configuration sheet; menu wording and feature exposure can vary by firmware. Verify each function on the installed build before handover.

### Site design and acceptance

The camera is best suited to a pole or wall where the optical axis covers a gate, lane, parking area, perimeter or loading bay. Because the lens is telephoto at the long end, it should not be mounted in a position that requires a wide overview and a plate close-up from the same zoom setting. Use a separate fixed overview camera or adjust the zoom to the primary requirement. Aim the IR illuminator so that it does not reflect off a nearby wall or vehicle windscreen into the lens. Keep antennas vertical and clear of metal, and test both the cellular link and the LoRaWAN link with the antennas in their final positions.

Acceptance should include a day image, a low-light image, a zoomed target image, an event with metadata to the chosen destination, a playback check, a storage-failure test and a cellular failover or reconnect test. Record the exact order code, IMEI, SIM ICCID, APN, firmware, radio band, gateway ID and antenna type. If the camera is also a LoRaWAN gateway, record the gateway EUI, regional plan, network-server connection and a successful join from a test end device. That evidence is more valuable than a list of features.

### Camera architecture, imaging pipeline and analytical scope

**The official model is MS-C8266-X4GOPC.** The retailer workbook's row 2 code MS-C8266-X4GPC does not match the reviewed product page/datasheet and should be treated as a likely typo until the supplier confirms otherwise. The product family also contains a 12× model, MS-C2966-X12TGPE. Record the exact code, serial, IMEI, LoRaWAN gateway EUI and firmware build. The camera has one RJ45 10/100 Mbps port, 5G/4G/3G cellular, GNSS, alarm I/O 1/1, audio I/O 1/1 and an integrated LoRaWAN gateway.

**A network security camera has two data planes.** The live-view path carries video for monitoring and recording; the event path carries analytics metadata, snapshots, alarms and integrations. A deployment can look healthy on the video wall and still fail every automation rule because the analytical region, schedule, object class, minimum pixel size or report destination is wrong. Commission the stream, analytics and event transport separately, then prove the complete path with a controlled vehicle, person or object. Do not assume that a higher resolution or a wider lens improves recognition: target pixels, mounting angle, lighting, compression, motion blur and scene clutter determine the usable result.

**The imaging chain is 4K, 4× optical zoom and long-range IR.** The 1/1.8″ sensor records 3840 × 2160 at up to 30 fps. The 8–32 mm lens spans F1.6–F1.7 and the field of view narrows from about 44° to 13° horizontal, with 180 m IR. A 4K sensor helps resolve detail, but a narrow scene at the long end may exclude the context needed for analytics. Set zoom at the final mount, check the plate or face pixel count and verify that IR does not reflect from a nearby wall, wet road or windscreen.

| Analytics element | What to define before tuning                                 | Common failure mode                                                  |
| ----------------- | ------------------------------------------------------------ | -------------------------------------------------------------------- |
| Scene geometry    | Mounting height, tilt, working distance, lane and bay layout | Pole is too low or too close, so vehicles leave the frame or overlap |
| Region or space   | Exact polygon, direction, dwelling time, parking-space count | Region includes road edge, shadows or adjacent property              |
| Object filter     | Vehicle, plate, person, colour, type or movement class       | Wrong class or size threshold suppresses valid detections            |
| Trigger           | Schedule, interval, line crossing, dwell time or event rule  | Continuous triggers flood storage and the platform                   |
| Illumination      | IR, white light or ambient scene, WDR and glare controls     | Plate overexposure or shadowed bay at night                          |
| Output            | Snapshot, metadata, alarm, audio or relay action             | Receiver expects a different field, format or protocol               |

**Edge AI analytics cover a broad security set.** The reviewed manual lists region entrance/exiting, advanced motion, tamper, line crossing, loitering, object left/removed, face detection and people counting in up to four areas. Event actions include FTP, SMTP, SD recording, external output, SIP call and HTTP notification. Draw regions tightly, set the object class and minimum size, and test positive, negative and boundary events. A feature list is not an accuracy guarantee.

**The LoRaWAN gateway is a second radio system.** The datasheet lists eight simultaneous channels, 1 MHz demodulation, −140 dBm sensitivity at 292 bps and 27 dBm maximum output, with LoRaWAN v1.0/v1.0.2 Class A/B/C and regional bands CN470, IN865, EU868, RU864, US915, AU915, KR920, AS923 and AS923-2. It has a built-in network server and MQTT/HTTP/HTTPS APIs. Confirm the regional variant, antenna, gateway EUI, channel plan, network-server route and packet success from the real sensor positions. A camera pole is not automatically a good LoRaWAN antenna site.

**Power, storage and network are finite resources.** PoE 802.3at or 12 VDC supplies the camera; quoted consumption is about 10/12 W and up to 16/18 W with IR. Storage includes microSD up to 256 GB and NAS NFS/SMB/CIFS, with ANR. Cellular throughput is site-dependent; the camera offers three streams and H.265+/H.265/H.264+/H.264/MJPEG, but a 4K main stream over a congested 5G link may need a lower bitrate or event-driven recording. Plan retention and uplink capacity together.

**Privacy and access are engineering requirements.** Select a field of view that does not collect unnecessary homes, screens or people, apply masks to fixed private areas where supported, and restrict live view, playback and exported images to named roles. Keep credentials out of URLs and public documentation. A camera that stores plates and images is processing personal data in many jurisdictions; confirm retention, access, signage, export and deletion duties with the site owner before commissioning. Where recordings are evidence, protect their integrity through time synchronisation, restricted administration, backup and a documented export chain.

### Site survey, mounting, power and network infrastructure

**The camera is an outdoor pole/wall device, not a loose desktop unit.** It weighs 1636 g and is 320 × 134 × 126 mm (292 mm high with antennas). Choose a bracket and structure that support the mass, wind load and cable pull. Keep antennas clear of metal, point them vertically and check cellular and LoRaWAN signal after final tightening. The body is IP67 and the datasheet lists 4 kV surge protection; still use a drip loop, a proper gland, an earth/bond path where required and a weatherproof junction for exposed connections.

**Use the documented installation accessories.** The reviewed product page lists A02 V2 pole mount, A03 external corner bracket and A62 junction box. Use the A62 where a splice or connector must be protected, and confirm the pole diameter and mounting band with the A02. The A03 changes the view angle at a corner; test that it does not direct the camera into a wall, sun or private window. Do not improvise a bracket for a 1.6 kg camera at 6 m height.

**Set zoom, focus and IR after mounting.** The 8–32 mm lens is motorised. Start wide to find the target, then zoom in and refocus. Check day and night exposure, WDR behaviour, IR reflection and shutter speed. The 180 m IR range is an optical claim; a plate at the edge may be detected but unreadable. Use the main stream for recording/analytics and a sub-stream for live view; verify frame rate and bitrate after zoom.

**Power and cable budget.** Use 802.3at PoE or 12 VDC ±10%. Allow for the maximum consumption with IR, not just the minimum. Confirm the PoE injector/switch budget, cable length and connector class. The camera has one RJ45 10/100 Mbps port; if a separate Ethernet backhaul is used, verify priority/routing against cellular. Locate the SIM and microSD covers where they are accessible without removing the camera from the bracket, and label the SIM, APN, gateway and antenna connections.

**A security camera is an outdoor or industrial networked appliance.** Its reliability depends on the mounting steel, cable gland, surge path, earth bond, PoE budget, maintenance access and network route as much as on the camera itself. Keep documented bend radii and connector clearances; support long cable runs independently; use the specified weatherproof junction or mounting accessory where a connection is exposed. Seal unused ports, route drip loops below entries, check that the sunshade does not trap heat, and leave clear access for cleaning, focus, SD-card service and reset. On a pole or gantry, confirm that the structure, wind load and fastener class suit the camera and bracket.

**Site acceptance starts with a survey.** Record the mounting height, lens zoom and focus, horizontal/vertical field of view in metres, target distances, IR illumination, cellular band and signal, GNSS fix, LoRaWAN regional plan, gateway coverage and cable route. Photograph the final view. A 5G/LoRaWAN camera that is installed without recording these values is difficult to support when coverage or recognition later degrades.

**Commissioning needs both images and metadata.** Record the lens direction, focus position, field of view in metres at the working distance, analytics polygons, privacy masks, resolution, frame rate, bitrate, storage policy and alarm destinations. Capture a daytime and a low-light sample, then test each analytics rule with a controlled subject. Confirm that the network route supports the required live view, playback and event traffic; a low-bandwidth cellular link may carry metadata reliably while struggling with a high-bitrate main stream. Reserve capacity rather than assuming that a “4G” or “5G” label removes the need to measure uplink throughput.

### First access, live view, analytics and storage commissioning

**First access and network.** The reviewed camera manual uses default address 192.168.5.190. First login is admin with a custom password; change it, set the time zone and NTP, and verify firmware. Configure the Nano SIM, APN, band policy and DNS, then test from the camera to the target endpoint over cellular. The LAN port and PoE provide local setup and wired backhaul; verify which interface carries traffic when both are present. Use HTTP port 80 and RTSP port 554 as defaults only after checking the installed build.

**Live view and recording.** Verify the main, sub and third streams and the documented RTSP paths (`rtsp://IP:554/main`, `/sub`, `/third`). Set the codec and bitrate for the VMS and link. Configure microSD and/or NAS, format the card, check playback and test ANR after a network interruption. Do not assume that a 4K main stream fits a cellular plan or a 10/100 Mbps link; measure throughput and confirm recorded image quality at the chosen bitrate.

**AI analytics.** Set the clock and scene first, then draw regions for line crossing, intrusion, loitering, object left/removed, face detection or people counting. Choose the correct object class and minimum pixel size; test each rule with a real subject, a non-subject and a boundary case. Configure the event action (FTP, SMTP, SD recording, relay, SIP or HTTP notification) and confirm the receiver gets the expected snapshot, timestamp and metadata. Avoid enabling every rule before the basic scene is proven.

**LoRaWAN gateway commissioning.** If the gateway function is used, confirm the regional band, antenna and channel plan; record the gateway EUI; connect the built-in network server or external network server as designed; and join a known test end device. Check uplink/downlink behaviour, packet loss, duty cycle and backhaul capacity. A camera can be delivered with a working 5G video link while the LoRaWAN gateway is misconfigured; test them as separate services.

**Handover record.** Save the official model code, serial, IMEI, SIM ICCID, APN, firmware, RTSP URLs, storage plan, AI rules, event destinations, LoRaWAN gateway EUI and band, antenna type, final signal metrics and the site photo. Provide the owner with the change-control process for credentials and firmware. Capture a sanitised configuration export where the platform supports one; never place the admin password or SIM PIN in a public wiki or ticket.

**Acceptance should be rule-by-rule.** For each enabled analytics function, record a positive test, a negative test and a boundary case such as a vehicle at the far edge of the zone. Confirm the event text, snapshot, timestamp, channel, zone and plate or vehicle attribute at the receiving system. Check that playback aligns with the recorded event and that a network outage leaves the intended local recording or ANR behaviour. Export a configuration backup without credentials if the platform supports a sanitised copy, list the exact firmware and optional licence state, and record who owns the camera, storage medium and integrations. This is more useful than a generic “camera online” note.

### VMS, ONVIF, RTSP, API and event-platform integration

**ONVIF, RTSP and a camera API cover different integration needs.** ONVIF Profile G/S/T and API support are listed in the product material; RTSP is the most common live-view path. Confirm the exact profile, codec, authentication and port with the VMS vendor. Use a dedicated viewer account and a read-only role where available. For recording, verify playback and export from both microSD and NAS; a listing of recorded files is not proof that the stream is decodable or complete.

**The event plane is where AI and LoRaWAN converge in the platform.** HTTP(S), TCP, MQTT, FTP, SMTP and alarm/SIP actions can carry different content. Freeze a schema: event type, device ID, time, zone, image, confidence or attributes, and acknowledgement. Use one endpoint/credential per integration, TLS where available and a retry/deduplication policy. For a fleet, monitor last-seen time, camera temperature, storage health, cellular signal and LoRaWAN gateway status. A single dashboard that only says “online” will miss partial failures.

**Cellular backhaul needs traffic shaping.** Three streams and a 4K sensor can consume a large data allowance. Use H.265 or H.264 compatible with the VMS, set a sensible main-stream bitrate and a sub-stream for monitoring, and reserve capacity for event snapshots and LoRaWAN backhaul. Test the link with the real antenna and operator SIM. Do not publish a public RTSP port to make remote viewing work; use a secure platform, VPN or VMS relay with authentication.

| Integration      | What the camera exposes                                                 | What the integrator must verify                                                      |
| ---------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Live view        | RTSP/ONVIF stream with main, sub and additional profiles                | Codec, frame rate, bitrate, authentication and port reachability                     |
| Recording        | Local SD/NAS storage, playback and export                               | Retention, capacity, time accuracy, encryption or access control and archive custody |
| Analytics event  | Metadata or snapshot over HTTP(S), TCP, MQTT, alarm output or VMS event | Event name, schema, time zone, deduplication and acknowledgment                      |
| Control          | CGI/API, ONVIF, relay and audio output                                  | Firmware support, permissions, command format and safe fallback state                |
| Fleet management | Configuration and firmware tools, device inventory and update process   | Credential ownership, staged rollout, rollback and asset reconciliation              |

**LoRaWAN integration is not just a join.** Define the gateway and network-server architecture, application/join credentials, region, frequency plan, payload codec and downlink queue. Confirm which side owns the network server: the camera's built-in server or an external one. Keep the camera firmware, gateway ID and regional plan in the asset register. If the camera is one of several gateways, document coverage overlap and failover rather than assuming the camera's gateway will carry the whole site.

**Security ownership.** Separate the camera administrator, VMS operator, platform service account and LoRaWAN network owner. Change defaults, disable unused services, protect the SIM with a PIN where appropriate, restrict management to a trusted network and update firmware only after reading release notes. A camera that sees public roads or neighbouring property has privacy obligations; record masks, retention and export controls. Back up evidence under a documented chain of custody.

**Integration is a contract, not a checkbox.** Freeze the event schema, topic naming, authentication method, retry policy, clock source and retention rule in writing. Use a unique account per integration and remove temporary test accounts. Where a third-party platform is involved, verify the camera's current firmware support and the exact ONVIF profile, codec or API version; generic marketing support is not enough to guarantee playback or analytics transfer. Keep an isolated lab endpoint for firmware validation, and compare an exported image and event payload before and after upgrade.

### Acceptance, lifecycle and operational troubleshooting

**Acceptance:** official model label and order code; power/PoE class and voltage; SIM/APN/band and signal; GNSS; clock/NTP; RTSP main/sub/third; 4K/zoom/focus and night IR; storage and playback; ANR; one event per enabled AI rule; configured destination; LoRaWAN gateway EUI/region and test-device join; admin password and privacy masks; handover photo and configuration record.

**Maintenance:** clean the lens and IR window, inspect antenna connectors and cable glands, check the bracket for movement and water ingress, verify PoE voltage and power budget, review storage free space and recording retention, update firmware under change control and re-test AI rules after any lens or firmware change. Inspect the LoRaWAN antenna and gateway join/uplink trend. Replace a degraded cable or connector before intermittent faults become failures.

**Security:** use unique device and platform credentials, TLS, restricted management access, a separate VMS account and a documented firmware process. Disable unused services. Keep the SIM PIN, maintenance password and configuration export under access control. Privacy masks should cover fixed private areas, and retention should be short enough for the operational need. If the camera records evidence, protect the clock, archive and export chain.

**Fault-finding order.** Start with supply and PoE class, then link LEDs and network addressing, then the local live image, then lens focus and exposure, then analytics geometry and sensitivity, then storage and playback, then event reporting and finally the VMS or application. Save a screenshot of the configuration and the corresponding test event. A day/night difference points to illumination, exposure or IR reflection; a near/far difference points to focus, pixel density or lens angle; a single-bay failure points to region geometry or obstruction. Do not change lens, resolution, bitrate, analytics threshold and firmware all at once: one controlled change gives a defensible result.

**Fault-finding:** no power: PoE class, DC voltage, cable, IR load; no live view: RTSP path, port, codec, VMS compatibility, LAN/route; poor image: zoom/focus, IR reflection, WDR, shutter, dirty lens; cellular down: SIM, APN, band, antenna, signal and data allowance; LoRaWAN down: regional plan, gateway EUI, antenna, network-server route and test-device join; no AI event: region, schedule, object class, threshold, clock; no notification: endpoint, TLS, credentials, payload and firewall. Capture the event image, settings and logs before changing multiple variables.

**FAQ.** Is MS-C8266-X4GOPC a LoRaWAN sensor? No; it contains a LoRaWAN gateway. Does it need PoE? It accepts PoE 802.3at or 12 VDC. What is the official model? The official page/datasheet say X4GOPC, while the workbook says X4GPC. What is the default IP? 192.168.5.190. How many streams? Three. Does it support 4K? Yes, 3840 × 2160 at up to 30 fps. Is it outdoor? IP67 body and −40 to 60 °C. How many LoRaWAN channels? Eight simultaneous channels on the documented gateway.

![Milesight MS-C8266 5G AIoT Pro Bullet Plus camera](https://www.milesight.com/static/pc/en/security/product/5g-aiot-pro-bullet-plus/banner.png)

_The MS-C8266-X4GOPC is an outdoor 4K bullet camera with four antennas for 5G/4G and LoRaWAN. Confirm the official model code on the label: the workbook's X4GPC spelling differs from the product page and datasheet. Image: Milesight._ ![MS-C8266 camera top view](https://www.milesight.com/static/pc/en/security/product/5g-aiot-pro-bullet-plus/aiot-top-small.png)

_The top view shows the weather-sealed housing and antenna arrangement. Antenna orientation and clearance from metal are part of the radio installation. Image: Milesight._ ![MS-C8266 camera front view](https://www.milesight.com/static/pc/en/security/product/5g-aiot-pro-bullet-plus/aiot-front-small.png)

_The 8–32 mm motorised lens provides 4× optical zoom. Set zoom and focus at the installed position and confirm the target's pixel size, not only the wide scene. Image: Milesight._ ![Milesight AIoT analytics concept](https://www.milesight.com/static/pc/en/security/product/5g-aiot-pro-bullet-plus/aiot.png)

_The AIoT graphic represents edge analytics, connectivity and platform integration. The actual functions, event classes and JSON fields depend on the installed firmware. Image: Milesight._ ![Milesight LoRaWAN gateway and regional band graphic](https://www.milesight.com/static/pc/en/security/product/5g-aiot-pro-bullet-plus/lora.png)

_The camera includes a LoRaWAN gateway and network server with MQTT/HTTP/HTTPS APIs. Confirm the ordered regional band, antenna, channel plan and network-server configuration. Image: Milesight._ ![Milesight 5G AIoT network architecture](https://www.milesight.com/static/pc/en/security/product/5g-aiot-pro-bullet-plus/network.png)

_5G/4G cellular is the data backhaul; PoE or DC power is still required. Verify the cellular band, SIM profile, antenna placement, throughput and route at the site. Image: Milesight._ ![Milesight 4K traffic imaging](https://www.milesight.com/static/pc/en/security/product/5g-aiot-pro-bullet-plus/imagequality-bg.png)

_4K resolution and a telephoto zoom help capture detail, but the lens setting, shutter, illumination and plate angle decide whether a plate is legible. Image: Milesight._ ![MS-C8266 structure and interface diagram](https://www.milesight.com/static/pc/en/security/product/5g-aiot-pro-bullet-plus/structure.png)

_The structure graphic identifies the camera, antenna, junction and interface areas. Use the current installation guide for exact cable and mounting instructions. Image: Milesight._

### Official downloads and reference conflicts

| Official source                  | Link                                                                                                                                                |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Product page                     | https://www.milesight.com/product/5g-aiot-pro-bullet-plus                                                                                           |
| 4×/12× Pro Bullet Plus datasheet | https://resource.milesight.com/milesight/security/document/datasheet/ipc/milesight-5g-aiot-4xand12x-pro-bullet-plus-network-camera-datasheet-en.pdf |
| Network camera quick start       | https://resource.milesight.com/milesight/security/document/user-manual/ipc/milesight-network-camera-quick-start-guide.pdf                           |
| AI-series user manual            | https://resource.milesight.com/milesight/security/document/user-manual/ipc/new/milesight-network-camera-user-manual-ai-series.pdf                   |
| Release note                     | https://resource.milesight.com/milesight/security/document/release-note/milesight\_release\_note\_for\_camera\_45.8.0.2-aiot-r5\_en.pdf             |
| Firmware                         | https://resource.milesight.com/milesight/security/firmware/MSFImage\_45.8.0.2-AIoT-r5.zip                                                           |

**Documented conflicts and gaps.**

1. **Workbook row 2 versus official model code.** The workbook says `MS-C8266-X4GPC`; the official page and datasheet say `MS-C8266-X4GOPC`. Confirm the label and quotation; the guide treats the workbook string as a likely typo but does not silently overwrite the purchasing record.
2. **4× versus 12× family variants.** The product page covers an X4 and an X12 model in the same family. Confirm the zoom and model code on the order, because the 12× variant is a different optical system.
3. **General manual versus model-specific firmware.** The reviewed AI-series manual covers multiple cameras. Menu paths and feature limits can differ; use the page and datasheet for the model and confirm the installed firmware.
4. **LoRaWAN regional variant.** The supported band list is a family list, not a guarantee that every band is enabled on one unit. Confirm the regional SKU and antenna, and do not operate outside the local regulatory plan.
5. **Cellular coverage is site-specific.** 5G/4G/3G and GNSS support do not replace a band, operator and antenna survey.
6. **No hardware testing was performed for this guide.** All specifications and procedures are documentary and should be confirmed against the installed release and the current official sources.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will never publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [PMC8266 parking camera](milesight-pmc8266-fgpe-parking-management-camera.md) · [PM3322 indoor parking camera](milesight-pm3322-e-parking-guidance-camera.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
