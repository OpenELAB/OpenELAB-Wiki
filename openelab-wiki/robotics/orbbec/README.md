---
description: >-
  Orbbec guides for all 19 OpenELAB products: Gemini USB, GMSL and Ethernet
  cameras, Femto, Persee 2 and Sync Hub Pro, with exact SKU and variant
  guidance.
---

# Orbbec

Orbbec develops 3D cameras and depth-sensing technology for machines that need to understand their surroundings. Its cameras provide depth data for robot perception, close-range manipulation, spatial measurement, and interactive systems.

[Browse Orbbec products on OpenELAB](https://openelab.io/collections/orbbec)

## Popular product guides

Products in the OpenELAB Top200 net-sales snapshot for 17 August–17 November 2026, ordered by their original sales rank. Shared model-family guides appear once; match the exact model, SKU and purchased option. This dated sales order is separate from manufacturer website-traffic ranking.

| Product guide                                                                                       | Models / order codes                                                              |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| [Orbbec Gemini 435Le: PoE depth streaming and network setup](orbbec-gemini-435le-user-manual.md)    | ORBBEC-Gemini435Le                                                                |
| [Orbbec Gemini 330 series: USB and PoE camera integration](orbbec-gemini-330-series-user-manual.md) | ORBBEC-Gemini-336L · ORBBEC-Gemini-335L · ORBBEC-Gemini-336 · ORBBEC-Gemini-335Le |
| [Orbbec Gemini 335: USB depth capture and SDK development](orbbec-gemini-335-user-manual.md)        | ORBBEC-Gemini-335                                                                 |
| [Orbbec Gemini 305: close-range USB wrist-camera development](orbbec-gemini-305-user-manual.md)     | ORBBEC-Gemini-305                                                                 |
| [Orbbec Gemini 2: USB RGB-D and IMU development](orbbec-gemini-2.md)                                | ORBBEC-Gemini2                                                                    |
| [Orbbec Femto Bolt: ToF depth capture and K4A migration](orbbec-femto-bolt-user-manual.md)          | ORBBEC-Femto-Bolt                                                                 |
| [Orbbec Gemini 305g: GMSL2 wrist-camera integration](orbbec-gemini-305g-development-guide.md)       | ORBBEC-Gemini-305G                                                                |
| [Orbbec Femto Mega: PoE and USB ToF camera development](orbbec-femto-mega-user-manual.md)           | ORBBEC-Femto-Mega                                                                 |

## Camera integration and documentation

The original Top 200 selection contains eight guides covering eleven listed products. The full Orbbec catalog is now mapped to 16 product/family guides covering 19 OpenELAB products and 20 sales variants, checked on 9 December 2026. The Gemini 2 family reference overlaps the dedicated Gemini 2 guide; each SKU has one preferred entry point in the catalog map. They retain the existing manual diagrams and technical references, with exact-model transport, power, optical range and SDK/firmware compatibility checks added before first capture. Use the model tables to distinguish Gemini 335/336/L/Le, Ethernet 435Le, GMSL 305g and Femto ToF cameras.

Start with a free-running depth capture using a supported profile, then verify units, timestamps and calibration before registration, synchronization or multi-camera work. Custom trigger wiring and firmware updates require the exact connector and version contract stated in the relevant guide. Source/static checks are documented; no physical camera tests are claimed.

## Product range

* Gemini stereo depth-camera families
* Femto depth cameras and RGB-D sensing platforms
* USB and embedded camera options, including rugged GMSL models
* Persee camera computers and multi-camera synchronization accessories

## Product families and examples

| Product      | Typical use                                          | Links                                                                                                                                                   |
| ------------ | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Gemini 336L  | Robot depth perception with a longer stereo baseline | [Gemini 330 series manual](orbbec-gemini-330-series-user-manual.md) · [OpenELAB product](https://openelab.io/products/orbbec-gemini-336l-stereo-camera) |
| Gemini 305   | Close-range robotic wrist and grasping vision        | [Wiki guide](orbbec-gemini-305-user-manual.md) · [OpenELAB product](https://openelab.io/products/orbbec-gemini-305-range-stereo-vision-camera)          |
| Gemini 345Lg | Rugged GMSL2 integration for outdoor robots          | [Wiki guide](orbbec-gemini-345lg-user-manual.md) · [OpenELAB product](https://openelab.io/products/orbbec-gemini-345lg-rugged-stereo-vision-camera)     |
| Gemini 2 XL  | Longer-range RGB-D development                       | [Wiki guide](orbbec-gemini-2-xl-user-manual.md) · [OpenELAB product](https://openelab.io/products/orbbec-gemini-2-xl-long-range)                        |

## Popular applications

* Give mobile robots depth information for obstacle detection.
* Add close-range perception to robotic wrists and grasping systems.
* Develop 3D measurement, people sensing, and interactive applications.

## Additional product guides

These eight guides extend the dated selection above. The two Gemini 2 XL sales options share one guide with separate power requirements.

| Guide                                                                                                   | OpenELAB SKU / option                     |
| ------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| [Orbbec Gemini 2 and 2L: USB setup and model differences](orbbec-gemini-2-series-user-manual.md)        | ORBBEC-Gemini-2L                          |
| [Orbbec Gemini 2 XL: OBox setup and PoE variant guide](orbbec-gemini-2-xl-user-manual.md)               | ORBBEC-Gemini-2XL · ORBBEC-Gemini-2XL-POE |
| [Orbbec Gemini 345Lg: wide-FOV USB and GMSL2 setup](orbbec-gemini-345lg-user-manual.md)                 | ORBBEC-Gemini-345Lg                       |
| [Orbbec Gemini 335Lg: USB validation and GMSL2 integration](orbbec-gemini-335lg-development-guide.md)   | ORBBEC-Gemini-335LG                       |
| [Orbbec Persee 2: onboard RGB-D development and first boot](orbbec-persee-2-development-guide.md)       | ORBBEC-Persee2                            |
| [Orbbec Gemini 338Lg: USB validation and GMSL2 integration](orbbec-gemini-338lg-development-guide.md)   | ORBBEC-Gemini-338Lg                       |
| [Orbbec Gemini 338Le: PoE network setup and depth capture](orbbec-gemini-338le-development-guide.md)    | ORBBEC-Gemini-338Le                       |
| [Orbbec Sync Hub Pro: camera wiring and trigger verification](orbbec-sync-hub-pro-development-guide.md) | ORBBEC-Sync-Hub-Pro                       |

## Choose the integration path

* **USB bench capture:** Gemini 2/2 L and the USB-capable Gemini models; verify each model's supply current.
* **GMSL deployment:** Gemini 335Lg, 338Lg, 345Lg and 305g require a compatible receiver and platform driver.
* **Ethernet:** Gemini 335Le, 338Le, 435Le and Femto Mega have model-specific PoE and network requirements. Gemini 2 XL has separate PoE/non-PoE options and uses SDK v1.
* **Embedded computer:** Persee 2 runs applications onboard. Its official end-of-marketing date is 30 December 2026; see its guide for the support timeline.
* **Synchronization accessory:** Sync Hub Pro routes trigger signals; its RJ45 ports are not Ethernet network ports.

[Explore Robotics documentation](../robotics-wiki-home-page.md) · [OpenELAB Wiki home](../../)
