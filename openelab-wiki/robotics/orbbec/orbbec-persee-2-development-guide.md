---
description: >-
  Boot Persee 2 with its 12 V adapter and HDMI display, identify the onboard OS,
  preview depth and plan software maintenance around the official lifecycle
  dates.
---

# Orbbec Persee 2: onboard RGB-D development and first boot

{% hint style="info" %}
[**View Orbbec Persee 2 RGB-D Depth Camera and Edge AI Computer on OpenELAB**](https://openelab.io/products/orbbec-persee2-depth-camera-computer)

**SKU:** `ORBBEC-Persee2`

**Model / option:** Persee 2, 4 GB RAM / 32 GB eMMC. Verify the label and installed firmware before commissioning.
{% endhint %}

![Persee 2, 4 GB RAM / 32 GB eMMC: product image supplied by OpenELAB](../../.gitbook/assets/persee-2-hero.jpg)

## Product overview

Persee 2 combines a depth camera and an Amlogic A311D computer. Applications run on the embedded Android or Ubuntu system; it is not simply a USB webcam. Its Type-C port is documented for debugging and firmware update. [Product specifications](https://www.orbbec.com/products/camera-computer/persee-2-2/).

**Lifecycle:** Orbbec announced EOL on 10 June 2026, with end of marketing on **30 December 2026** and end of service/support on **30 December 2028**. These are manufacturer milestones; consult the OpenELAB listing for actual inventory and order terms. [Official announcement](https://new-orbbec3d-s3.s3.amazonaws.com/wp-content/uploads/2026/06/17110310/ENPersee-2-EOL-Announcement.pdf).

## Applications

Local RGB-D applications, indoor interaction prototypes and existing Persee deployments requiring integrated compute. For a new long-lived design, evaluate the lifecycle and the manufacturer’s suggested separate camera plus development-board architecture; it is not a drop-in software replacement.

## Specifications

| Parameter                     | Persee 2                                                                            |
| ----------------------------- | ----------------------------------------------------------------------------------- |
| Compute                       | Amlogic A311D, four Cortex-A73 and two Cortex-A53 cores, NPU                        |
| Memory / storage              | 4 GB RAM / 32 GB eMMC                                                               |
| Depth                         | Active stereo; 0.2–10 m; up to 1280 × 800 at 30 fps                                 |
| Depth FOV                     | 91° H × 66° V                                                                       |
| OS documented by manufacturer | Android 9.0 or Ubuntu 18.04; inspect the installed image                            |
| Supply                        | DC 12 V / 2 A adapter                                                               |
| Interfaces                    | HDMI 2.0, USB 2.0 Type-A, USB Type-C debug/update, Gigabit Ethernet, audio, MicroSD |
| Operating ambient             | 0–35 °C; maintain airflow                                                           |

These describe the manufacturer configuration, not a guarantee of the OS image on every shipped unit. [System installation guide, pp. 2–3](https://new-orbbec3d-s3.s3.amazonaws.com/wp-content/uploads/2024/01/24003356/ORBBEC_Datasheet_Persee-2.pdf).

## Hardware and connections

Connect a monitor to **HDMI Out** and a keyboard/mouse to the USB host port. Keep ventilation openings clear, then use the matching **12 V / 2 A DC adapter**. The USB Type-C update/debug connector is not the normal DC supply input. Connect Ethernet only after confirming local boot and credentials. [Port diagram, p. 3](https://new-orbbec3d-s3.s3.amazonaws.com/wp-content/uploads/2024/01/24003356/ORBBEC_Datasheet_Persee-2.pdf).

The recovery button is inside the audio-jack area, as shown in the manufacturer guide. Do not hold it during ordinary startup. Imaging and recovery erase or replace software; first preserve application data and obtain the exact Persee image and tool from the manufacturer.

## Software and development resources

Start with the **preinstalled Orbbec Viewer and SDK matched to the onboard image**. The official store describes Viewer preinstallation; the installation guide documents Android 9.0 and Ubuntu 18.04. Record OS, CPU architecture, SDK and firmware before installing wrappers. A current x86 desktop SDK package cannot be assumed to run on this ARM board. [Official store](https://store.orbbec.com/products/persee-2) · [System guide](https://new-orbbec3d-s3.s3.amazonaws.com/wp-content/uploads/2024/01/24003356/ORBBEC_Datasheet_Persee-2.pdf).

Use the [Orbbec SDK repository](https://github.com/orbbec/OrbbecSDK) for API reference and the manufacturer's matching ARM/image package for deployment. This guide does not claim that the latest SDK v2 is validated on the factory Ubuntu 18.04 image. OS upgrades, NPU conversion and recovery images require their own version-specific validation.

## Getting started

1. Prepare the supplied adapter, HDMI display, input device and a matte target at approximately 1 m. Leave the debug/update Type-C cable disconnected for normal boot.
2. Attach HDMI and input devices, then connect DC power. Confirm that Android or Ubuntu reaches its local desktop rather than a firmware-burning screen.
3. Record the installed OS/build. For the factory Ubuntu image described by the manual, the initial account is `orbbec` / `orbbec`; change that password before network use. A previously configured unit may have different credentials.
4. Launch the onboard Orbbec Viewer from the installed applications. Select its integrated camera and start a supported depth profile; begin with depth alone, then add RGB.
5. Move the target and inspect the depth preview. Save a short recording or screenshot and note the model, firmware, Viewer build and enabled profile.
6. If Viewer is absent, obtain the package matched to the installed Persee image. Do not replace the OS merely to resolve an application shortcut or library-path problem.

**Expected result:** the onboard system boots normally and its local Viewer produces a depth image that changes with the target. This confirms local acquisition, not remote streaming or NPU inference. [System/port guide](https://new-orbbec3d-s3.s3.amazonaws.com/wp-content/uploads/2024/01/24003356/ORBBEC_Datasheet_Persee-2.pdf) and [preinstalled software description](https://store.orbbec.com/products/persee-2).

## Troubleshooting and FAQs

| Symptom / question                   | Checks and recovery                                                                                                                       |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| No display                           | Confirm DC adapter and HDMI input, test another display/cable, and ensure the recovery button is released.                                |
| Desktop works but no depth           | Check the onboard Viewer package and camera firmware first; close competing camera applications. Capture logs before reinstalling.        |
| PC does not see a webcam over Type-C | That port is documented for debug/update. Use the onboard application or implement an explicit network service.                           |
| Can generic Ubuntu be flashed?       | Use only a verified Persee system image and its documented recovery process; a generic ARM image does not establish driver compatibility. |
| Is 10 m always usable?               | No. Validate illumination, reflectivity and profile; minimum distance and depth holes remain relevant.                                    |

## Downloads and technical documents

* [Persee 2 system installation guide, ports and dimension drawings](https://new-orbbec3d-s3.s3.amazonaws.com/wp-content/uploads/2024/01/24003356/ORBBEC_Datasheet_Persee-2.pdf)
* [Orbbec SDK repository](https://github.com/orbbec/OrbbecSDK)
* [Official lifecycle announcement](https://new-orbbec3d-s3.s3.amazonaws.com/wp-content/uploads/2026/06/17110310/ENPersee-2-EOL-Announcement.pdf)

The installation guide contains image/tool download links. Availability and image integrity must be checked before any recovery operation; no firmware flashing was performed for this page.

## References and validation

Sources and catalog identity reviewed on 9 December 2026. The first-run procedure is source-reviewed; software compilation and physical camera tests were not performed. Record the serial number, firmware, SDK/Viewer version, transport, stream profile and test scene when reproducing it. Return to the [Orbbec product guides](./).
