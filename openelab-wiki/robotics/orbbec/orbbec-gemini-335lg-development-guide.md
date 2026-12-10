---
description: >-
  Connect Gemini 335Lg, verify power and SDK firmware support, obtain a first
  depth stream, and prepare a compatible Jetson GMSL2 deployment.
---

# Orbbec Gemini 335Lg: USB validation and GMSL2 integration

{% hint style="info" %}
[**View Orbbec Gemini 335Lg IP65 GMSL2 Stereo Depth Camera for Robotics on OpenELAB**](https://openelab.io/products/orbbec-gemini-335lg-stereo-vision-3d-camera-ip65-gmsl2-fakra)

**SKU:** `ORBBEC-Gemini-335LG`

**Model / option:** Gemini 335Lg. Verify the label and installed firmware before commissioning.
{% endhint %}

![Gemini 335Lg: product image supplied by OpenELAB](../../.gitbook/assets/gemini-335lg-hero.jpg)

## Product overview

Gemini 335Lg is a stereo RGB-D camera for robot perception with onboard depth processing. Its visible + near-infrared pass optical filter is a model-specific difference: do not substitute calibration, firmware or exposure assumptions from another Gemini model. Start with a single USB capture, then qualify the separate GMSL host integration. [Manufacturer specifications](https://www.orbbec.com/gemini-335lg/).

## Applications

Mobile-robot perception, pallet and object geometry, and embedded robotic vision. Validate target reflectivity, motion, working distance and illumination in the actual scene before using measurements in a control loop.

## Specifications

| Parameter                | Gemini 335Lg                                                       |
| ------------------------ | ------------------------------------------------------------------ |
| Stereo baseline / filter | 95 mm / visible + near-infrared pass                               |
| Depth output             | Up to 1280 × 800 at 30 fps; select other profiles from enumeration |
| Depth field of view      | 90° H × 65° V, ±3° at 2 m                                          |
| Working / ideal range    | 0.17 m–20 m+ / 0.25–6 m; scene and profile dependent               |
| Sensors                  | Global-shutter IR and color; IMU                                   |
| Interfaces               | GMSL2/FAKRA and USB Type-C                                         |
| Enclosure                | IP65 with appropriate sealed connections                           |
| Ambient temperature      | −10–50 °C at 15 fps; −10–45 °C at 30/60 fps                        |

The manufacturer's maximum range is not a guaranteed accuracy envelope. Use the GMSL datasheet V1.3 for profile, ROI and calibration conditions. [Datasheet](https://orbbec-debian-repos-aws.s3.amazonaws.com/product/Orbbec%20Gemini%20330%20Series%20GMSL%20Datasheet-V1.3.pdf).

## Hardware and connections

Use USB Type-C for the first bench capture and GMSL2 for a supported embedded deployment. USB requires **5 V, at least 1.5 A**. GMSL/FAKRA requires **12 V, at least 0.5 A** at the default laser setting; allow **0.7 A** for the higher-performance setting. These are camera-side requirements, not the total Jetson/deserializer supply budget. Average and peak GMSL consumption are below 3.8 W and 7.5 W respectively in the specified conditions. [Datasheet §5.2](https://orbbec-debian-repos-aws.s3.amazonaws.com/product/Orbbec%20Gemini%20330%20Series%20GMSL%20Datasheet-V1.3.pdf).

A GMSL receiver/deserializer and matching carrier driver are required; a passive USB adapter cannot replace them. Match connector coding, cable assembly and power-over-coax design to the actual camera revision. The current GMSL datasheet describes FAKRA-Z; do not order cables solely from an older photograph. Keep the unused port sealed. Mount without loading the lens cover and provide strain relief.

The eight-pin synchronization port is separate from the USB power path. Use the manufacturer's pin-orientation drawing and model-compatible cable; this guide does not authorize applying camera supply voltage to a trigger pin.

## Software and development resources

Use **Orbbec SDK v2**. The supported-device table reviewed for this guide lists firmware **1.3.46 minimum; 1.8.10 recommended** for Gemini 335Lg. Read the table bundled with the chosen release, because a minimum from the current main branch is not a promise for an older binary. Preserve working firmware until a model-specific update and recovery procedure is available. [SDK compatibility matrix](https://github.com/orbbec/OrbbecSDK_v2).

For GMSL, the official platform-driver table explicitly includes Gemini 335Lg. Select a listed Jetson/carrier/JetPack combination; the current matrix recommends driver V1.2.21. Driver installation is board-specific and may change the kernel/device tree. The USB Viewer baseline does not require this Jetson driver. [Driver matrix](https://github.com/orbbec/MIPI_Camera_Platform_Driver) · [board-specific installation and verification](https://github.com/orbbec/MIPI_Camera_Platform_Driver/blob/main/doc/Orbbec_G300_Series_GMSL_Camera_Driver_Quick_Start_Guide.md).

## Getting started

1. For the initial bench test, use a Windows or Linux host supported by the downloaded SDK v2 release, a USB 3 data cable and a verified 5 V / 1.5 A-capable USB supply path. Leave GMSL and external trigger cables disconnected.
2. Install the release package containing Orbbec Viewer. On Linux, complete the package's udev-rule installation and reconnect the camera. Keep the package libraries/extensions together.
3. Open Viewer and select the exact model and serial number. Record firmware and compare it with the release's supported-device table before changing anything.
4. Select free-running acquisition. Start only a depth profile offered by this device, initially 1280 × 800 at 30 fps if enumerated. Place a matte, textured target about 1 m away. Do not force a profile copied from another transport.
5. Confirm the image updates when the target moves, then add color and IMU one at a time. Inspect the depth scale before converting pixel values to millimetres; exclude invalid zero-depth samples.
6. For GMSL deployment, power everything off; connect the approved camera cable to the deserializer and the deserializer to the specified Jetson carrier. Install the exact board/JetPack driver package from the driver guide, reboot, and repeat the one-camera capture before adding more streams.

**Expected result:** the correct serial number is enumerated and a continuously updating depth image responds to the target. A USB result validates the camera baseline; it does not validate the GMSL carrier, driver or synchronization.

On a provisioned Jetson, these read-only checks help separate driver problems from SDK problems:

{% code collapsedlinecount="10" %}
```bash
cat /etc/nv_tegra_release
uname -r
lsmod | grep -E 'g300|obc_max9296|obc_max96712'
v4l2-ctl --list-devices
```
{% endcode %}

Identify the actual camera video nodes from the listing; do not assume `/dev/video0` belongs to this camera.

[Official driver workflow](https://github.com/orbbec/MIPI_Camera_Platform_Driver/blob/main/doc/Orbbec_G300_Series_GMSL_Camera_Driver_Quick_Start_Guide.md) and [SDK package](https://github.com/orbbec/OrbbecSDK_v2/releases).

## Troubleshooting and FAQs

| Symptom / question                         | Checks and recovery                                                                                                                                                               |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Viewer sees no USB device                  | Check the data cable, delivered 5 V supply, direct host port, Linux permissions and SDK/model firmware pairing. Reconnect only after stopping streams.                            |
| USB works but GMSL does not                | Compare JetPack/kernel, carrier, deserializer, device-tree overlay and driver package. Inspect the enumerated V4L2 devices before changing the SDK.                               |
| One stream stops when another starts       | Reduce to depth only. The driver documents shared-link stream restrictions and a four-stream aggregate limit for affected camera pairs; check the exact board and driver release. |
| Depth holes on shiny or dark targets       | Try a matte target within the ideal range, inspect exposure and ambient light, and compare IR views. Filtering cannot recover absent physical measurements reliably.              |
| Can RGB be requested as MJPEG over GMSL?   | The official driver documents V4L2/YUYV for GMSL, not MJPEG. Enumerate available formats rather than copying USB settings.                                                        |
| Are two simultaneous streams synchronized? | Host arrival time is not exposure synchronization. Validate trigger configuration, hardware timestamps and calibration separately.                                                |

## Downloads and technical documents

* [GMSL datasheet V1.3: electrical limits, connectors and mechanical drawings](https://orbbec-debian-repos-aws.s3.amazonaws.com/product/Orbbec%20Gemini%20330%20Series%20GMSL%20Datasheet-V1.3.pdf)
* [Official GMSL driver and hardware design resources](https://github.com/orbbec/MIPI_Camera_Platform_Driver)
* [SDK v2 releases and Viewer](https://github.com/orbbec/OrbbecSDK_v2/releases)
* [330-series CAD download index](https://doc.orbbec.com/documentation/Orbbec%20Gemini%20330%20Series%20Documentation/Download%20CAD%20Files%20\(Gemini%20330%20Series\))

Download the CAD for the exact model and revision. The common index is not confirmation that every accessory is supplied.

## References and validation

Sources and catalog identity reviewed on 9 December 2026. The first-run procedure is source-reviewed; software compilation and physical camera tests were not performed. Record the serial number, firmware, SDK/Viewer version, transport, stream profile and test scene when reproducing it. Return to the [Orbbec product guides](./).
