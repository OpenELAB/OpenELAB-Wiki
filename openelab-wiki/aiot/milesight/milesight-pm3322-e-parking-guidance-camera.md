---
description: >-
  Milesight PM3322-E indoor parking guidance camera guide: dual-lens 3 MP
  detection, LED bay guidance, LPR, vehicle attributes, MQTT/HTTP/TCP reporting,
  PoE/DC power, daisy-chain limits, commissioning,
keywords:
  - Milesight PM3322-E
  - PM3322-E
  - indoor parking guidance camera
  - parking space sensor
  - Milesight parking camera
  - PM3322-E datasheet
  - PM3322-E manual
  - parking guidance LED
  - LPR parking camera
  - parking occupancy camera
  - vehicle attribute camera
  - dual lens parking camera
  - parking MQTT
  - parking HTTP report
  - IP65 parking camera
  - PoE parking camera
  - PM3322-E/Single
  - indoor parking
  - OpenELAB wiki
  - smart parking
---

# Milesight PM3322-E Indoor Parking Guidance Camera: Dual-Lens Space Detection, Plate Recognition and

{% hint style="info" %}
**The Milesight PM3322-E is an indoor parking-guidance camera with two 2.8 mm lenses, a 3 MP 2048 × 1536 image, 120 dB WDR, LED guidance indication and onboard parking-space, licence-plate and vehicle-attribute analytics. The dual-lens PM3322-E covers up to six parking spaces in the current product description; PM3322-E/Single covers up to three. It provides MQTT, HTTP(S), TCP, RTSP, SNMP and local integration options in an IP65 ceiling-mount housing.**
{% endhint %}

### What the PM3322-E is — and what it is not

The **PM3322-E Indoor Parking Guidance Camera** is a ceiling-mounted parking-space sensor and guidance display. It looks down at bays, decides whether each space is occupied, reads plates and vehicle attributes where configured, and drives a red/green/blue LED indicator so a driver can see availability from a distance. It is designed to feed a parking-guidance platform or building-management system, not to replace a general-purpose CCTV system for corridor surveillance.

| Not this                               | Consequence                                                                                                                                                                   |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A wide-area surveillance camera        | The optics and mounting are intended for defined bays; a corridor or entrance overview needs a different camera.                                                              |
| A barrier or payment controller        | It reports occupancy and plate data; it does not open gates, take payment or enforce access by itself.                                                                        |
| A weatherproof outdoor camera          | The enclosure is IP65, but the product is positioned for indoor parking; confirm environmental conditions before outdoor use.                                                 |
| An unlimited-space sensor              | The dual-lens model is documented for up to six spaces, while the single-lens model is for up to three; the reviewed manual also has a per-channel three-space drawing limit. |
| A guaranteed plate reader at any angle | Recognition depends on plate size, speed, angle, lighting, mounting height, region and the configured algorithm.                                                              |
| A LoRaWAN endpoint                     | It uses local IP/network interfaces and is not a LoRaWAN sensor.                                                                                                              |

### Models, order codes and current-vs-manual coverage

The product page and datasheet describe **PM3322-E** as the dual-lens version with up to **six parking spaces**, and **PM3322-E/Single** as the single-lens version with up to **three**. The reviewed user manual discusses drawing up to three spaces per channel. That is a real documentation conflict: a dual-lens camera can have two channels, and the total across channels can reach six, but the manual's channel-level instruction must not be read as proof that one channel can draw six. Confirm the firmware and channel plan with Milesight or the distributor before designing a six-space deployment.

| Item                     | Documented detail                                                                         |
| ------------------------ | ----------------------------------------------------------------------------------------- |
| Models                   | PM3322-E (dual lens) and PM3322-E/Single (single lens)                                    |
| Maximum parking spaces   | PM3322-E: up to 6; PM3322-E/Single: up to 3, subject to the per-channel manual limitation |
| Sensor                   | 1/2.8″ progressive CMOS                                                                   |
| Resolution               | 3 MP, 2048 × 1536                                                                         |
| Lens                     | 2.8 mm × 2, F1.6                                                                          |
| Field of view            | Horizontal 106°, diagonal 127°, vertical 56°                                              |
| Pan / tilt               | 0–60° / 0–30°                                                                             |
| WDR                      | 120 dB                                                                                    |
| Minimum illumination     | 0.008 lux at F1.6                                                                         |
| Shutter                  | 1/100000–1 s                                                                              |
| Occupancy accuracy claim | ≥99.9% (manufacturer claim; acceptance still requires a site test)                        |
| LPR accuracy claim       | >98% (manufacturer claim; confirm region, plate style and lighting)                       |
| Attribute accuracy claim | >95% (manufacturer claim; confirm the enabled attributes and scene)                       |
| Recognised attributes    | Licence plate, plate colour, vehicle type and vehicle colour                              |
| Countries/regions        | More than 60, according to the product documentation                                      |
| Indicator                | Red/green/blue standard indication; additional configurable colours and flashing modes    |
| Ethernet                 | 2 × RJ45 10/100 Mbps                                                                      |
| Other interfaces         | Audio out, RS485                                                                          |
| Protocols                | MQTT, TCP/IP, HTTP, HTTPS, RTSP, UPnP, DDNS, SNMP                                         |
| Power                    | PoE 48 V, \~0.3 A × 2 (non-standard) or DC 12 V ±10%                                      |
| Power consumption        | Min 4.3 W DC / 4.7 W PoE; max 6.4 W DC / 6.95 W PoE                                       |
| Environment              | −40 to 60 °C; 0–95% non-condensing; IP65                                                  |
| Surge protection         | 6 kV                                                                                      |
| Size / weight            | φ160 × 97.5 mm; 500 g                                                                     |
| Warranty                 | 3 years                                                                                   |

### Imaging and parking-space detection

The **3 MP 2048 × 1536** image is split across the two lenses on the PM3322-E. Each lens has a 2.8 mm focal length and a wide field of view, which allows the camera to see several bays from a ceiling mount but reduces the number of pixels available on a plate or vehicle edge. The camera uses **120 dB WDR** to handle the bright entrance/ramp and the darker bay areas in the same frame. A 120 dB claim does not eliminate the need to aim away from direct sunlight or strong luminaires.

Parking-space detection works on defined regions. The installation should draw each bay precisely, avoiding the lane, neighbouring spaces, columns and permanent shadows. The camera's pan and tilt range (0–60° and 0–30°) helps align the view, but the bracket and ceiling height determine the actual perspective. The product is usually mounted above the aisle looking along/down the parking row, not flat against the ceiling looking straight down. Verify the chosen height gives both a clear view of the bay and an acceptable plate angle.

The LED indicator has documented red, green and blue states:

| Colour/state                 | Typical meaning                               | Commissioning note                                                              |
| ---------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------- |
| Green                        | Space available                               | Confirm the bay mapping and LED group match the physical bay                    |
| Red                          | Space occupied                                | Confirm the direction and indicator visibility from the approach lane           |
| Blue                         | Special/available or special-space indication | Define the site rule for accessible, EV, reserved or other special bays         |
| Orange, yellow, cyan, purple | Configurable alternative states               | Record the rule in the parking-platform configuration, not only in a local note |
| Flashing                     | Configurable attention/status                 | Avoid patterns that are unsafe, ambiguous or inaccessible; document the meaning |

The camera supports **more than 60 countries/regions** for plate recognition, but a country list is not a guarantee for every plate colour, font, length, damaged plate or temporary plate. Confirm the local scheme, the mounted plate height, vehicle speed and approach direction. If the use case requires evidence of entry time or overstay, the parking platform must store the event timestamp and vehicle identity; the camera alone is not a billing record.

### Parking analytics, attributes and reporting

The PM3322-E documentation covers occupancy, licence plate, plate colour, vehicle type and vehicle colour. The reviewed user manual's parking module includes enabling parking-space detection, choosing the country/region, drawing spaces, setting indicator colours and special-space states, and reporting by HTTP(S), TCP or MQTT. It also documents a periodic report period of **5–3600 s** and a linkage audio output.

Typical reporting fields include space ID, occupied/available state, plate number, plate/vehicle attributes, timestamp and camera identity. The exact JSON schema is firmware- and protocol-dependent. Before building a dashboard or barrier workflow, capture a real event from the installed firmware and validate every field. Decide whether a state change is sent immediately, periodically, or both; a periodic heartbeat is necessary to detect a camera that has stopped updating even when no car arrives. Use a deduplication key in the receiving system, because a periodic report can repeat the same state.

The **RS485** and **audio out** interfaces are optional integration aids. Use RS485 only with a documented protocol and correct termination; the presence of the connector does not mean the camera is a Modbus master or can control an arbitrary barrier. Audio output can be linked to an event in the parking module, but the site must define the message, volume, language and privacy rule. Do not use audio as the sole warning for a safety-critical movement.

### Power, cable and daisy-chain limits

Power is a frequent installation trap. The datasheet lists **PoE 48 V \~0.3 A × 2, non-standard**, as well as **DC 12 V ±10%**. “Non-standard” means a generic 802.3af/at port should not be assumed to match the two-input arrangement without checking the injector and wiring. The optional AC adapter is documented as enabling a daisy-chain of up to **six cameras**. Do not chain more than the documented number, and do not assume that a random PoE switch can substitute for the specified adapter and topology.

The camera has two RJ45 ports, which supports the documented daisy-chain architecture. Plan the cable route so that the first camera has adequate power and each downstream camera is within the documented limit. Surge protection is **6 kV**, but that does not remove the need for a proper earth/bond and cable routing. Use the supplied or approved ceiling mount, keep the lens window clean, and leave service access to the reset button and connectors. At 500 g and φ160 × 97.5 mm, the unit is small enough for a ceiling grid, but the ceiling structure must still support the mount and cable load.

### Network, Web GUI and commissioning

The reviewed manual uses default address **192.168.5.190**. At first login the username is **admin** and the user sets a custom password; security questions can also be configured. The live view is described as plugin-free in modern browsers and uses H.264. The Web GUI includes live view, playback, storage, network, event/parking and system sections. If the camera is being integrated into a VMS, confirm the supported RTSP/ONVIF profile and stream. If it is being integrated into a parking platform, confirm the supported HTTP/TCP/MQTT report and the exact JSON contract.

Set the clock and time zone first: occupancy duration, overstay alerting and historical reports all depend on time. Configure the local network, change the admin password, restrict management access and update firmware only after reading the release note. Then draw the bays and test each one. A sensible sequence is:

1. Mount at the intended height and angle; clean the lens; confirm the whole bay and approach are visible.
2. Set IP address, time, NTP and password; export a configuration backup.
3. Select the country/region and plate-recognition mode appropriate to the site.
4. Draw each space and map it to the physical bay and LED indicator.
5. Set green/red/blue and any special-space rules; verify the LED at the approach.
6. Configure event/report destination and period; test one event.
7. Simulate occupied, empty, special-space and no-vehicle conditions; record the JSON and image.
8. Test camera reboot and network loss; confirm the platform reports last-seen and does not show stale data as live.

### Site layout and accuracy expectations

Occupancy accuracy of **≥99.9%**, LPR accuracy of **>98%** and attribute accuracy of **>95%** are manufacturer claims, not a guarantee for a particular garage. Real accuracy depends on ceiling height, bay marking, lighting, plate condition, vehicle speed, camera angle, reflections, partial occlusion by a van or pillar, and the jurisdiction's plate style. A van parked close to a column, a roof box, a trailer or a dirty plate can defeat a model that is excellent in a clean laboratory scene. Acceptance should sample each bay at different times of day and include difficult vehicles, not just a single car in the centre of each space.

Do not use a single camera to cover two rows at an oblique angle if the resulting plate pixel height is too small. Check the minimum plate pixel requirement in the current manual or datasheet; the reviewed general documentation and the model datasheet should be reconciled with the installed firmware. If the camera is also used for security, keep a separate overview stream and do not compromise the parking view to make a corridor look wider. The parking guidance function needs a stable, fixed bay map, so mark the camera bracket and avoid later ceiling changes that shift the view.

### Camera architecture, imaging pipeline and analytical scope

**The PM3322-E is a fixed indoor parking-guidance camera.** It uses a 3 MP 2048 × 1536 sensor behind two 2.8 mm F1.6 lenses, with 120 dB WDR, a 0.008 lux minimum illumination at F1.6 and a shutter range of 1/100000–1 s. The field of view is 106° horizontal, 127° diagonal and 56° vertical; pan is 0–60° and tilt 0–30°. The product page describes the dual-lens PM3322-E for up to six spaces and PM3322-E/Single for up to three, while the manual's per-channel instruction uses three spaces. Confirm the installed firmware and channel plan before committing to a six-space layout.

**A network security camera has two data planes.** The live-view path carries video for monitoring and recording; the event path carries analytics metadata, snapshots, alarms and integrations. A deployment can look healthy on the video wall and still fail every automation rule because the analytical region, schedule, object class, minimum pixel size or report destination is wrong. Commission the stream, analytics and event transport separately, then prove the complete path with a controlled vehicle, person or object. Do not assume that a higher resolution or a wider lens improves recognition: target pixels, mounting angle, lighting, compression, motion blur and scene clutter determine the usable result.

**Occupancy is the primary signal; LPR and attributes are secondary analytics.** The manufacturer claims ≥99.9% occupancy, >98% LPR and >95% attribute accuracy. These are claims to validate against the site's plate style, lighting, ceiling height, bay markings, vehicle mix and obstructions. A van, roof box, column or wet reflective floor can defeat any algorithm. Draw the bay tightly, set the country/region, and test each bay at different times of day with real vehicles.

| Analytics element | What to define before tuning                                 | Common failure mode                                                  |
| ----------------- | ------------------------------------------------------------ | -------------------------------------------------------------------- |
| Scene geometry    | Mounting height, tilt, working distance, lane and bay layout | Pole is too low or too close, so vehicles leave the frame or overlap |
| Region or space   | Exact polygon, direction, dwelling time, parking-space count | Region includes road edge, shadows or adjacent property              |
| Object filter     | Vehicle, plate, person, colour, type or movement class       | Wrong class or size threshold suppresses valid detections            |
| Trigger           | Schedule, interval, line crossing, dwell time or event rule  | Continuous triggers flood storage and the platform                   |
| Illumination      | IR, white light or ambient scene, WDR and glare controls     | Plate overexposure or shadowed bay at night                          |
| Output            | Snapshot, metadata, alarm, audio or relay action             | Receiver expects a different field, format or protocol               |

**The LED ring is an output, not a sensor.** Red, green and blue states indicate occupied, available and special/available; the configuration also supports orange, yellow, cyan, purple and flashing. LED colour is useful only if a driver can see it from the approach and the mapping is correct. Check that the physical bay number, platform space ID, camera channel and LED group agree. Avoid ambiguous flashing patterns and document the meaning for accessibility and operations.

**The network and power design is specific.** Two RJ45 10/100 Mbps ports, audio out, RS485, MQTT, TCP/IP, HTTP, HTTPS, RTSP, UPnP, DDNS and SNMP are documented. Power may be PoE 48 V \~0.3 A × 2 (non-standard) or DC 12 V ±10%, with 4.3 W min DC / 4.7 W min PoE and 6.4 W max DC / 6.95 W max PoE. An optional AC adapter is documented for daisy-chaining up to six cameras. Do not treat a random PoE port as equivalent to the specified supply or exceed the daisy-chain limit.

**Reporting is state plus evidence.** The manual documents enabling parking-space detection, selecting the country/region, drawing spaces, configuring indicator colours and special-space states, reporting via HTTP(S), TCP or MQTT, and a periodic report of 5–3600 s. The exact JSON schema is firmware- and protocol-dependent. Capture a real trigger and interval payload before building the platform contract. The platform should deduplicate repeated state and alert when a camera has not reported within the expected period.

**The environment is IP65, −40 to 60 °C, 0–95% RH non-condensing, with 6 kV surge protection, 500 g mass and φ160 × 97.5 mm size.** It is positioned for indoor parking, despite the IP65 rating. Coastal, wash-down or unheated outdoor garages need a site-specific assessment. Keep the lens window clean, allow access for service and pinhole/reset, and verify that the ceiling mount supports the unit and cable load.

**Privacy and access are engineering requirements.** Select a field of view that does not collect unnecessary homes, screens or people, apply masks to fixed private areas where supported, and restrict live view, playback and exported images to named roles. Keep credentials out of URLs and public documentation. A camera that stores plates and images is processing personal data in many jurisdictions; confirm retention, access, signage, export and deletion duties with the site owner before commissioning. Where recordings are evidence, protect their integrity through time synchronisation, restricted administration, backup and a documented export chain.

### Site survey, mounting, power and network infrastructure

**Survey the garage before choosing the ceiling point.** For each row, map the bays, columns, aisle direction, ceiling height, lighting, reflective floor and the driver's approach. The dual-lens camera needs a view that covers the target bays without cutting off the plate or the bay boundary. The 2.8 mm wide lens is suited to a compact parking area; if the target plate occupies too few pixels, move the camera closer, split the row or use a dedicated LPR view. Do not compromise the parking view to double as a corridor camera.

**Mount and aim with the LED visible.** The pan range is 0–60° and tilt 0–30°. Set the bracket so the LED ring is visible from the approach, not hidden behind a beam, pipe or column. Aim each lens at its assigned bays; for the dual-lens model, verify that each channel covers the intended side and that no bay is duplicated or missed. Lock the adjustment and photograph the final view. Record the ceiling height, lens tilt, bay coordinates and any obstruction.

**Power and daisy-chain.** Use the documented DC 12 V supply or the specified dual-input PoE arrangement. The manual's PoE line is non-standard, so confirm the injector, cable and pinout before connecting a generic switch. If daisy-chaining, use the optional AC adapter and stay within the documented maximum of six cameras. Measure voltage at the first and last camera under load. A camera that reboots when its LED turns on is usually a power-budget or cable problem, not an analytics bug.

**Cable and environmental protection.** Use a drip loop even in an indoor garage where condensation or cleaning water can run along a conduit. Keep connectors off the floor, support the cable and seal unused ports. The body is IP65 and the surge rating is 6 kV, but neither replaces a proper earth/bond and cable route. Keep the lens free of dust, exhaust soot and cleaning spray; use an approved cloth and avoid solvents that attack the window coating.

**A security camera is an outdoor or industrial networked appliance.** Its reliability depends on the mounting steel, cable gland, surge path, earth bond, PoE budget, maintenance access and network route as much as on the camera itself. Keep documented bend radii and connector clearances; support long cable runs independently; use the specified weatherproof junction or mounting accessory where a connection is exposed. Seal unused ports, route drip loops below entries, check that the sunshade does not trap heat, and leave clear access for cleaning, focus, SD-card service and reset. On a pole or gantry, confirm that the structure, wind load and fastener class suit the camera and bracket.

**Site acceptance plan.** Record a day image and a low-light image, one test vehicle in each bay, an empty bay, a special-space state, a plate recognition sample, the LED colour seen from the approach and the HTTP/TCP/MQTT event at the receiving system. Confirm the report interval and the platform's last-seen threshold. Run a power-cycle, network-loss and camera-reboot test. If the site has a ramp or bright entrance, repeat the plate test at the brightest hour and at night with the garage lighting as it will operate.

**Commissioning needs both images and metadata.** Record the lens direction, focus position, field of view in metres at the working distance, analytics polygons, privacy masks, resolution, frame rate, bitrate, storage policy and alarm destinations. Capture a daytime and a low-light sample, then test each analytics rule with a controlled subject. Confirm that the network route supports the required live view, playback and event traffic; a low-bandwidth cellular link may carry metadata reliably while struggling with a high-bitrate main stream. Reserve capacity rather than assuming that a “4G” or “5G” label removes the need to measure uplink throughput.

### First access, live view, analytics and storage commissioning

**First login and clock.** The reviewed manual uses default address 192.168.5.190. The first username is admin and a custom password is set; security questions can be configured. Set the time zone, NTP and correct local time before configuring parking events. Change the password immediately, record the owner and limit management access. Confirm the model/channel count and firmware build; the manual and product page differ on the per-channel space limit, so do not assume a six-space design until the running UI confirms it.

**Live view and parking configuration.** Check the H.264 live view in a supported modern browser. Open the parking module, enable parking-space detection, select the country/region, draw each bay and assign the physical number. Set the green/red/blue and special-space rules and any flashing mode. Configure the indicator linkage and the audio output if used. Test the LED mapping from the driver's approach and from the maintenance walkway; a colour that is correct on the screen but invisible from the lane is not a usable guidance signal.

**Plate and attribute configuration.** Confirm the local country/region, plate format, recognition mode and minimum plate pixel size. Vehicles must be at a sensible angle and speed for the mounted view. Test a clean plate, a dirty or damaged plate, a van and a car with a roof load. Record which attributes are actually available and whether the platform expects them. If the site requires overstay or billing evidence, define how the entrance timestamp is captured and stored; the camera reports events but is not itself a billing ledger.

**Reporting.** Configure HTTP(S), TCP or MQTT as documented. Use a unique device ID, endpoint, credential and topic/URL, TLS where supported and a clear retry policy. Set the periodic report interval within the documented 5–3600 s range and decide whether state changes are also sent immediately. Capture a trigger report and a periodic report; compare the field names, timestamps, space IDs, occupancy states and plate values. Confirm the receiver can deduplicate and will flag a stale camera.

**Handover.** Record the label photo, model, channel layout, firmware, IP address, credential owner, bay map, LED map, plate region, report endpoint, interval, storage/retention if applicable, test images and final view. Give the operator a short recovery guide for a power loss, network loss, swapped cable and camera reboot. Do not leave a test vehicle event or a default password in production? Clear the test state and verify the platform shows the real current occupancy before the garage opens.

**Acceptance should be rule-by-rule.** For each enabled analytics function, record a positive test, a negative test and a boundary case such as a vehicle at the far edge of the zone. Confirm the event text, snapshot, timestamp, channel, zone and plate or vehicle attribute at the receiving system. Check that playback aligns with the recorded event and that a network outage leaves the intended local recording or ANR behaviour. Export a configuration backup without credentials if the platform supports a sanitised copy, list the exact firmware and optional licence state, and record who owns the camera, storage medium and integrations. This is more useful than a generic “camera online” note.

### VMS, ONVIF, RTSP, API and event-platform integration

**The parking platform is the primary integration.** The camera's job is to report space state, plate and attributes. The platform owns the space map, guidance signs, availability totals, overstay rules and user interface. Freeze the JSON schema: device/space ID, occupancy, plate, plate colour, vehicle type, vehicle colour, timestamp/time zone, event type and confidence if supplied. Confirm whether the camera sends a state change, a periodic report or both. Test a duplicate report and a missed report; the platform must remain coherent.

**HTTP(S), TCP and MQTT are different contracts.** Use HTTPS with certificate validation where supported; use TCP only on a trusted network or with an application-layer tunnel; use MQTT with TLS, per-device credentials and a topic structure that separates site, camera and space. Do not assume that a payload example from the manual matches the installed firmware. Capture the actual output, version the schema and record the sender's clock. A periodic heartbeat is essential to detect a camera that is powered but has stopped updating.

**RTSP and VMS.** The camera exposes RTSP and is described as providing plugin-free H.264 live view. Verify the stream path, authentication, codec, resolution and frame rate with the VMS. Keep the parking analytics stream and the security surveillance stream separate if possible: a garage operator may need a different retention and privacy policy for a general overview than for a plate-recognition bay view. Confirm ONVIF/RTSP support with the VMS vendor rather than assuming every profile.

| Integration      | What the camera exposes                                                 | What the integrator must verify                                                      |
| ---------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Live view        | RTSP/ONVIF stream with main, sub and additional profiles                | Codec, frame rate, bitrate, authentication and port reachability                     |
| Recording        | Local SD/NAS storage, playback and export                               | Retention, capacity, time accuracy, encryption or access control and archive custody |
| Analytics event  | Metadata or snapshot over HTTP(S), TCP, MQTT, alarm output or VMS event | Event name, schema, time zone, deduplication and acknowledgment                      |
| Control          | CGI/API, ONVIF, relay and audio output                                  | Firmware support, permissions, command format and safe fallback state                |
| Fleet management | Configuration and firmware tools, device inventory and update process   | Credential ownership, staged rollout, rollback and asset reconciliation              |

**Lighting and signage are part of the integration.** The platform's guidance logic must agree with the physical LED colours and the overhead signs. A green LED and a “FULL” sign are worse than no guidance. Define the mapping for accessible, EV, reserved and staff spaces; confirm the site's access rules and signage. If the camera has an audio output, ensure any spoken or tonal message is lawful, intelligible, non-distracting and consistent with the platform state.

**Security and privacy.** Restrict the camera's management interface, change default credentials, use a separate account for the parking platform, and log configuration changes. Plate images are personal data in many jurisdictions; set retention, access, export and deletion rules with the site owner. Do not publish a camera view or plate image on a public dashboard. Protect the configuration backup and the storage medium, and verify that a replaced camera does not inherit an old identity or stale space mapping.

**Integration is a contract, not a checkbox.** Freeze the event schema, topic naming, authentication method, retry policy, clock source and retention rule in writing. Use a unique account per integration and remove temporary test accounts. Where a third-party platform is involved, verify the camera's current firmware support and the exact ONVIF profile, codec or API version; generic marketing support is not enough to guarantee playback or analytics transfer. Keep an isolated lab endpoint for firmware validation, and compare an exported image and event payload before and after upgrade.

### Acceptance, lifecycle and operational troubleshooting

**Acceptance:** model and lens/channel count; ceiling height and view; bay map and LED map; occupancy test for every bay; special-space test; plate test for local styles; attribute test; HTTP/TCP/MQTT report and interval; NTP/time; password change; power voltage under LED load; reboot and network-loss test; final image and handover record.

**Maintenance:** clean the lens window and LED ring, check the ceiling mount and cable, verify the view has not shifted after cleaning or maintenance, review occupancy and LPR error trends, confirm the report heartbeat and check power voltage. If a bay is repeatedly wrong, inspect the bay drawing, shadow, parked van, column or lens contamination before changing the algorithm. Update firmware only after reading the release note and confirming the channel-space limit.

**Security and privacy:** use named accounts, change defaults, limit network access, use TLS to the platform, protect the camera configuration and review who can see plate images. Apply privacy masks to fixed private areas and define a retention period for images and events. A parking camera can see people walking through bays; avoid unnecessary facial detail and document the lawful basis and signage for plate capture.

**Fault-finding order.** Start with supply and PoE class, then link LEDs and network addressing, then the local live image, then lens focus and exposure, then analytics geometry and sensitivity, then storage and playback, then event reporting and finally the VMS or application. Save a screenshot of the configuration and the corresponding test event. A day/night difference points to illumination, exposure or IR reflection; a near/far difference points to focus, pixel density or lens angle; a single-bay failure points to region geometry or obstruction. Do not change lens, resolution, bitrate, analytics threshold and firmware all at once: one controlled change gives a defensible result.

**Fault-finding:** no image: power, PoE class/adapter, network and lens cover; wrong occupancy: bay polygon, view shift, vehicle/column occlusion and sensitivity; LPR poor: country/region, plate pixel size, angle, speed, glare or dirt; LED wrong: space-to-LED mapping, colour rule or wiring; no report: IP/DNS, endpoint, credentials, TLS, interval and schema; platform stale: heartbeat, retention or last-seen rule; camera reboots: supply voltage, daisy-chain count, cable and current draw with LED on. Capture the local image, configuration page and one raw report for each fault.

**FAQ.** How many spaces does it cover? Product page: up to 6 on PM3322-E and 3 on PM3322-E/Single; manual: 3 per channel. Is it outdoor? It is an indoor parking product with IP65; confirm the site. Does it read plates? Yes, with country/region and scene-dependent accuracy. What power? PoE 48 V \~0.3 A × 2 non-standard or DC 12 V ±10%. What is the default address? 192.168.5.190. How is it integrated? HTTP(S), TCP or MQTT, plus RTSP/SNMP and other listed protocols. How many daisy-chained cameras? Up to 6 with the optional AC adapter.

![Milesight PM3322-E indoor parking guidance camera](https://www.milesight.com/static/pc/en/security/product/indoor-parking-guidance-camera/2026/banner/4.png)

_The PM3322-E is a ceiling-mounted parking guidance camera with a 3 MP sensor, two 2.8 mm lenses and an LED indicator ring. The reviewed manual and product page differ on the per-channel space limit; confirm the installed firmware. Image: Milesight._ ![Milesight indoor parking guidance scene](https://www.milesight.com/static/pc/en/security/product/indoor-parking-guidance-camera/2026/1/1.png)

_A parking-guidance camera is aimed at defined bays, not at a general corridor. The ceiling height, bay marks, column positions and approach direction determine the occupancy and plate-recognition result. Image: Milesight._ ![Parking bay detection and numbering illustration](https://www.milesight.com/static/pc/en/security/product/indoor-parking-guidance-camera/2026/1/4.png)

_Each bay should be drawn and mapped to its physical label and LED group. Keep the lane, shadows and neighbouring property outside the detection polygon. Image: Milesight._ ![Green available-space indication](https://www.milesight.com/static/pc/en/security/product/indoor-parking-guidance-camera/2026/1/2.png)

_Green is the documented available-space state. Verify that the LED ring for a bay is visible from the approach lane and that the platform and LED agree. Image: Milesight._ ![Red occupied-space indication](https://www.milesight.com/static/pc/en/security/product/indoor-parking-guidance-camera/2026/2/2.png)

_Red is the documented occupied-space state. A single mis-mapped bay can send drivers to the wrong row, so test every bay after installation. Image: Milesight._ ![Blue special-space indication](https://www.milesight.com/static/pc/en/security/product/indoor-parking-guidance-camera/2026/2/3.png)

_Blue is used for a special-space or available-special state. Define the rule for accessible, EV, reserved or other special bays and document the colours and flashing patterns in the site configuration. Image: Milesight._ ![Vehicle attribute recognition illustration](https://www.milesight.com/static/pc/en/security/product/indoor-parking-guidance-camera/2026/2/1.png)

_Plate, plate colour, vehicle type and vehicle colour are listed attributes. Accuracy claims depend on local plates, lighting, angle and vehicle condition; test the actual scene. Image: Milesight._ ![Parking guidance platform integration illustration](https://www.milesight.com/static/pc/en/security/product/indoor-parking-guidance-camera/2026/3/1.png)

_The camera reports occupancy and events to a parking-guidance platform. Confirm the HTTP(S), TCP or MQTT schema and the interval/trigger policy with the platform owner. Image: Milesight._

### Official downloads and reference conflicts

| Official source                             | Link                                                                                                                                                          |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Indoor parking guidance camera product page | https://www.milesight.com/security/product/indoor-parking-guidance-camera                                                                                     |
| Indoor parking guidance camera datasheet    | https://resource.milesight.com/milesight/security/document/datasheet/ipc/traffic/parking-management/milesight-indoor-parking-guidance-camera-datasheet-en.pdf |
| Quick start guide                           | https://resource.milesight.com/milesight/security/document/user-manual/intelligent-traffic/milesight-indoor-parking-guidance-camera-quick-start-guide-en.pdf  |
| User manual v1.0                            | https://resource.milesight.com/milesight/security/document/user-manual/intelligent-traffic/milesight-indoor-parking-guidance-camera-user-manual-v1.0.pdf      |

**Documented conflicts and gaps.**

1. **Six spaces versus three per channel.** The current product page and datasheet describe PM3322-E with up to six spaces and PM3322-E/Single with up to three; the reviewed user manual gives a maximum of three drawable spaces per channel. Treat the total as a two-channel design question and confirm the channel/version with Milesight before committing to a layout.
2. **Power is described as non-standard PoE.** The datasheet lists 48 V \~0.3 A × 2, non-standard. Do not assume a single standard PoE port is sufficient; use the documented supply or adapter and daisy-chain limit.
3. **Accuracy claims are manufacturer numbers.** Occupancy, LPR and attribute accuracy must be validated in the actual garage with local plates, lighting and obstructed bays.
4. **The manual is V1.0.** Firmware and menu labels may be newer or older than the PDF. Capture the actual settings and report format from the installed release.
5. **The report schema is not universal.** HTTP, TCP and MQTT output can differ by firmware and configuration. Confirm field names, timestamps, status definitions and retry behaviour at the receiver.
6. **No hardware testing was performed for this guide.** The specifications and procedures are a documentary synthesis from official sources and should be confirmed on the ordered unit before procurement or deployment.

### Downloads, revisions and validation trail

Use the official sources in this page as primary evidence. Confirm the revision printed on the first page, the model and order code on the label, the ordered radio band and the installed firmware before treating a limit, interface or compatibility statement as current. The OpenELAB retailer comparison workbook is a dated purchasing snapshot: it helps identify a part and price to investigate, not the legal band, exact accessory, firmware behaviour or installer competence. Confirm those in writing before purchase.

This page makes the official documentation auditable; it does not replace it. Where two official sources disagree, the conflict notes below keep both statements visible. The source review date is the date of the documentary check, not a guarantee that a supplier or manufacturer will never publish a later revision.

**Source review date: 28 December 2026.** No hardware testing was performed; all values should be confirmed against the current Milesight documentation before procurement or deployment.

**Related OpenELAB guides:** [Milesight hub](./) · [PMC8266 outdoor parking camera](milesight-pmc8266-fgpe-parking-management-camera.md) · [MS-C8266 5G AIoT camera](milesight-ms-c8266-x4gopc-5g-ai-camera.md) · [Explore AIoT documentation](../aiot-wiki-home-page.md)
