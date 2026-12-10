---
description: >-
  Compare Gemini 2 and 2L power, baseline and depth modes; obtain a first USB
  depth stream with the correct SDK firmware pairing and retain the original
  manuals.
---

# Orbbec Gemini 2 and 2L: USB setup and model differences

{% hint style="info" %}
[**View Orbbec Gemini 2L RGB-D Depth Camera with 100 mm Stereo Baseline on OpenELAB**](https://openelab.io/products/orbbec-gemini-2-l-stereo-vision-camera-with-active-ir-technology)

**SKU:** `ORBBEC-Gemini-2L`

[**View Orbbec Gemini 2 RGB-D Stereo Depth Camera with IMU on OpenELAB**](https://openelab.io/products/orbbec-gemini-2-compact-3d-stereo-vision-camera-with-imu)

**SKU:** `ORBBEC-Gemini2`

**Model / option:** Gemini 2 L and original Gemini 2; not Gemini 2 XL. Verify the label and installed firmware before commissioning.
{% endhint %}

## Product overview

Gemini 2 L is the 100 mm-baseline active stereo camera; Gemini 2 uses a 50 mm baseline. Both use USB power/data and onboard depth processing. The original Gemini 2 also has a [dedicated development guide](orbbec-gemini-2.md); this family page is the entry point for Gemini 2 L and the retained comparison manual. [Manufacturer-authored series datasheet](https://files.seeedstudio.com/products/Orbbec/Orbbec_Gemini_2_Series_Datasheet_V1.7_20240316.pdf).

## Applications

RGB-D prototyping, dimensioning experiments and robot perception in the documented lighting and distance envelope. Select the 2 L for its longer baseline only after checking its larger near-field exclusion and higher USB power requirement.

## Specifications

| Parameter            | Gemini 2                           | Gemini 2 L                         |
| -------------------- | ---------------------------------- | ---------------------------------- |
| SKU                  | ORBBEC-Gemini2                     | ORBBEC-Gemini-2L                   |
| Baseline             | 50 mm                              | 100 mm                             |
| Required USB supply  | 5 V, ≥1.5 A                        | 5 V, ≥2 A                          |
| Ideal unbinned range | 0.20–5 m                           | 0.30–7 m                           |
| Depth                | Up to 1280 × 800 at 30 fps         | Up to 1280 × 800 at 30 fps         |
| Binned sparse mode   | Up to 60 fps at reduced resolution | Up to 60 fps at reduced resolution |
| Color shutter        | Rolling                            | Global                             |
| Operating ambient    | 0–40 °C                            | 0–40 °C                            |

[Series datasheet tables, pp. 7–8 and working modes](https://files.seeedstudio.com/products/Orbbec/Orbbec_Gemini_2_Series_Datasheet_V1.7_20240316.pdf). The short-range LDP sensor provides a separate single-point reading; it does not give a full depth image down to zero distance. Older retained brochures contain different peak-power and weight values; use the cited revision and the delivered hardware label for integration.

## Hardware and connections

Connect the camera to a USB 3 data port through its Type-C cable. The 2 L supply path must deliver **5 V / at least 2 A**; a host port labeled USB 3 does not by itself guarantee that current. Use an appropriately powered data hub if needed. Never apply 12 V to the USB port. Keep the eight-pin sync interface disconnected for the first run. It has its own logic-level and orientation contract. Mount using the exact-model drawing rather than assuming the two models share rear screw sizes. [Power and mounting tables](https://files.seeedstudio.com/products/Orbbec/Orbbec_Gemini_2_Series_Datasheet_V1.7_20240316.pdf).

## Software and development resources

The current SDK v2 matrix lists **Gemini 2 L: firmware 1.4.53 minimum, 1.5.2 recommended**, and **Gemini 2: 1.4.92 minimum, 1.4.98 recommended**. Read the selected release’s table before installing or upgrading. Existing SDK v1 applications may have a different compatibility contract. Do not apply one model’s firmware image to the other. [SDK compatibility matrix](https://github.com/orbbec/OrbbecSDK_v2).

## Getting started

1. Identify Gemini 2 or Gemini 2 L from the label and use its required USB supply/current above. Place a matte target approximately 1 m away.
2. Install an SDK v2/Viewer release supporting the exact model and firmware. On Linux, apply the package's documented udev rules and reconnect.
3. Open Viewer, select the matching serial number and record firmware. Start in free-running **Unbinned Sparse Default** mode with an enumerated 1280 × 800, 30 fps depth profile.
4. If the profile is unavailable, use a profile actually returned by the device; do not force 60 fps at the unbinned full resolution. Inspect and record the depth scale.
5. Move the target to confirm changing depth, then enable color and IMU separately. Save the profile and a short capture for later comparison.

**Expected result:** one correct-model device provides a stable updating depth image. Moving the target inside the stereo near limit may remove depth even if the single-point LDP still reports a distance. [Working-mode tables and SDK](https://files.seeedstudio.com/products/Orbbec/Orbbec_Gemini_2_Series_Datasheet_V1.7_20240316.pdf) · [Viewer releases](https://github.com/orbbec/OrbbecSDK_v2/releases).

## Troubleshooting and FAQs

| Symptom                             | Checks and recovery                                                                                                  |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Camera resets with several streams  | Check delivered current, especially the 2 L's 2 A requirement; shorten the data cable and reduce streams.            |
| Near target has no full depth image | Compare the selected mode's near limit; the separate LDP reading does not fill every stereo pixel.                   |
| 60 fps cannot be selected           | Stop streams and choose a supported reduced-resolution binned mode.                                                  |
| Camera missing after SDK change     | Verify model-specific firmware minimum, permissions and loaded library version before considering firmware recovery. |

## Downloads and technical documents

* [Manufacturer-authored Gemini 2 series datasheet hosted by Seeed](https://files.seeedstudio.com/products/Orbbec/Orbbec_Gemini_2_Series_Datasheet_V1.7_20240316.pdf)
* [SDK v2 releases](https://github.com/orbbec/OrbbecSDK_v2/releases)
* [Original Gemini 2 development guide](orbbec-gemini-2.md)

Original product illustrations and manual chapters remain below.

## References and validation

Sources and catalog identity reviewed on 9 December 2026. The first-run procedure is source-reviewed; software compilation and physical camera tests were not performed. Record the serial number, firmware, SDK/Viewer version, transport, stream profile and test scene when reproducing it. Return to the [Orbbec product guides](./).

<details>

<summary>Retained technical reference and original illustrations</summary>

The reference below preserves the earlier material and its links. Use the model-specific commissioning guide above and the cited revision for current compatibility and limits.

## Orbbec Gemini 2 Compact 3D Stereo Vision Camera with IMU

{% embed url="https://openelab.io/products/orbbec-gemini-2-compact-3d-stereo-vision-camera-with-imu" %}

![Official Orbbec Gemini 2 Compact 3D Stereo Vision Camera with IMU product figure](https://cdn.shopify.com/s/files/1/0621/0050/4774/files/ORBBEC-Gemini2-1_de26a629-44a1-40a7-a41a-43d3041a89e3.jpg?v=1781523204)

![Official Orbbec Gemini 2 Compact 3D Stereo Vision Camera with IMU product figure](https://cdn.shopify.com/s/files/1/0621/0050/4774/files/ORBBEC-Gemini2-2_6e1a5149-8242-4444-a67c-4d008386601b.jpg?v=1781523151)

![Official Orbbec Gemini 2 Compact 3D Stereo Vision Camera with IMU product figure](https://cdn.shopify.com/s/files/1/0621/0050/4774/files/ORBBEC-Gemini2-3_97dbd980-9fe7-42f6-84ed-3be8214d7d7a.jpg?v=1781523152)

![Official Orbbec Gemini 2 Compact 3D Stereo Vision Camera with IMU product figure](https://cdn.shopify.com/s/files/1/0621/0050/4774/files/ORBBEC-Gemini2-4_7e68cb80-9192-485e-ae4e-cd8714d22666.jpg?v=1781523210)

![Official Orbbec Gemini 2 Compact 3D Stereo Vision Camera with IMU product figure](https://cdn.shopify.com/s/files/1/0621/0050/4774/files/ORBBEC-Gemini2-5_063f8756-685d-432d-8b51-818a94384b4d.jpg?v=1781523140)

![Official Orbbec Gemini 2 Compact 3D Stereo Vision Camera with IMU product figure](https://cdn.shopify.com/s/files/1/0621/0050/4774/files/ORBBEC-Gemini2-6_9af6c66b-1887-4fd9-b2fd-d6627028c6c8.jpg?v=1781523204)

## Orbbec Gemini 2L Stereo Vision Camera with Active IR Technology

{% embed url="https://openelab.io/products/orbbec-gemini-2-l-stereo-vision-camera-with-active-ir-technology" %}

![Official Orbbec Gemini 2L Stereo Vision Camera with Active IR Technology product figure](https://cdn.shopify.com/s/files/1/0621/0050/4774/files/ORBBEC-Gemini-2L-6_056f5fbd-7e16-4280-801c-5c678a638261.jpg?v=1781523265)

![Official Orbbec Gemini 2L Stereo Vision Camera with Active IR Technology product figure](https://cdn.shopify.com/s/files/1/0621/0050/4774/files/ORBBEC-Gemini-2L-1.jpg?v=1781523264)

![Official Orbbec Gemini 2L Stereo Vision Camera with Active IR Technology product figure](https://cdn.shopify.com/s/files/1/0621/0050/4774/files/ORBBEC-Gemini-2L-2.jpg?v=1781523260)

![Official Orbbec Gemini 2L Stereo Vision Camera with Active IR Technology product figure](https://cdn.shopify.com/s/files/1/0621/0050/4774/files/ORBBEC-Gemini-2L-3.jpg?v=1781523259)

![Official Orbbec Gemini 2L Stereo Vision Camera with Active IR Technology product figure](https://cdn.shopify.com/s/files/1/0621/0050/4774/files/ORBBEC-Gemini-2L-4.jpg?v=1781523259)

![Official Orbbec Gemini 2L Stereo Vision Camera with Active IR Technology product figure](https://cdn.shopify.com/s/files/1/0621/0050/4774/files/ORBBEC-Gemini-2L-5.jpg?v=1781523263)

### 1. Product Brief

#### Gemini 2

The compact Gemini 2 3D camera is based on Active Stereo IR technology and uses Orbbec's custom ASIC for high-quality depth processing. It integrates an IMU and uses a single USB 3.0 cable for power and connectivity. Its wide field of view and depth-sensing range suit robotics and other applications. It operates with the Orbbec SDK in lighting conditions from complete darkness to semi-outdoor environments.

Key features:

* Wide depth field of view: 91° horizontal x 66° vertical
* Depth output range: 0.15 m to 10 m
* Up to 30 fps at 1280 x 800 depth resolution
* USB Type-C power and data connection
* Multi-camera synchronization and 6-DoF IMU

#### Gemini 2L

The Gemini 2L is based on Active Stereo IR technology with a 100 mm baseline and Orbbec's custom ASIC for high-quality depth processing. Its diagonal depth field of view reaches 101°. A proximity sensor provides close-range single-point ranging for a separate single-point near-field reading; it does not eliminate the full-image stereo blind zone, and the integrated IMU supports motion and position tracking. The camera uses one USB 3.0 cable for power and connectivity and operates with the Orbbec SDK from complete darkness to semi-outdoor environments.

Key features:

* Global shutters for both RGB and IR cameras
* Wide depth field of view: 91° horizontal x 66° vertical
* Depth output range: 0.25 m to 10 m
* Up to 60 fps at 640 x 400 and 30 fps at 1280 x 800 depth resolution
* USB Type-C power and data connection
* Multi-camera synchronization, proximity sensor, and 6-DoF IMU

### 2. Product Specifications

#### Model Identification

| Parameter          | Gemini 2                                      | Gemini 2L                                     |
| ------------------ | --------------------------------------------- | --------------------------------------------- |
| Official datasheet | v1.0                                          | v1.1                                          |
| Model              | G20155-15                                     | G20055-15                                     |
| VID/PID            | 0x2BC5/0x0670                                 | 0x2BC5/0x0673                                 |
| Technology         | Active Stereo IR                              | Active Stereo IR                              |
| Shutter type       | IR: global; color: rolling                    | IR: global; color: global                     |
| Wavelength         | 850 nm                                        | 850 nm                                        |
| Baseline           | 50 mm                                         | 100 mm                                        |
| IMU                | 6 DoF; 50-2,000 Hz; float data                | 6 DoF; 50-2,000 Hz; float data                |
| Processing         | Orbbec MX6600 ASIC                            | Orbbec MX6600 ASIC                            |
| Data connection    | USB 3.0 and USB 2.0 Type-C for data and power | USB 3.0 and USB 2.0 Type-C for data and power |
| Mirror mode        | Supported; non-mirrored by default            | Supported; non-mirrored by default            |

#### Gemini 2 Depth Profiles

| Operating mode          | Resolution                          | FPS               | Range                         | Format      |
| ----------------------- | ----------------------------------- | ----------------- | ----------------------------- | ----------- |
| Unbinned Dense Default  | 1280 x 800, 640 x 400, or 320 x 200 | 5, 10, 15, 30     | 0.15-10 m; optimal 0.20-5.0 m | Y16/Y14/RLE |
| Unbinned Sparse Default | 1280 x 800, 640 x 400, or 320 x 200 | 5, 10, 15, 30     | 0.15-10 m; optimal 0.20-5.0 m | Y16/Y14/RLE |
| Binned Sparse Default   | 640 x 400 or 320 x 200              | 5, 10, 15, 30, 60 | Optimal 0.15-2.5 m            | Y16/Y14/RLE |

Gemini 2 depth FoV is 91° horizontal x 66° vertical.

#### Gemini 2L Depth Profiles

| Operating mode          | Resolution                          | FPS               | Range                         | Format      |
| ----------------------- | ----------------------------------- | ----------------- | ----------------------------- | ----------- |
| Unbinned Dense Default  | 1280 x 800, 640 x 400, or 320 x 200 | 5, 10, 15, 30     | 0.25-10 m; optimal 0.30-7.0 m | Y16/Y14/RLE |
| Unbinned Sparse Default | 1280 x 800, 640 x 400, or 320 x 200 | 5, 10, 15, 30     | 0.25-10 m; optimal 0.30-7.0 m | Y16/Y14/RLE |
| Binned Sparse Default   | 640 x 400 or 320 x 200              | 5, 10, 15, 30, 60 | Optimal 0.25-5.0 m            | Y16/Y14/RLE |
| Dimensioning            | 1280 x 800, 640 x 400, or 320 x 200 | 5, 10, 15, 30     | Optimal 0.30-4.0 m            | Y16/Y14/RLE |

Gemini 2L depth FoV is 91° horizontal x 66° vertical.

#### RGB Profiles

| Model     | Resolution                                                 | FPS               | FoV                                       | Format     |
| --------- | ---------------------------------------------------------- | ----------------- | ----------------------------------------- | ---------- |
| Gemini 2  | 1920 x 1080, 1280 x 720, 640 x 480, or 640 x 360           | 5, 10, 15, 30, 60 | 16:9 - 86° H x 55° V; 4:3 - 63° H x 50° V | YUYV/MJPEG |
| Gemini 2L | 1280 x 800, 1280 x 720, 800 x 600, 640 x 400, or 640 x 360 | 5, 10, 15, 30, 60 | 94° H x 68° V                             | YUYV/MJPEG |

#### General Specifications

| Parameter             | Gemini 2                                              | Gemini 2L                                                    |
| --------------------- | ----------------------------------------------------- | ------------------------------------------------------------ |
| Operating modes       | Unbinned Dense, Unbinned Sparse, Binned Sparse        | Unbinned Dense, Unbinned Sparse, Binned Sparse, Dimensioning |
| Power consumption     | Average < 2.0 W; peak 7.0 W                           | Average < 3 W; peak 10.0 W                                   |
| Operating environment | 0-40°C; 8-90% RH, non-condensing; indoor/semi-outdoor | 0-40°C; 8-90% RH, non-condensing; indoor/semi-outdoor        |
| Anti-flicker          | 50 Hz and 60 Hz                                       | 50 Hz and 60 Hz                                              |
| Supported functions   | D2C, multi-camera synchronization                     | D2C, multi-camera synchronization                            |
| Dimensions            | 90 x 25 x 30 mm                                       | 124 x 29 x 26 mm                                             |
| Weight                | 98 g                                                  | 152 g                                                        |
| Certifications        | Class 1, RoHS, FCC, CE, REACH, KC                     | Class 1, RoHS, FCC, CE, REACH, KC                            |
| Mounting              | 1 x 1/4-20 UNC; 2 x M3                                | 1 x 1/4-20 UNC; 2 x M3                                       |

Depth accuracy is ≤2% at 1280 x 800, 2 m, and 81% ROI. The test target is a plane with reflectivity greater than 80%. The 81% ROI is the central 81% of the depth map after cropping 5% from the top and bottom. Accuracy is calculated from the root-mean-square distance of valid points to the best-fit plane. Depth data can be measured to 10 m for objects with reflectivity greater than 10%, but actual accuracy varies with distance and target reflectivity.

### 3. Product Information and Interfaces

#### Gemini 2

The camera provides a USB Type-C interface for data and power plus an 8-pin multi-camera synchronization interface. The front assembly includes the stereo IR sensors, color sensor, IR projector, and supporting depth-processing components.

#### Gemini 2L

The camera provides a USB Type-C interface for data transmission and power plus an 8-pin multi-camera synchronization interface. Its front assembly includes the stereo IR sensors, global-shutter color sensor, projector, proximity sensor, and supporting depth-processing components.

### 4. Software Development Kit (SDK)

Orbbec SDK is a modular platform for camera setup and operation. It supports device discovery and control, device configuration, data-stream acquisition and processing, RGB-D registration, frame synchronization, point-cloud acquisition, and validation with Orbbec Viewer. The SDK runs on multiple desktop and embedded platforms; consult the current SDK documentation for supported operating systems and versions.

The SDK can also report the temperature of core camera components, including the laser, IR sensor, and IMU sensor, through API commands.

### 5. Camera Setup and Operation

#### Packing List

* Gemini 2: camera and USB Type-C to USB Type-C data/power cable
* Gemini 2L: package contents depend on box or bulk configuration and can include the camera, USB cable, and tripod

#### Initialization

1. Connect the camera to the host PC with the supplied USB cable.
2. Install the current Orbbec SDK and launch Orbbec Viewer.
3. For Gemini 2, validate the Unbinned Dense Default depth stream at 1280 x 800, the RGB stream at 1920 x 1080, and the IMU stream.
4. For Gemini 2L, validate the Unbinned Dense Default depth stream at 1280 x 800, the RGB stream at 1280 x 800, and the IMU stream.
5. If the camera is not detected or does not respond, unplug all camera cables and reconnect them to the host to reset the camera state.

### 6. Installation Guide

Using the camera outside the specified operating conditions can cause failure or incorrect operation. These limits apply to the environment immediately around the device under all operating conditions. When the camera is installed in an external enclosure, use active thermal control or another cooling method when necessary to keep the device within its specified range.

#### Installation Recommendations

1. When an external housing is used for dust protection, place foam inserts or rubber gaskets between the camera front and the housing.
2. Do not apply external force to the camera chassis during installation.
3. Do not disassemble the chassis or mounting brackets; doing so voids the warranty.

#### Heat Dissipation

1. Keep direct heat sources away from the camera.
2. Maximize free space inside an external housing to reduce operating temperature.

#### Front-Cover Transmittance

Before changing the camera's structural design, ensure that any protective lens installed in front of the camera meets these transmittance requirements:

| Optical band       | Gemini 2 | Gemini 2L |
| ------------------ | -------- | --------- |
| RGB, 420-650 nm    | ≥91%     | ≥91%      |
| IR/LDM, 858 ±20 nm | ≥92%     | ≥91%      |
| LDP, 940 ±30 nm    | ≥92%     | ≥91%      |

#### Cable Design

Use the included USB Type-C cable. If a longer cable is required, use a USB-certified cable that supports both power and data. A length of 1-1.5 m is recommended.

### 7. Safety and Handling

1. Follow the operating instructions. Improper operation can damage internal components.
2. Do not drop the camera or subject it to external force.
3. Do not modify the camera; modifications can cause permanent damage or inaccurate measurements.
4. The camera temperature can rise during extended continuous operation.
5. Do not touch the lenses. Fingerprints can affect image quality.
6. Keep the product away from children and animals.
7. If the host does not recognize the camera, confirm that the cable supports the required power and data transfer, then reconnect the USB cable.
8. This is a Class 1 laser product. Do not stare into the laser for more than 20 seconds.

### 8. Product Drawings

The official datasheets provide front, bottom, side, rear, component, and interface views for mechanical integration. Use the model-specific dimensions and mounting points listed above, and consult the official datasheet before designing an enclosure or bracket.

### 9. Principles of Depth Field of View

The depth field of view describes the angles observed by the IR cameras. For a target distance `Z`, the active horizontal field of view can be evaluated from the calibrated camera intrinsics:







Where:

* `B` is the stereo baseline.
* `cx` is the horizontal coordinate of the principal point in the depth image.
* `fx` is the depth-camera focal length.
* `width` is the depth-image width.
* Active horizontal FoV corresponds to the IR horizontal FoV.

Obtain `cx`, `fx`, and `width` from the SDK depth intrinsics. Calibration parameters differ between individual cameras.

### 10. Multi-Camera Synchronization

Multi-camera synchronization can increase scene coverage, reduce blind spots, capture a scene from multiple angles, and increase the effective aggregate frame rate. Both models use the 8-pin synchronization connector. Follow the SDK instructions when designing a multi-camera or multi-sensor network.

Gemini 2 supports synchronized depth and RGB operation in supported topologies. With auto-exposure disabled, the official datasheet specifies a synchronization time difference of ≤3 ms. Gemini 2L can be integrated with the optional Orbbec Multi-Camera Sync Hub Dev or Multi-Camera Sync Hub Pro.

| Pin | Signal           | Description                                                                                                                                                  |
| --- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | VCC              | Default I/O level is 1.8 V. When a 3.3 V or 5 V drive voltage is supplied, the I/O level can be configured accordingly.                                      |
| 2   | GPIO\_OUT        | Active-high synchronization drive signal. The high interval coincides with IR exposure and can drive an external fill light.                                 |
| 3   | VSYNC\_OUT       | Active-high trigger output for secondary devices.                                                                                                            |
| 4   | TIMER\_SYNC\_OUT | Pulse output used to reset the hardware timestamp of secondary devices.                                                                                      |
| 5   | RESET\_IN        | Hardware reset input. Detection condition: 20 Hz, 50% duty cycle, more than five consecutive cycles; frequency tolerance ±1 Hz and duty-cycle tolerance ±2%. |
| 6   | VSYNC\_IN        | Active-high synchronization trigger input from the primary device; nominal pulse duration 1 ms.                                                              |
| 7   | TIMER\_SYNC\_IN  | Hardware timestamp reset input.                                                                                                                              |
| 8   | GND              | Ground.                                                                                                                                                      |

The pin sequence in the official drawing is shown from the rear of the camera.

### 11. Glossary of Terms

| Term                                    | Definition                                                                                                                         |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| D2C                                     | Depth-to-Color mapping of each depth pixel to the corresponding color image using the cameras' intrinsic and extrinsic parameters. |
| Depth                                   | A video stream in which each pixel represents distance from the sensor instead of color.                                           |
| Depth Camera                            | A depth-imaging module and external interface, typically including an infrared projector, infrared cameras, and a depth processor. |
| FoV                                     | Field of View; the horizontal, vertical, or diagonal angular extent captured by a camera.                                          |
| I2C                                     | A bidirectional two-wire synchronous serial bus used to transfer information between connected devices.                            |
| IR Camera                               | A camera that detects infrared light.                                                                                              |
| IR Flood                                | Infrared illumination used to light the environment.                                                                               |
| ISP                                     | Image Signal Processor used for image post-processing.                                                                             |
| MIPI                                    | Mobile Industry Processor Interface, an open specification for mobile application processors.                                      |
| PCBA                                    | A printed circuit-board assembly containing the depth processor, memory, and other electronic devices.                             |
| Point Cloud                             | A discrete set of data points in three-dimensional space.                                                                          |
| SoC                                     | System on Chip; an integrated circuit that combines the components of a computing system.                                          |
| Not specified in the original reference | To Be Determined; information is expected in a later revision.                                                                     |

### Development Resources

* [Official Gemini 2 datasheet](https://www.orbbec.com/wp-content/uploads/2023/04/ORBBEC_Datasheet_Gemini-2.pdf)
* [Official Gemini 2L datasheet](https://www.orbbec.com/wp-content/uploads/2023/04/ORBBEC_Datasheet_Gemini-2-L.pdf)
* [Orbbec SDK v2](https://github.com/orbbec/OrbbecSDK_v2)
* [Orbbec SDK v2 documentation](https://orbbec.github.io/OrbbecSDK_v2/)
* [Orbbec SDK ROS 2 wrapper](https://github.com/orbbec/OrbbecSDK_ROS2)
* [Orbbec SDK ROS 1 wrapper](https://github.com/orbbec/OrbbecSDK_ROS1)
* [Orbbec SDK Python wrapper](https://github.com/orbbec/pyorbbecsdk)

</details>
