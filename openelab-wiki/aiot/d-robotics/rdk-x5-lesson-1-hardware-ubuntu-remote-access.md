---
description: >-
  Commission a D-Robotics RDK X5 board, verify Ubuntu 22.04, connect Ethernet,
  configure SSH and create a recoverable development workspace.
keywords:
  - RDK X5 setup
  - RDK X5 Ubuntu 22.04
  - RDK X5 image flashing
  - RDK X5 SSH
---

# RDK X5 Lesson 1: Hardware, Ubuntu Image and Remote Access

{% hint style="info" %}
This lesson is an OpenELAB workflow for the [canonical RDK X5 guide](rdk-x5.md). It is written for RDK OS 3.x / Ubuntu 22.04. RDK OS 2.x / Ubuntu 20.04 uses a different ROS and package lane.
{% endhint %}

## Outcome

By the end, you will identify the exact board, boot a supported image, confirm ARM64, connect remotely and save a baseline record.

## Before powering the board

Use a heatsink or active cooler, a stable Type-C supply matching the board recommendation and a microSD card of at least 16 GB for image writing. The Type-C power input is not a data port. Do not use a computer USB port as the board supply.

Check the connector orientation against the [official X5 hardware view](https://developer.d-robotics.cc/rdk_x_doc/en/Quick_start/hardware_introduction/rdk_x5). Disconnect power before changing camera cables, headers or accessories.

## Verify the installed system

Run:

```bash
cat /etc/os-release
uname -a
uname -m
cat /etc/version 2>/dev/null || true
rdkos_info 2>/dev/null || true
cat /sys/class/socinfo/soc_name 2>/dev/null || true
```

Expected results include `aarch64`, Ubuntu 22.04 for the 3.x lane and an X5 SoC identity. Record the output in your project notes. If the board reports X3, X5 Module or an older image, stop and use the matching documentation.

## Flashing a fresh image

1. Download the X5 Desktop or Server image from the [D-Robotics download index](https://developer.d-robotics.cc/rdk_x_doc/en/Quick_start/download).
2. Record the exact filename, version and checksum.
3. Write the image to a spare card with the documented tool. Never select the host computer's system disk.
4. Insert the card with power removed, attach cooling and apply power.
5. Repeat the verification commands above.

Use the [official flashing guide](https://developer.d-robotics.cc/rdk_x_doc/en/Quick_start/system-burn/burn-sd-card) for recovery and boot-media details. A successful write means the board boots and the version, network and BPU checks pass.

## Network and SSH

Use Ethernet for first commissioning. Find the address from the router, display or network manager:

```bash
ip addr
ping <RDK_IP>
ssh <user>@<RDK_IP>
```

Create a workspace:

```bash
mkdir -p ~/x5-project/{src,models,config,logs}
printf 'created=%s\n' "$(date -Iseconds)" | tee ~/x5-project/config/session.txt
```

## Baseline checkpoint

Save the following before installing packages or editing boot files:

```bash
cat /etc/os-release > ~/x5-project/config/os-release.txt
uname -a > ~/x5-project/config/kernel.txt
rdkos_info > ~/x5-project/config/rdkos-info.txt 2>&1 || true
ip addr > ~/x5-project/config/network.txt
```

## Troubleshooting

* Reboots usually indicate inadequate power, cable loss, missing cooling or a bad image.
* No SSH usually means the address, link, service or firewall is wrong. Use serial access to separate Linux failure from network failure.
* A preloaded card does not prove its image version. Always inspect it.

## Next lesson

Continue with [Lesson 2: Linux, Configuration and Hardware I/O](rdk-x5-lesson-2-linux-configuration-and-hardware-io.md).
