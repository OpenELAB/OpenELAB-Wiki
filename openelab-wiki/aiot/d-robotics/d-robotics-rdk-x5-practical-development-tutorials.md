---
description: >-
  A practical D-Robotics RDK X5 tutorial for Ubuntu 22.04, TROS/ROS 2 Humble,
  BPU inference, cameras, GPIO, CAN, cooling fan control and recovery.
keywords:
  - RDK X5 tutorial
  - RDK X5 Ubuntu 22.04
  - RDK X5 ROS 2 Humble
  - D-Robotics BPU inference
  - RDK X5 camera
  - RDK X5 GPIO CAN
---

# D-Robotics RDK X5 Practical Development Tutorials

{% hint style="info" %}
This tutorial complements the [canonical RDK X5 hardware and development guide](rdk-x5.md). It reorganizes the public Yahboom RDK X5 course topics into an OpenELAB workflow and adds version checks, reproducible checkpoints, safety boundaries and direct links to D-Robotics documentation.
{% endhint %}

## What this guide covers

Use this page when you want to move from a powered RDK X5 to a working Linux, ROS 2/TROS, camera or edge-AI application. It covers the same broad learning path as Yahboom's RDK X5 course, including board introduction, image writing, interfaces, network access, remote login, updates, srpi-config, config.txt, services, RDK commands, Linux, GPIO, image classification, USB/MIPI cameras, binocular depth and RGB cooling-fan control.

The examples target **RDK OS 3.x / Ubuntu 22.04 and TROS Humble**. RDK OS 2.x / Ubuntu 20.04 uses a different Foxy lane. Do not mix packages, overlays, device trees or compiled binaries between those lanes.

## Recommended learning path

| Stage                 | Goal                                                                    | Checkpoint                                               |
| --------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------- |
| 1. Hardware and power | Identify the board, memory, connectors and cooling                      | Board boots without brownouts and temperature is visible |
| 2. Image and network  | Write or verify Ubuntu, connect Ethernet/Wi-Fi and enable SSH           | `cat /etc/os-release`, `uname -m`, and SSH succeed       |
| 3. System tools       | Use `srpi-config`, `config.txt`, services and RDK utilities             | A configuration backup exists before changes             |
| 4. Interfaces         | Prove GPIO, I2C, SPI, UART and CAN with isolated tests                  | Correct device nodes and finite loopback results         |
| 5. Vision             | Capture USB or MIPI frames, then add classification/detection           | A saved frame is valid before inference                  |
| 6. Robotics software  | Install TROS, inspect ROS 2 topics and run a feedback inference example | A rendered result file or ROS topic is verified          |
| 7. Applications       | Add depth, navigation, manipulation or a robot chassis                  | Every sensor, frame and actuator has a documented owner  |

## 1. Identify the board and verify the software lane

Before changing anything, record the exact option, RAM, image and kernel.

```bash
cat /etc/os-release
uname -a
uname -m
cat /etc/version 2>/dev/null || true
rdkos_info 2>/dev/null || true
cat /sys/class/socinfo/soc_name 2>/dev/null || true
```

RDK X5 is an ARM64 board with a Sunrise 5 processor, 10 TOPS INT8 BPU and Ubuntu-based RDK OS. The OpenELAB guide covers 4 GB and 8 GB board/Basic Kit options. A Basic Kit may include a preloaded card, but the card's version must be inspected rather than assumed.

**Expected result:** the host reports `aarch64`, an Ubuntu 22.04 image for the current 3.x lane, and an X5 SoC identity. If the result is X3, X5 Module or an older OS lane, switch to the matching guide.

## 2. Flash or refresh Ubuntu safely

D-Robotics documents Ubuntu 22.04 Desktop and Server images for X5. Use a branded microSD card of at least 16 GB and a stable 5 V/5 A-capable supply. The Type-C power connector is not a data port, and a computer USB port is not an adequate board supply.

1. Download the current X5 image from the [D-Robotics download index](https://developer.d-robotics.cc/rdk_x_doc/en/Quick_start/download).
2. Select an X5 image version supported by the board. The current manual states that X5 Module requires 3.2.0 or later. Record the filename and checksum.
3. Write the image to a spare microSD card using RDK Studio, Rufus or the documented XBurn workflow. Never select the computer's system disk.
4. Insert the card with power removed, connect cooling, then apply power.
5. Confirm the version with the commands in section 1.

For recovery, keep serial access available and follow the [official X5 flashing and miniboot procedure](https://developer.d-robotics.cc/rdk_x_doc/en/Quick_start/system-burn/burn-sd-card). No image write is considered successful until the board boots and the version, network and BPU checks pass.

## 3. Network, SSH and remote development

Use Ethernet for first commissioning. Find the address from the router, a local display or the board's network tools, then connect from a development computer.

```bash
ping <RDK_IP>
ssh <user>@<RDK_IP>
```

After login, create a project directory and keep source, model, configuration and version notes together.

```bash
mkdir -p ~/x5-project/{src,models,config,logs}
printf 'created=%s\n' "$(date -Iseconds)" | tee ~/x5-project/config/session.txt
```

Prefer SSH or serial when a tutorial changes display services, boot files, pinmux or network settings. A remote session prevents a temporary HDMI or desktop failure from becoming a lost control path.

## 4. Updates, srpi-config and config.txt

Update packages only after confirming the network and the correct OS lane.

```bash
sudo apt update
sudo apt upgrade
```

Use `sudo srpi-config` for supported interface and peripheral-bus selections. Reboot after changing pinmux or interface status. Back up boot configuration before editing.

```bash
sudo cp -a /boot/config.txt ~/x5-project/config/config.txt.$(date +%F)
grep -nE 'overlay|spi|i2c|uart|can|camera' /boot/config.txt
```

The 40-pin header uses 3.3 V logic. Physical pin numbers, SoC GPIO numbers and alternate functions are different namespaces. Consult the [X5 connector schematic](https://archive.d-robotics.cc/downloads/hardware/rdk_x5/RDK_X5_IO_CONN_PUBLIC_V1.1.pdf) and the [srpi-config documentation](https://developer.d-robotics.cc/rdk_x_doc/en/System_configuration/srpi-config) before wiring.

## 5. First GPIO, I2C, SPI, UART and CAN checks

Start with a disconnected, low-energy test fixture. Confirm grounds and logic voltage before attaching a sensor or actuator.

```bash
ls -l /dev/gpiochip* /dev/i2c-* /dev/spidev* /dev/ttyS* 2>/dev/null
ip -details link show can0 2>/dev/null || true
```

For GPIO, use the documented `Hobot.GPIO` API and clean up in a `finally` block. For I2C, read a documented identity register. For SPI and UART, use an isolated loopback with a finite byte pattern before connecting the real peripheral.

For CAN, keep the controller enabled and do not take SPI5 with `dtoverlay_spi5_spidev`. A safe local loopback is:

```bash
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 125000 loopback on
sudo ip link set can0 up
candump can0
# In another terminal:
cansend can0 123#10203040
sudo ip link set can0 down
```

**Expected result:** the receiver reports ID `0x123` and payload `10 20 30 40`. Loopback does not prove external termination, a second node or actuator safety. See the canonical guide for the complete pin map and electrical limits.

## 6. USB camera and MIPI camera workflow

Treat camera setup as three separate checks: physical connection, frame acquisition and inference.

### USB camera

```bash
lsusb
v4l2-ctl --list-devices
v4l2-ctl --list-formats-ext -d /dev/video0
ffmpeg -f v4l2 -i /dev/video0 -frames:v 1 ~/x5-project/logs/usb-frame.jpg
```

If `/dev/video0` is absent, inspect the actual device path and permissions. A preview proves capture only. Record resolution, pixel format and frame rate before using a model.

### MIPI CSI camera

Power off before opening the FFC latch. Use the documented 22-pin cable orientation and a sensor/ISP profile that matches the actual module. Select one capture mode, reboot after mode changes and inspect the media topology. Save one frame before adding a detector. The [D-Robotics MIPI camera examples](https://developer.d-robotics.cc/rdk_x_doc/en/Basic_Application/vision/RDK_X5/mipi_camera) and [V4L2 pipeline guide](https://developer.d-robotics.cc/rdk_x_doc/en/Advanced_development/hardware_development/rdk_x5/V4l2) are authoritative for current modes.

## 7. BPU image classification and detection

Use a known sample image first. Keep the model, label file, preprocessing, input size and runtime package versions together.

```bash
source /opt/tros/humble/setup.bash
mkdir -p ~/x5-project/inference
# Copy the matching official example or model assets into this directory.
# Inspect the README/config before running:
find ~/x5-project/inference -maxdepth 2 -type f | sort
```

For a no-camera ROS 2 check, use the official feedback example after TROS is installed:

```bash
source /opt/tros/humble/setup.bash
mkdir -p ~/x5-feedback-check
cp -r /opt/tros/humble/lib/dnn_node_example/config/ ~/x5-feedback-check/
cd ~/x5-feedback-check
ros2 launch dnn_node_example dnn_node_example_feedback.launch.py \
  dnn_example_config_file:=config/fcosworkconfig.json \
  dnn_example_image:=config/target.jpg
```

**Expected result:** the node reports detections and produces a rendered feedback image such as `render_feedback_0_0.jpeg`. Confirm the file visually and keep the exact model/runtime versions. The X5 toolchain and model must match the selected RDK OS lane. Do not copy S100 or X3 libraries into an X5 installation.

## 8. ROS 2 and TROS development

TROS is D-Robotics' ROS 2 distribution with X5 hardware acceleration and drivers. On RDK OS 3.x it uses ROS 2 Humble APIs. Install from the [official environment preparation guide](https://developer.d-robotics.cc/tros_doc/en/Quick_start/preparation), then source only the intended environment in each shell.

```bash
source /opt/tros/humble/setup.bash
ros2 doctor --report
ros2 topic list
ros2 node list
```

Build ARM64 packages on the target or with a matching cross-compilation workflow. A package compiled directly on x86 is not an ARM64 runtime artifact. Add cameras, codecs, depth, SLAM or Nav2 one subsystem at a time. D-Robotics documents X5 with Ubuntu 22.04/Humble for [Navigation2](https://developer.d-robotics.cc/tros_doc/en/apps/navigation2).

## 9. Binocular depth and robotics applications

A stereo or depth application requires a supported camera pair, calibration, timestamp alignment and a defined frame convention. A pair of cameras that produces two images is not automatically a metric depth system.

Recommended order:

1. Verify left and right image topics independently.
2. Check calibration files and optical frame names.
3. Confirm timestamps and synchronization.
4. Inspect a disparity or point-cloud output on a static scene.
5. Only then connect depth to obstacle avoidance, SLAM, Nav2 or manipulation.

Use the [TROS stereo/depth applications](https://developer.d-robotics.cc/tros_doc/en/apps) and link the exact camera guide used by the project. Keep camera, calibration and frame IDs in the project repository.

## 10. RGB cooling fan control

Yahboom's RDK X5 course includes an RGB fan example. The source identifies a temperature-control board at I2C address `0x0d`. Treat this as an accessory-specific example, not a generic X5 GPIO command. Confirm that the installed Yahboom board/kit contains the same controller before using it.

The documented register operations are:

```python
import time
from smbus2 import SMBus

with SMBus(0) as bus:
    speed = 2       # 1 is maximum in the Yahboom example; 2–9 are increasing values
    bus.write_byte_data(0x0D, 0x08, speed)
    time.sleep(0.05)

    effect = 2      # 0 flowing, 1 breathing, 2 chasing, 3 rainbow, 4 dazzling
    bus.write_byte_data(0x0D, 0x04, effect)
    time.sleep(0.05)

    # To stop the fan or lights:
    bus.write_byte_data(0x0D, 0x08, 0x00)
    bus.write_byte_data(0x0D, 0x07, 0x00)
```

Verify the bus number with `ls /dev/i2c-*` and identify the controller before writing. Stop the fan/light output before removing hardware. The source path reported by Yahboom is `/home/sunrise/software/oled_yahboom`; it is a vendor example path, not a universal RDK path.

## 11. Self-starting services and repeatable deployment

Prototype interactively first. Convert a stable command to a systemd service only after logging, shutdown and recovery are defined.

```ini
[Unit]
Description=RDK X5 application
After=network-online.target
Wants=network-online.target

[Service]
WorkingDirectory=/home/<user>/x5-project
ExecStart=/usr/bin/python3 /home/<user>/x5-project/src/main.py
Restart=on-failure
RestartSec=3
User=<user>

[Install]
WantedBy=multi-user.target
```

Save as `/etc/systemd/system/x5-app.service`, then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now x5-app.service
journalctl -u x5-app.service -f
```

Keep SSH or serial recovery available. Do not auto-start a motion node until the stop condition and physical emergency procedure are tested.

## 12. Troubleshooting quick map

| Symptom                       | First checks                                                                 |
| ----------------------------- | ---------------------------------------------------------------------------- |
| Reboots or black screen       | PWR connector, 5 V/5 A supply profile, cable, cooling, image and microSD     |
| SSH unavailable               | IP address, Ethernet link, service status, firewall and serial console       |
| GPIO/I2C/SPI disappeared      | srpi-config selection, pinmux conflict, reboot, actual device nodes          |
| CAN is missing                | CAN overlay, SPI5 ownership, `ip link`, bitrate and termination              |
| Camera is absent              | FFC orientation, sensor power/reset, driver, selected mode and permissions   |
| Preview works but AI is wrong | Pixel format, resize/letterbox, normalization, labels, model/runtime pairing |
| Performance falls over time   | Thermal inputs, throttling, RAM, ION allocation and pipeline backlog         |
| ROS package fails             | OS/TROS lane, ARM64 build, sourced environment, package versions and logs    |

For a support request, include `rdkos_info`, `cat /etc/os-release`, `uname -a`, installed TROS packages, the exact model/config and the first relevant error log.

## References

* [Yahboom ROSMASTER M1 PRO RDK X5 course index and RGB fan lesson](https://www.yahboom.net/study/ROSMASTER-M1PRO/20763)
* [D-Robotics RDK X3/X5 User Manual](https://developer.d-robotics.cc/rdk_x_doc/en/RDK)
* [D-Robotics system image flashing](https://developer.d-robotics.cc/rdk_x_doc/en/Quick_start/system-burn/burn-sd-card)
* [D-Robotics TROS environment preparation](https://developer.d-robotics.cc/tros_doc/en/Quick_start/preparation)
* [D-Robotics TROS Navigation2](https://developer.d-robotics.cc/tros_doc/en/apps/navigation2)
* [OpenELAB canonical RDK X5 guide](rdk-x5.md)

**Validation status:** source pages were reviewed on 23 December 2026. The tutorial was not executed on physical RDK X5 hardware in this editing session. Commands are version-scoped and include checkpoints so readers can validate their own board before proceeding.
