---
description: >-
  Milesight X5 sensing camera guide for SC311 (2 MP) and SC312 (4K): radar, PIR,
  sound, temperature, alarm and timed capture, 4G LTE bands, solar and battery
  limits, microSD, RS485, Wi-Fi setup, MQTT/HT
keywords:
  - Milesight X5
  - SC311
  - SC312
  - X5 sensing camera
  - Milesight radar camera
  - solar sensing camera
  - 4K sensing camera
  - SC311 datasheet
  - SC312 datasheet
  - SC31x user guide
  - radar PIR camera
  - remote farm camera
  - IP66 camera
  - Nano SIM camera
  - MQTT camera
  - battery solar camera
  - RS485 camera
  - X Infinity camera
  - OpenELAB wiki
  - event camera
---

# Milesight X5 Sensing Camera: SC311 and SC312 4G / Solar Active-Capture Cameras for Farm, Field and R

{% hint style="info" %}
**The Milesight X5 converts a dormant scene into an active sensing point: SC311 records 2 MP 1920 × 1080 images and SC312 records 4K 3840 × 2160 images. A 1/2.8″ CMOS sensor, 2.8 mm 125.5° diagonal lens, radar/PIR/sound/temperature/alarm/interval/timed triggers, IR illumination to 10 m, 4G LTE, Wi-Fi configuration, Bluetooth wake-up, GPS, alarm I/O, RS485, microSD storage up to 256 GB and solar input make it suitable for remote farms, fences, yards and equipment sites.**
{% endhint %}

### What the X5 is — and what it is not

The **Milesight X5 Sensing Camera** is a rugged, event-driven imaging sensor with multiple wake sources. It does not stream continuously to an NVR. It sleeps, listens to radar, PIR, sound, temperature or alarm inputs, and uploads a still image and event over cellular or another configured path. The two image tiers matter: **SC311** gives a 2 MP image, while **SC312** gives 4K. Resolution alone does not decide recognition performance; mounting distance, lens angle, illumination, target size and capture latency determine whether a crop is useful.

| Not this                         | Consequence                                                                                                                                |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| A live video surveillance camera | The principal workflow is event capture and still-image upload, not continuous 24/7 recording.                                             |
| A LoRaWAN node                   | It uses 4G LTE for wide-area transport and has its own local interfaces; it is not a LoRaWAN end device.                                   |
| A plug-in indoor camera          | The enclosure is IP66 and rated for −20 to 60 °C, but the mounting, cable glands and solar accessory still have to be installed correctly. |
| A continuously powered camera    | Battery and solar operation are central to the design. Cold, frequent triggers and weak cellular signal shorten runtime.                   |
| An infrared-through-glass camera | Install the lens window with a clear view; glass can reflect IR and block the illuminator.                                                 |
| A precision measuring instrument | It captures an image of a scene or target; it does not replace a calibrated thermometer, flow meter or vibration sensor.                   |

### Order codes, image tiers and what changes between SC311 and SC312

The X5 family is sold as **SC311 (2 MP)** and **SC312 (4K)**. Confirm the exact cellular band variant and accessory set before purchase. Both models share the sensing and deployment architecture, but the higher-resolution SC312 produces larger files and has different quoted battery-life figures.

| Item                      | Documented detail                                                    |
| ------------------------- | -------------------------------------------------------------------- |
| Models                    | SC311 (2 MP) and SC312 (4K)                                          |
| Image sensors             | 1/2.8″ progressive CMOS                                              |
| Maximum still image       | SC311: 1920 × 1080; SC312: 3840 × 2160                               |
| Lens                      | 2.8 mm, F2.0                                                         |
| Field of view             | Diagonal 125.5°, horizontal 107.1°, vertical 57.6°                   |
| Capture modes             | Radar & PIR, sound, temperature, alarm-in, interval, timed and debug |
| Capture rate              | ≥95% (manufacturer claim; verify the scene and event definition)     |
| Optimal capture distance  | 6 m; maximum ≤10 m                                                   |
| IR range                  | Up to 10 m                                                           |
| Radar                     | 5.725–5.875 GHz, transmit power −4 dBm                               |
| PIR                       | 105° horizontal × 105° vertical                                      |
| Sound sensing             | 30–120 dBA, ±3 dB at 0–45 °C                                         |
| Temperature sensing       | −20 to 60 °C                                                         |
| Cellular                  | 4G LTE by regional band; 1 × Nano SIM                                |
| Wireless configuration    | Wi-Fi 802.11 b/g/n, 2.4 GHz AP; Bluetooth 5.3 wake-up                |
| Positioning               | GPS                                                                  |
| Interfaces                | Alarm I/O 1/1, RS485, USB Type-C 2.0 for power/debug                 |
| Local storage             | microSD/SDHC/SDXC up to 256 GB                                       |
| Solar input               | MC4, panel ≥35 W, open-circuit voltage <22 V                         |
| Battery                   | 7.2 V, 6500 mAh rechargeable lithium-ion                             |
| Enclosure and temperature | IP66; −20 to 60 °C; 175 × 111 × 63.2 mm without rain cover           |
| Warranty                  | 2 years                                                              |

The battery-life table is scenario-dependent. The datasheet gives separate figures for SC311 and SC312 and for full-function versus low-power timed modes. The reviewed summary includes up to **2.4 days** for full-function triggered upload and **6.5 days** for full-function timed upload on SC311, with separate lower figures for SC312. In low-power timed mode it lists up to **372.2 days** for triggered upload and **738.3 days** for timed upload. These are laboratory-style planning figures, not a promise for a cold, shaded or weak-signal site. A solar panel must be sized for the local winter irradiance and the actual upload volume, not merely “≥35 W” on a sunny day.

### Lens, distance and capture geometry

The X5 is a wide-angle camera. At the recommended **6 m** working distance, the 2.8 mm lens sees a broad scene, which is useful for gates, yards, livestock, storage bays and equipment enclosures but means a small target occupies few pixels. Move the camera closer where a plate, gauge or small animal must be identified; move it farther away only when the objective is broad presence detection. The IR illuminator reaches about **10 m**, so a subject beyond that distance may be detected by radar/PIR but produce a dark or noisy image.

The PIR and radar fields are not identical to the optical field of view. A target can wake the sensor while lying near the edge of the image, or the radar can see through a thin panel that the lens cannot. During commissioning, walk or drive the actual target through the scene at several angles and record which trigger and image result. If the camera is aimed through glass, test at night to see whether IR reflection washes out the image; if it is aimed at a bright reflective surface, adjust the angle and exposure. For motion blur, test the trigger-to-capture delay and ensure the subject is in the field long enough for the exposure.

### Wake sources and event logic

The X5 supports several trigger types. They should be treated as complementary evidence, not as interchangeable switches:

| Trigger       | Best use                                      | Design caution                                                                                                  |
| ------------- | --------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Radar and PIR | General outdoor presence, people or vehicles  | Vegetation, rain, moving curtains and thermal changes can cause false wakes; tune sensitivity and mount height. |
| Sound         | Machinery, alarm, animal or unusual noise     | Wind, rain and distant engines produce false positives; confirm the decibel range and test in situ.             |
| Temperature   | Thermal change or equipment condition         | It is a trigger input, not a certified thermometer; ambient sunlight and thermal mass affect the reading.       |
| Alarm-in      | Dry contact, PLC, float switch or door sensor | Voltage thresholds and pulse width must match the documented input; isolate field wiring where required.        |
| Interval      | Periodic record of a slowly changing scene    | The interval must match battery/solar budget and storage retention.                                             |
| Timed         | Capture at specific times of day              | Verify time zone, DST and device clock after a battery or network event.                                        |
| Debug         | Local setup and diagnosis                     | Do not leave high-rate debug capture active in a battery/solar deployment.                                      |

The user guide's web interface groups **Status, Network, Object Capture, System** and storage controls. Cellular settings include APN, username/password, PIN, authentication, network type, ping detection, MTU and billing day. Storage supports microSD format, mount/unmount, retention of failed uploads or all snapshots, and search/download of stored snapshots. The Wi-Fi AP is for configuration; the physical Wi-Fi button can disable it. The default address is **192.168.1.1**, the SSID pattern is **SC31x\_xxxxxx**, and the default Web GUI login is **admin / ms123456**; change that password at first access.

### Cellular, Wi-Fi, GPS and local interfaces

Regional LTE bands are the first ordering decision. The reviewed documents list:

| Region        | Supported LTE bands                  |
| ------------- | ------------------------------------ |
| North America | B2, B4, B5, B12, B13, B25, B26       |
| Europe        | B1, B3, B7, B8, B20, B28             |
| Australia     | B1, B2, B3, B4, B5, B7, B8, B28, B66 |

Do not assume that a model sold for one region will acquire the bands needed in another. Confirm the band list on the label and datasheet, check the local operator's coverage, and record signal quality at the final mounting position. One Nano SIM is fitted. The cellular APN and authentication profile must be configured before the unit can be considered commissioned. GPS is available for location metadata where supported; verify the fix outdoors and decide whether location is included in the event payload or only used during installation.

The **RS485** interface and **alarm I/O** extend the camera beyond imaging: RS485 can connect a local sensor or controller if the installed firmware exposes the relevant protocol, and alarm-in can connect a dry contact. Confirm the exact mapping and supported protocol in the firmware manual. Wi-Fi is an AP for setup, not the wide-area backhaul; Bluetooth 5.3 is documented for wake-up or local discovery, not for image transfer. Use the USB Type-C port for bench power and debugging, and ensure the field power arrangement meets the documented solar and battery limits.

### Solar, battery, storage and IP66 installation

The **7.2 V, 6500 mAh** lithium-ion battery and **MC4 solar input** give the X5 a standalone power architecture. The solar input requires a panel of at least **35 W** with open-circuit voltage below **22 V**. This is a hard limit: an oversized panel with a high open-circuit voltage can damage the input even if its nominal power is suitable. Use a properly rated panel, weatherproof MC4 connection, strain relief and a mounting angle that avoids shading. A 35 W panel is a minimum, not a guarantee of continuous operation in winter, under foliage or with heavy event traffic.

IP66 protects the camera body against dust and powerful water jets under the stated test conditions, but it does not make an incorrectly fitted gland or an open connector safe. Route cables with a drip loop, keep connectors off the ground, seal unused ports and avoid mounting the camera where it is submerged or continuously washed. The reviewed dimensions are **175 × 111 × 63.2 mm without rain cover**; allow extra clearance for the rain cover, antenna and solar cable. The operating range is **−20 to 60 °C**. Battery capacity falls at low temperature, so a cold-night test and a realistic winter energy budget are part of acceptance.

microSD/SDHC/SDXC cards up to **256 GB** are documented. Use a card rated for surveillance or continuous write, format it in the camera, and check that the chosen retention policy matches the card's endurance. If failed uploads are archived locally, the storage can fill during a cellular outage; decide whether the requirement is “keep the newest”, “keep failed events” or “stop capturing”, and monitor free space. The card is not a substitute for a server archive, and an unencrypted card left in an outdoor camera is a privacy and evidence risk.

### MQTT and platform integration

The reviewed guides document HTTP and MQTT/MQTTS reporting, with snapshot and heartbeat examples. Typical integration uses a unique device name and MAC, event type, local time, image or image URL, and device status. MQTT topics should be namespaced by site, camera and function. Use TLS where supported, a dedicated credential per device, a limited topic ACL and a sensible QoS. Because image payloads are large, confirm whether the installed firmware sends an image inline, stores it for download, or only sends metadata; do not build a production workflow around an example message until the actual firmware output is captured.

When a platform receives an event, record the device identity, timestamp, event type, image reference and acknowledgment. Alert on a camera that stops sending heartbeats or whose battery voltage and solar charge trend downward. If the application needs historical comparison, use a retention policy that separates recent high-resolution images from long-term metadata. Do not expose a public MQTT broker or leave a default password at a site that can see people, animals, property or equipment.

### Order-code and sourcing checklist

Before purchasing, confirm:

1. **SC311 or SC312** image tier, and the regional LTE band variant.
2. Battery, solar panel, mounting bracket, antenna and rain-cover contents.
3. SIM form factor (Nano SIM), APN and operator approval.
4. microSD card capacity and endurance suitable for the retention plan.
5. Exact firmware and MQTT/HTTP platform support.
6. Whether the stated solar input limit is <22 V open-circuit for the panel being supplied.
7. The intended trigger modes and whether the chosen accessory provides the needed alarm contact or RS485 device.

The workbook is useful for identifying the family and price band, not for proving that a particular retailer SKU includes the right radio, solar panel or licence. Ask for a written quotation with the exact order code and packing list.

### Deployment examples

**Farm gate or livestock area.** Mount the X5 at a height that keeps animals in the optical field at the 6 m working distance. Use radar/PIR for presence and a scheduled image for daily context. Test wind, rain, moving vegetation and heat from livestock so that sensitivity is usable without flooding the broker. Where a solar panel is fitted, check winter shading and clean the panel as part of the maintenance schedule.

**Remote yard or critical equipment enclosure.** Use the 4K SC312 where the user must read a label, gauge or small object at a distance; use the 2 MP SC311 where a wide overview and longer battery life are more important. Place the camera so that the IR illuminator reaches the target, not just the radar or PIR. Connect an alarm contact if the enclosure door has a dry-contact switch, and confirm the event image shows the door state.

**Environmental or agricultural phenology.** Use interval or timed capture for slow change (crop growth, tank level, silt build-up), and use sound or temperature only if the event has been verified in the real environment. Avoid interpreting a single image as a calibrated measurement; pair the camera with the appropriate sensor where quantitative accuracy is required.

### Sensing-camera architecture, imaging chain and data model

**The X5 family has two image tiers and regional radio variants.** SC311 captures 2 MP 1920 × 1080 and SC312 captures 4K 3840 × 2160 from a 1/2.8″ progressive CMOS sensor. Both use a 2.8 mm lens with a 125.5° diagonal field of view. The regional 4G LTE band set, solar accessory set and firmware determine the field behaviour. Read the label, confirm the SC311/SC312 model and record the IMEI, SIM ICCID, APN and installed band before commissioning.

**A sensing camera is an event-driven imaging endpoint, not a continuous video recorder.** The X5 / SC311 / SC312 wakes, decides whether a scene change is worth capturing, illuminates the target, records one or more still images, stores the result locally and then transmits an event over the configured network path. That chain matters because a failure can occur at any stage: a bad wake source leaves the unit asleep, a poorly aimed lens produces blurred crops, a weak backhaul turns a useful event into a stale one, and a full local store can discard the image that proves an alarm. Commission the physical capture path before tuning cloud or broker settings, and treat each event as image plus metadata rather than as a generic “motion alert”.

**Radar, PIR, sound, temperature, alarm, interval and timed capture are distinct products.** The X5 captures ≥95% of defined events in manufacturer testing and is positioned for an optimal 6 m target distance with a maximum of about 10 m; the IR illuminator reaches up to 10 m. A wide 2.8 mm lens sees a broad scene, so a target at the edge may be detected before it is large enough to identify. Walk or drive the real target through the scene and confirm the trigger and the image, not just the event count.

| Layer          | What to verify                                                         | Why it changes the result                                                                                                      |
| -------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Scene and lens | Working distance, alignment, glare, field of view, target size         | A lens chosen for close document capture cannot replace a wide outdoor camera, and a glossy meter face can overexpose the crop |
| Wake source    | Radar, PIR, sound, temperature, alarm input, schedule or manual button | Different sources have different false-positive patterns; the configured mode must match the scene                             |
| Illumination   | IR or white supplement light, ambient light, reflections               | Night performance is a system combination of light, sensor and exposure, not only a lux claim                                  |
| Local storage  | Free space, retention rule, failed-upload behaviour, time source       | A full store or wrong clock can hide events even while the network is working                                                  |
| Transport      | Cellular, Wi-Fi, HaLow or wired path; DNS, TLS, MQTT/HTTP endpoint     | Radio registration alone does not prove that the event can reach its destination                                               |
| Payload        | Image encoding, metadata fields, topic or URL, acknowledgement         | “Online” is weak acceptance evidence; a received test event with a usable image is the real proof                              |

**4G LTE, Wi-Fi AP, Bluetooth 5.3 and GPS have separate roles.** Cellular is the wide-area data path with one Nano SIM. Wi-Fi is a 2.4 GHz AP for setup and can be disabled with the Wi-Fi button; Bluetooth 5.3 is documented for wake-up or local discovery, not image transport. GPS supplies location where supported. Verify APN, PIN, authentication, DNS and NTP, and record the final signal metrics rather than assuming a 4G icon means a usable upload path.

**Local storage and interfaces extend the camera.** A microSD/SDHC/SDXC card up to 256 GB can hold snapshots and failed uploads; the storage page can format, mount, unmount and search snapshots. Alarm I/O, RS485 and USB Type-C are documented. RS485 is only useful if the installed firmware exposes a supported protocol; do not assume it is a Modbus master or a generic sensor gateway. The alarm input is not a mains or safety-rated interlock.

**The MC4 solar input has hard limits.** Use a panel of at least 35 W with an open-circuit voltage below 22 V. The internal 7.2 V, 6500 mAh lithium-ion battery supports a battery/solar deployment, but quoted runtime (full-function or low-power timed, triggered or timed upload) differs between SC311 and SC312. Cold weather, weak signal, image size and event frequency dominate real runtime. Measure the installation in its weakest season and plan a maintenance visit.

**Security and privacy begin in the image itself.** A camera aimed at a meter, gate, room or parking bay can capture people, plates, screens, badges and neighbouring property even when the intended object is equipment. Define the smallest useful field of view, use the documented privacy-mask and account controls where available, limit who can download snapshots, and set a retention period that matches the operational purpose. A public MQTT broker, an unauthenticated HTTP endpoint or a shared administrative password defeats the physical precautions in this section. Back up configuration and image examples without exposing credentials, customer scenes or personal data, and confirm the site's notice and access requirements before installation.

### Physical installation, optics, power and environmental protection

**Choose a mounting point for the target, not merely for the view.** The documented working distance is about 6 m (≤10 m maximum) and the IR range is 10 m. The PIR covers 105° × 105° and the radar operates at 5.725–5.875 GHz with −4 dBm transmit power. The optical field is 125.5° diagonal / 107.1° horizontal / 57.6° vertical. These fields overlap but are not identical: mount so the target crosses the optical centre at the moment of capture. Avoid aiming through glass or at a reflective wall where the IR illuminator will bounce back.

**The lens is fixed at 2.8 mm.** There is no optical zoom. Resolution is therefore set by the SC311/SC312 choice and by moving the camera closer. A plate or small label at 10 m may be detected but not legible; use a closer mount or a different camera for identification. Test day, night, rain and glare. The 120°-class wide field is useful for scene context, but a wide image cannot recover detail that was never captured at enough pixels.

**Power is either battery/solar or USB Type-C.** The solar input is MC4, panel ≥35 W and open-circuit voltage <22 V; the battery is 7.2 V, 6500 mAh. Route the solar cable with a drip loop, keep MC4 connectors dry and support the cable so the connector does not carry the load. USB Type-C is documented for power and debug. Do not assume the battery is charged by USB; follow the exact power and battery instructions in the current manual.

**IP66 is conditional on sealing.** The camera is 175 × 111 × 63.2 mm without rain cover and is rated −20 to 60 °C. Fit the SIM and microSD covers correctly, keep gaskets clean, seal unused connectors, and mount so water cannot pool on a cable entry. Use the supplied or approved pole/wall bracket; keep the antenna vertical and clear of metal. In coastal, dusty or agricultural sites, schedule lens and panel cleaning and inspect the antenna and cable for UV damage.

**Installation should be reproducible.** Measure the target-to-lens distance, mark the bracket position, photograph the label and cable route, and record the antenna orientation and radio signal before closing the enclosure. Use the manufacturer's permitted fasteners and drainage orientation; do not drill into a sealed face, trap a gasket, over-tighten a gland or point a connector upward where water can collect. Keep power and signal cables separated where the local wiring rules require it, Earth or bond metalwork only as the installation guide specifies, and leave a service loop so that the unit can be removed without cutting the cable. For temporary pilots, label the network, SIM, power source and owner as carefully as for a permanent installation.

**Future servicing should not require dismantling the scene.** Leave access to the microSD, SIM, reset and USB port, and label the SIM, panel, APN and camera ID. Record the mounting height, target distances, trigger modes, sensitivities, schedule, solar panel model, battery installation date and final cellular signal. A photo of the installed view is the fastest way to diagnose a later aim or obstruction issue.

**Environmental ratings are conditional.** An IP rating describes dust and water ingress under stated mounting and test conditions; it does not make a connector waterproof if it is left loose, nor does an outdoor temperature range guarantee battery life or image quality at the extremes. Check the lens window for condensation, scale, dust, spider activity and cleaning damage during routine inspection. Confirm that a wall, sunshade or enclosure does not block the field of view or retain heat. The material above the camera, the angle of the sun and the cleaning regime often matter more to long-term image quality than the headline megapixel number.

### First access, network commissioning and event verification

**First access.** The reviewed guide lists default address 192.168.1.1, Wi-Fi SSID pattern SC31x\_xxxxxx and default Web GUI login admin / ms123456. Join the camera AP locally, change the password, and verify the installed firmware and model. The Web GUI includes Status, Network, Object Capture and System. Record the device name, time zone, NTP and site details before changing capture settings. The AP is for configuration; the Wi-Fi button can disable it.

**Cellular and time.** Configure the Nano SIM, APN, username/password, PIN, authentication, network type, ping detection, MTU and billing day as applicable. Verify the camera has an IP address, DNS works, the clock is correct and an outbound connection to the target platform succeeds. Test with the final antenna position; do not commission beside the office router and then assume the same signal at the far fence or field. Check the band and signal metrics, not only the operator name.

| Commissioning stage | Evidence to record                                          | Pass condition                                                                    |
| ------------------- | ----------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Physical access     | Label photo, serial/model, firmware, ordered accessories    | Identity matches the quotation and the current official model name                |
| Local access        | Interface, address, browser or app, admin account state     | Authorised user can log in with changed credentials                               |
| Clock and region    | Time zone, NTP or time source, DST, locale                  | Event timestamps agree with the site's clock                                      |
| Radio or wired path | SIM/APN or SSID, IP address, DNS, signal or link state      | The camera can resolve and reach the intended server                              |
| Capture             | Lens mode, wake source, distance, exposure and illumination | A repeatable event produces the expected crop under day and night conditions      |
| Delivery            | Topic/URL, TLS, authentication, payload and retry behaviour | A controlled event arrives at the receiving system with usable image and metadata |

**Storage and capture.** Format the microSD in the camera, decide whether failed uploads or all snapshots are saved, and check the retention/free-space policy. Configure the capture modes required by the site: radar/PIR, sound, temperature, alarm-in, interval, timed or debug. Test a controlled event in each mode, then return debug and test intervals to production values. Verify the event contains the expected image, timestamp and metadata and that the receiver has no stale duplicates.

**Alarm and serial checks.** If an alarm-in contact is used, verify the input sees the intended pulse and that the event triggers a capture. If RS485 is used, confirm the installed firmware actually exposes the protocol, then test baud, parity, addressing and termination with the connected device. Do not leave a test relay or powered contact connected after commissioning. For a solar site, disconnect and reconnect the panel in a controlled way and confirm the charging/status page shows the expected state.

**Handover.** Record a label photo, SC311/SC312 model, IMEI, SIM ICCID, APN, firmware, microSD size, solar panel model, mounting height, trigger settings, capture test images and target endpoint. Leave a short recovery procedure: how to wake the camera, how to regain the AP, how to read the battery/charge trend and who may change the event configuration. Review privacy masks and retention before the camera is left unattended.

**Do not sign off from a dashboard alone.** Capture at least one representative event for each configured mode, including the failure path after the primary network link is removed where applicable. Check the image at the receiving system, not only on the camera's local page. Record the exact firmware build, configuration export hash or reference, SIM ICCID and APN for cellular units, antenna type and final signal metrics. If an external platform is involved, record the endpoint, topic root, certificate source, retention setting and the person who owns the integration. A short acceptance sheet prevents a later argument about whether “the camera was working” at handover.

### Platform integration, payload use and operational security

**HTTP and MQTT/MQTTS are the documented reporting paths.** The user guide contains snapshot and heartbeat JSON examples. Use a unique device ID and topic root per site, TLS where supported, per-device credentials and a QoS appropriate to the consequence of a lost alert. Confirm whether the installed firmware sends the image inline, a reference or both; image size changes with SC311 versus SC312 and can break broker limits. Capture a real event before designing the platform contract.

**Event fields should be stable and explicit.** Preserve device ID, MAC, site or asset tag, capture type, timestamp/time zone, battery/charging state, signal quality and image reference. Distinguish heartbeat from event and stale from offline. A platform that only shows “online” cannot explain a missed gate opening, a silent sensor or a dead battery. Store the original image and retention policy according to the site's privacy and evidence needs.

**Sound and temperature triggers need contextual validation.** The sound range is 30–120 dBA ±3 dB at 0–45 °C and temperature sensing is −20 to 60 °C. These are trigger inputs, not a calibrated acoustic meter or thermometer. Test with local machinery, rain, wind and animal noise; set sensitivity and schedules so that the event rate is operationally useful. Where quantitative measurement is required, pair the camera with an appropriate sensor rather than inferring a value from the image or trigger.

**Use the platform for fleet operations.** Monitor last-seen time, battery voltage, solar charge trend, storage free space, event rate and failed uploads. Alert on silence for expected scheduled cameras. Keep a sanitised configuration export, and stage firmware updates with a rollback plan. Use a lab camera to verify the new firmware's JSON and image format before updating a remote solar site where access is expensive.

| Integration decision | Sound default                                                     | Risk if left vague                                                   |
| -------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------- |
| Identity             | One device ID per camera and one credential per device            | Revoking one unit disrupts a whole site                              |
| Naming               | Site/asset/function hierarchy for topics, tags and payload fields | Events become hard to route and impossible to audit                  |
| Delivery             | TLS, QoS or acknowledgement appropriate to loss tolerance         | Alerts are duplicated, dropped or accepted by an unintended endpoint |
| Image handling       | Separate image URL or base64 field with explicit size limit       | Large payloads block telemetry or breach broker limits               |
| Retention            | Short, documented period tied to the use case                     | Storage grows without bound and privacy exposure increases           |
| Change control       | Versioned configuration templates and staged firmware             | One mistake propagates across the fleet                              |

**Security.** Change the default admin password, disable the Wi-Fi AP after setup if it is not needed, restrict inbound access, use unique SIM and broker credentials, and protect the microSD. A camera with a view of a home, livestock, vehicle or worker is privacy-sensitive. Define who can see live snapshots, how long images are kept and how deletion/export works. Do not publish the camera's APN, IMEI or full configuration in a public ticket.

**Treat sensing cameras as production data sources.** An event may drive a maintenance ticket, access decision or occupancy dashboard, so a missing or late image has an operational consequence. Monitor device last-seen time, event rate, upload failure, battery or supply state and storage health; alert on silence for units that must report on a schedule. Keep a small, anonymous test scene for acceptance and recovery. When an external service changes, verify the contract deliberately: field names, time zone, retention, authentication and download permissions are as important as the radio or sensor specification.

### Acceptance, maintenance and troubleshooting

**Acceptance in order:** model and regional band confirmed; IMEI/SIM/APN recorded; battery and solar voltage checked; antenna and signal metrics recorded; clock/time zone verified; lens view, focus and night IR tested; each capture mode triggered; microSD formatted and retention checked; HTTP/MQTT event received; alarm/RS485 interface tested if used; password changed; privacy settings reviewed; handover images and configuration saved.

**Maintenance.** Inspect the lens window, IR area, antenna, MC4 connectors, cable glands and solar panel. Remove dust, pollen, salt and bird droppings; check for condensation; confirm the bracket has not moved; verify the solar panel is not shaded. Review battery/charge trends and storage free space. Clean the panel more often in agricultural or coastal sites. If battery life falls, check event rate, debug mode, weak signal, failed uploads and winter temperature before replacing the battery.

**Security and privacy.** Restrict the setup AP, change the default password, disable unused services, use TLS to the broker/platform and control access to stored images. Use narrow fields of view and privacy masks where applicable. Record the legal basis and retention for images of people or vehicles. A microSD card removed from an outdoor camera should be treated as sensitive evidence until it is erased or archived under a documented process.

**Troubleshooting order.** First confirm power and wake-up, then the local clock and lens image, then the local trigger, then local storage, then network association or SIM registration, then DNS and routing, then transport security and finally the receiving application. Test one variable at a time and save the timestamp, configuration page, signal or link metric, local event image and remote event record. If the device reports a successful upload but no image arrives, inspect payload size, authentication, topic/URL and retention at the receiver before replacing hardware. If a scheduled event works while an active trigger does not, the wake source or threshold is the first suspect; if active capture works but upload fails, focus on APN or Wi-Fi, DNS, clock and server credentials.

**Fault-finding.** No wake: battery/solar, SIM cover, power button or sleep mode. False/missed trigger: radar/PIR/sound/temperature sensitivity, mounting height, field overlap, foliage, rain or heat. Dark image: target beyond 10 m IR range, dirty lens, glare or bad night exposure. No cellular: Nano SIM, APN, PIN, band, antenna, signal metric and operator coverage. No upload: DNS, clock, TLS, broker credentials, image size and receiver limits. Full storage: card format, retention mode, failed-upload policy and free space. Intermittent reboot: supply/solar voltage, cold temperature and cable connection.

**FAQ.** Is X5 a video camera? It is primarily an event still-image camera. What is the difference between SC311 and SC312? 2 MP versus 4K. Is it LoRaWAN? No, it uses 4G LTE. What is the field of view? 125.5° diagonal, 107.1° horizontal and 57.6° vertical. What solar panel is needed? At least 35 W, open-circuit voltage <22 V, subject to site energy budgeting. Does Wi-Fi carry images? Wi-Fi is a setup AP; use 4G LTE for the operational path. What is the default login? admin / ms123456 at 192.168.1.1; change it immediately.

![Milesight X5 SC311/SC312 sensing camera front view](https://www.milesight.com/static/pc/en/product/product/x-infinity/x5-sensing-camera/x5-sensing-camera-front-small.png)

_The X5 uses a 2.8 mm wide-angle lens, radar and PIR sensing, IR illumination and a weather-sealed enclosure. SC311 provides 2 MP images and SC312 provides 4K. Image: Milesight._ ![Milesight X5 sensing camera side view](https://www.milesight.com/static/pc/en/product/product/x-infinity/x5-sensing-camera/x5-sensing-camera-side-image-small.png)

_The side profile shows the mounting bracket, antenna area and weather-sealed body. Confirm the rain cover, pole/wall bracket and cable routing for the site. Image: Milesight._ ![Milesight X5 sensing camera rear view](https://www.milesight.com/static/pc/en/product/product/x-infinity/x5-sensing-camera/x5-sensing-camera-back-image-small.png)

_The rear view houses the SIM, microSD and service interfaces behind sealed covers. Keep gaskets clean, close covers fully and route cables with a drip loop. Image: Milesight._ ![Milesight X5 active capture example with animal](https://www.milesight.com/static/pc/en/product/product/x-infinity/x5-sensing-camera/multiple-active-capture-animal.png)

_The X5 is an event camera: an active trigger wakes the sensor, captures an image and reports the event. The 6 m optimum and 10 m maximum capture guidance should be tested with the real target and lighting. Image: Milesight._ ![Milesight X5 2 MP versus 4K resolution comparison](https://www.milesight.com/static/pc/en/product/product/x-infinity/x5-sensing-camera/new/x5-sensing-camera-high-quality-camera-performance-high-resolution.jpg)

_SC311 provides 2 MP and SC312 provides 4K images. Higher resolution helps a small target, but larger files increase cellular traffic, storage use and battery drain. Image: Milesight._ ![Milesight X5 solar-powered wireless deployment](https://www.milesight.com/static/pc/en/product/product/x-infinity/x5-sensing-camera/new/x5-sensing-camera-truly-wireless-deployment.png)

_A solar panel is connected through the documented MC4 input. The panel must be at least 35 W with an open-circuit voltage below 22 V; the actual energy budget depends on winter irradiance, event rate and cellular signal. Image: Milesight._ ![Milesight X5 low-power sleep and working modes](https://www.milesight.com/static/pc/en/product/product/x-infinity/x5-sensing-camera/low-power-consumption.png)

_Sleep and working modes are part of the battery strategy. Timed, triggered and debug capture have very different consumption profiles; test the chosen profile before promising a field runtime. Image: Milesight._ ![Milesight X5 camera settings interface](https://www.milesight.com/static/pc/en/product/product/x-infinity/x5-sensing-camera/x5-sensing-camera-setting-interface.png)

_The Web GUI groups status, network, object capture and system settings. The camera AP is for setup; operational delivery uses 4G LTE or the documented local path. Image: Milesight._

### Official downloads and reference conflicts

| Official source                | Link                                                                          |
| ------------------------------ | ----------------------------------------------------------------------------- |
| X5 sensing camera product page | https://www.milesight.com/product/x-infinity/x5-sensing-camera                |
| SC31x datasheet                | https://resource.milesight.com/milesight/iot/document/sc31x-datasheet-en.pdf  |
| SC31x user guide               | https://resource.milesight.com/milesight/iot/document/sc31x-user-guide-en.pdf |
| Milesight SensorDecoders       | https://github.com/Milesight-IoT/SensorDecoders                               |

**Documented conflicts and gaps.**

1. **SC311 and SC312 battery life differs.** The datasheet prints separate figures for the 2 MP and 4K models. Do not use the higher SC311 figure for an SC312 energy budget.
2. **Battery-life tables are scenario claims.** “Full-function”, “low-power timed”, “triggered upload” and “timed upload” are different operating profiles. The event rate, signal quality, temperature and image size must be recorded with any runtime estimate.
3. **The exact cellular band set is regional.** The three regional lists above are documentary synthesis; confirm the label and current datasheet for the actual order code.
4. **The default Web credentials are temporary.** The manual's default login is for first access only; change it, record the new owner and remove default credentials from installation records.
5. **Wi-Fi AP is not the wide-area backhaul.** Use Wi-Fi for setup and the 4G LTE path (or the documented local interface) for operational reporting. Bluetooth is not an image-transfer interface.
6. **Solar input limits are electrical, not marketing suggestions.** The panel must be at least 35 W with an open-circuit voltage below 22 V; confirm the exact panel and observe polarity.
7. **No hardware testing was performed for this guide.** The values are taken from official documentation and should be confirmed against the installed firmware and revision before procurement or deployment.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will never publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [X1 sensing camera](milesight-x1-sc541-aiot-wifi-sensing-camera.md) · [MS-C8266 5G AIoT camera](milesight-ms-c8266-x4gopc-5g-ai-camera.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
