---
description: >-
  Connect compatible cameras to Sync Hub Pro, distinguish RJ45 sync from
  Ethernet, select the correct adapter and verify a primary-to-secondary
  hardware trigger.
---

# Orbbec Sync Hub Pro: camera wiring and trigger verification

{% hint style="info" %}
[**View Orbbec Sync Hub Pro Multi-Camera Hardware Synchronization Controller on OpenELAB**](https://openelab.io/products/orbbec-sync-hub-pro-controller)

**SKU:** `ORBBEC-Sync-Hub-Pro`

**Model / option:** Sync Hub Pro, professional star-topology synchronization accessory. Verify the label and installed firmware before commissioning.
{% endhint %}

![Sync Hub Pro, professional star-topology synchronization accessory: product image supplied by OpenELAB](../../.gitbook/assets/sync-hub-pro-hero.jpg)

## Product overview

Sync Hub Pro distributes synchronization signals between compatible cameras. It supports **one primary and up to eight secondary cameras** in the manufacturer’s star topology. It does not carry depth images or replace the cameras’ power/data connections. [Official synchronization guide](https://doc.orbbec.com/documentation/Camera%20Accessories/Set%20up%20Cameras%20for%20External%20Synchronization).

## Applications

Multi-view capture, overlapping depth-camera installations and experiments requiring coordinated exposures. First prove two cameras independently, then verify one trigger path before expanding the system.

## Specifications

| Item           | Sync Hub Pro                                                                                   |
| -------------- | ---------------------------------------------------------------------------------------------- |
| Role           | Hardware synchronization signal distribution                                                   |
| Topology       | Star; one primary and up to eight secondary devices                                            |
| Connections    | RJ45 sync ports and camera-specific eight-pin adapters                                         |
| Cable baseline | Straight-through T568B Cat5e or better; official quick-start recommendation below 10 m         |
| Hub power      | USB Type-C, 5 V                                                                                |
| Logic          | Default 1.8 V; selectable 3.3 V or 5 V only when supported by the complete connected interface |

[Hub datasheet, pp. 2–7](https://www.orbbec.com/wp-content/uploads/2023/08/ORBBEC_Datasheet_Multi-Camera-Sync-Hub-2.pdf) and [connection preparation](https://doc.orbbec.com/documentation/Camera%20Accessories/Set%20up%20Cameras%20for%20External%20Synchronization). Camera supply voltage and synchronization logic voltage are separate specifications.

## Hardware and connections

**Do not connect a Sync Hub Pro RJ45 port to a LAN switch or PoE injector.** The RJ45 connector carries the synchronization wiring defined in the hub datasheet, not Ethernet packets. Each camera still needs its normal USB, Ethernet or GMSL power/data path.

Use the adapter made for the camera's physical sync connector. The hub datasheet distinguishes SH1.0 eight-pin adapters for Gemini 2/330 and Astra 2 from GH1.25 adapters for Femto Mega. Newer M8-equipped Ethernet models and other revisions require an explicitly compatible cable; do not force or rewire the older adapter. The camera-end pin numbering differs from RJ45 pin numbering. [Adapter and pin-orientation drawings, pp. 5–6](https://www.orbbec.com/wp-content/uploads/2023/08/ORBBEC_Datasheet_Multi-Camera-Sync-Hub-2.pdf).

With power off, connect the primary camera's sync adapter to the hub's primary port and one secondary camera to a secondary port. Use the documented 5 V USB-C hub supply. Leave logic-voltage selection at the verified compatible setting; raising it is not a general cure for missing triggers. Recheck each camera's allowed levels before changing it.

## Software and development resources

The hub has no image-acquisition SDK of its own. Configure **each camera** with the Viewer/SDK release compatible with that camera and firmware. The official guide provides a Gemini 335 two-camera Viewer test and separate Femto/Astra procedures. Its older MultiDeviceSync JSON example belongs to the documented SDK release; do not assume it is interchangeable with every v2 sample. [Configuration guide](https://doc.orbbec.com/documentation/Camera%20Accessories/Set%20up%20Cameras%20for%20External%20Synchronization).

## Getting started

1. Use two compatible Gemini 335 cameras for the manufacturer's documented baseline. Record both serial numbers and prove depth capture from each independently in free-running mode.
2. Stop streams and power down before attaching the correct camera adapters and straight-through sync cables. Connect one primary and one secondary; retain separate USB data/power links for both cameras.
3. Power the hub through 5 V USB-C and open both devices in a compatible Viewer. In synchronization settings, set the primary to **Software Triggering**, enable trigger output, set one frame per trigger and click **Write**.
4. Set the secondary to **Hardware Triggering**, use the same one-frame count and save its configuration. Star topology does not require forwarding its trigger output.
5. Enable the depth streams, then select **Trigger Once** on the primary. Verify that both devices deliver the requested frames. No secondary depth frames before a trigger can be normal in this mode.
6. Repeat the trigger test, inspect device timestamps and record the observed offset. Restore free-running mode when disconnecting synchronization so a persistent hardware-trigger setting does not look like a failed camera later.

**Expected result:** one software-trigger action on the primary produces the configured capture on both cameras. This proves the trigger path; quantify timing separately before claiming a synchronization tolerance. Use the dedicated official procedure for Femto or Astra rather than reusing these Gemini settings. [Viewer verification steps](https://doc.orbbec.com/documentation/Camera%20Accessories/Set%20up%20Cameras%20for%20External%20Synchronization).

## Troubleshooting and FAQs

| Symptom / question                      | Checks and recovery                                                                                                                           |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Secondary has no depth image            | Check whether it is waiting for hardware trigger; issue Trigger Once, then check primary output enable and saved settings.                    |
| Primary works, secondary never responds | Confirm primary/secondary port roles, adapter model, straight-through cable and camera logic compatibility with power off.                    |
| Frames arrive but timestamps differ     | Confirm hardware timestamp domain, delays, frame count and exposure settings. Host receipt timestamps are not proof of synchronized exposure. |
| ToF cameras interfere                   | Use the Femto-specific delay procedure and measured exposure timing; do not apply a stereo zero-delay assumption.                             |
| Does the hub power all cameras?         | No. Budget each camera's supply independently and retain its data connection to the host.                                                     |

## Downloads and technical documents

* [Sync Hub Dev/Pro datasheet v1.0, wiring and connector drawings](https://www.orbbec.com/wp-content/uploads/2023/08/ORBBEC_Datasheet_Multi-Camera-Sync-Hub-2.pdf)
* [External synchronization guide and model-specific Viewer tests](https://doc.orbbec.com/documentation/Camera%20Accessories/Set%20up%20Cameras%20for%20External%20Synchronization)
* [Accessory CAD index](https://doc.orbbec.com/documentation/Camera%20Accessories/CAD%20Files%20for%20Camera%20Accessories)

## References and validation

Sources and catalog identity reviewed on 9 December 2026. The first-run procedure is source-reviewed; software compilation and physical camera tests were not performed. Record the serial number, firmware, SDK/Viewer version, transport, stream profile and test scene when reproducing it. Return to the [Orbbec product guides](./).
