---
description: >-
  Set up Gemini 338Le Gigabit Ethernet and PoE, verify firmware compatibility,
  discover the camera and capture depth without confusing its M8 sync port with
  Ethernet.
---

# Orbbec Gemini 338Le: PoE network setup and depth capture

{% hint style="info" %}
[**View Orbbec Gemini 338Le Gigabit Ethernet PoE 3D Depth Camera on OpenELAB**](https://openelab.io/products/orbbec-gemini-338le-ethernet-camera)

**SKU:** `ORBBEC-Gemini-338Le`

**Model / option:** Gemini 338Le Ethernet camera. Verify the label and installed firmware before commissioning.
{% endhint %}

![Gemini 338Le Ethernet camera: product image supplied by OpenELAB](../../.gitbook/assets/gemini-338le-hero.jpg)

## Product overview

Gemini 338Le combines a 95 mm stereo baseline and IR-bandpass optics with Gigabit Ethernet. It is the network-connected model; Gemini 338Lg uses GMSL2. The first result in this guide uses standard-compliant PoE and one host on the same local network. [Manufacturer page](https://www.orbbec.com/gemini-338le/).

## Applications

Warehouse perception, pallet measurement and industrial RGB-D capture where the camera is separated from the computer. Budget network bandwidth per stream and validate ambient-light performance against the real target.

## Specifications

| Parameter             | Gemini 338Le                                                                  |
| --------------------- | ----------------------------------------------------------------------------- |
| Technology / baseline | Stereo depth, IR bandpass / 95 mm                                             |
| Depth profiles        | Up to 1280 × 800 at 30 fps; 848 × 530 at 60 fps                               |
| Depth FOV             | 90° H × 65° V, ±3° at 2 m                                                     |
| Working / ideal range | 0.25 m–20 m+ / 0.25–6 m; scene dependent                                      |
| Data connector        | M12 X-coded, Gigabit Ethernet                                                 |
| Power                 | IEEE 802.3af PoE, or 9–24 V DC with at least 1 A                              |
| Auxiliary connection  | M8 A-coded power/synchronization interface                                    |
| Environment           | IP67 with matching sealed cables; −10–50 °C at 15 fps, −10–45 °C at 30/60 fps |

[Ethernet datasheet V1.0, covering 335Le and 338Le](https://orbbec-debian-repos-aws.s3.amazonaws.com/product/Orbbec%20Gemini%20330%20Serise%20Datasheet%20for%20Ethernet%20Devices_V1.0.pdf). The single-point near-field sensor is not a full-frame replacement for the stereo minimum range.

## Hardware and connections

For the baseline, connect the camera's **M12 X-coded Ethernet port** through the matching factory cable to an **IEEE 802.3af-compatible PoE switch or injector**. Connect the PC to the LAN side. A normal Ethernet-only PC port does not power the camera. Avoid passive injectors that merely place voltage on a cable.

The alternate DC path requires **9–24 V and at least 1 A** through the correct M8 harness. Use the labeled manufacturer harness and datasheet orientation; do not infer its pin order from the connector's appearance. M8 sync/power is separate from M12 Ethernet. Retain seals on unused connections. [Electrical limits and connector diagrams](https://orbbec-debian-repos-aws.s3.amazonaws.com/product/Orbbec%20Gemini%20330%20Serise%20Datasheet%20for%20Ethernet%20Devices_V1.0.pdf).

## Software and development resources

Use Orbbec SDK v2 and its matching Viewer; the reviewed matrix lists Gemini 338Le firmware **1.8.17** as the minimum and recommended version. Save the actual SDK and firmware versions with your measurements. A generic webcam application cannot replace the Orbbec network-device workflow. [SDK matrix](https://github.com/orbbec/OrbbecSDK_v2).

The manufacturer links this model to the 330-series Ethernet quick start, whose example is labeled 335Le. It documents **192.168.1.10 for 335Le**, not a universally confirmed 338Le factory address. Establish the delivered 338Le address from its configuration or network discovery before assigning the PC subnet. [Network guide](https://doc.orbbec.com/documentation/Orbbec%20Gemini%20330%20Series%20Documentation/Gemini%20330%20Series%20Quickstart%20Guide%20\(Ethernet\)).

## Getting started

1. Prepare one 338Le, its matching Ethernet cable, an 802.3af PoE source and a Gigabit-capable host network interface. Keep other cameras disconnected during initial addressing.
2. Install the supported SDK v2/Viewer package, preserving its runtime libraries. Connect camera → PoE port and host → LAN port, then confirm Ethernet link indicators.
3. Open Viewer and enable network-device enumeration if the release exposes this option. Read the detected camera address and serial number. If a fixed address is supplied with the unit, configure the host's wired adapter to a different unused address in that subnet; preserve the previous adapter settings. Do not assign the camera's own address to the PC.
4. If discovery fails, inspect the delivered camera network settings or the switch's device information, and check local routing/firewall rules for Viewer. Do not copy the 335Le example address as a confirmed 338Le default.
5. Select the detected 338Le, check firmware compatibility and start an enumerated depth-only profile. Use 1280 × 800 at 30 fps only if offered. Aim at a matte target about 1 m away.
6. Confirm motion in the depth image, then add RGB. Record the negotiated link speed, profile, depth scale and firmware. Assign distinct addresses before connecting additional cameras.

**Expected result:** Viewer identifies the correct 338Le serial number and displays a changing depth image over Ethernet. If the address cannot be established, stop at network discovery rather than changing firmware or trigger wiring. [Connection procedure](https://doc.orbbec.com/documentation/Orbbec%20Gemini%20330%20Series%20Documentation/Gemini%20330%20Series%20Quickstart%20Guide%20\(Ethernet\)) · [SDK releases](https://github.com/orbbec/OrbbecSDK_v2/releases).

## Troubleshooting and FAQs

| Symptom                                           | Ordered checks                                                                                                                                            |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No link or power                                  | Verify PoE standard, injector LAN/PoE direction, M12 cable and connector seating.                                                                         |
| Link exists but camera missing                    | Confirm address/subnet, unique IPs, wired routing and application firewall access. Test one camera on an isolated bench network.                          |
| Stream breaks when RGB is enabled                 | Check Gigabit negotiation and shared switch bandwidth; reduce enabled profiles and compare depth-only capture.                                            |
| Valid RGB but poor depth                          | Move inside the ideal range, use a textured matte target and inspect IR/exposure before adding filters.                                                   |
| Can the M8 port connect directly to Sync Hub Pro? | Only through an explicitly compatible interface/cable with verified voltage and pin mapping. The connector does not match the USB models' eight-pin port. |

## Downloads and technical documents

* [Ethernet datasheet V1.0: drawings, M12/M8 interfaces and electrical limits](https://orbbec-debian-repos-aws.s3.amazonaws.com/product/Orbbec%20Gemini%20330%20Serise%20Datasheet%20for%20Ethernet%20Devices_V1.0.pdf)
* [Official Ethernet quick start](https://doc.orbbec.com/documentation/Orbbec%20Gemini%20330%20Series%20Documentation/Gemini%20330%20Series%20Quickstart%20Guide%20\(Ethernet\))
* [SDK v2 and Viewer releases](https://github.com/orbbec/OrbbecSDK_v2/releases)
* [330-series CAD index](https://doc.orbbec.com/documentation/Orbbec%20Gemini%20330%20Series%20Documentation/Download%20CAD%20Files%20\(Gemini%20330%20Series\))

## References and validation

Sources and catalog identity reviewed on 9 December 2026. The first-run procedure is source-reviewed; software compilation and physical camera tests were not performed. Record the serial number, firmware, SDK/Viewer version, transport, stream profile and test scene when reproducing it. Return to the [Orbbec product guides](./).
