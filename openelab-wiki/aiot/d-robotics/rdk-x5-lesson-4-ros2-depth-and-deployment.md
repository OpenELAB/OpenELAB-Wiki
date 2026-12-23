---
description: >-
  Build RDK X5 robotics applications with TROS Humble, stereo depth, Nav2,
  systemd services and Yahboom-compatible RGB fan control.
keywords:
  - RDK X5 ROS 2 Humble
  - RDK X5 TROS
  - RDK X5 stereo depth
  - RDK X5 RGB fan
  - RDK X5 Nav2
---

# RDK X5 Lesson 4: ROS 2, Depth and Deployment

{% hint style="info" %}
This lesson uses TROS on RDK OS 3.x / Ubuntu 22.04. TROS is version-coupled to the OS image. Follow the official preparation guide before installing packages.
{% endhint %}

## Prepare TROS

Follow [D-Robotics environment preparation](https://developer.d-robotics.cc/tros_doc/en/Quick_start/preparation), then inspect the graph:

```bash
source /opt/tros/humble/setup.bash
ros2 doctor --report
ros2 topic list
ros2 node list
```

Build packages for ARM64. An x86 build is not an ARM64 runtime artifact.

## Stereo depth workflow

Two cameras do not automatically produce metric depth. Confirm:

1. Left and right image topics.
2. Calibration files and optical frame names.
3. Timestamp alignment and synchronization.
4. Disparity or point-cloud output on a static scene.
5. Frame conventions before connecting SLAM or Nav2.

D-Robotics documents X5 with Ubuntu 22.04/Humble for [Navigation2](https://developer.d-robotics.cc/tros_doc/en/apps/navigation2). Add navigation only after the sensor and transforms are stable.

## Yahboom RGB fan compatibility note

Yahboom's lesson uses a temperature-control board at I2C address `0x0d`. This is accessory-specific and must not be presented as a generic X5 interface. Confirm the controller before writing registers.

```python
import time
from smbus2 import SMBus

with SMBus(0) as bus:
    bus.write_byte_data(0x0D, 0x08, 2)  # speed example
    time.sleep(0.05)
    bus.write_byte_data(0x0D, 0x04, 2)  # chasing-light effect
    time.sleep(0.05)
    bus.write_byte_data(0x0D, 0x08, 0)
    bus.write_byte_data(0x0D, 0x07, 0)
```

Verify the actual I2C bus and controller before use. Stop output before removing hardware.

## Self-starting application

Prototype interactively, then create `/etc/systemd/system/x5-app.service`:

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

Enable and inspect it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now x5-app.service
journalctl -u x5-app.service -f
```

Keep serial or SSH recovery available. Do not auto-start motion software until stop conditions and emergency procedures are tested.

## Troubleshooting

* ROS nodes fail: verify OS/TROS lane, source only the intended environment and inspect package versions.
* Depth is noisy: verify calibration, synchronization, exposure and frame IDs.
* Fan writes fail: verify the accessory controller and I2C bus instead of changing random addresses.
* Service loops: run the command manually, inspect `journalctl`, then correct paths and permissions.

## Related guides

* [RDK X5 canonical guide](rdk-x5.md)
* [RDK X5 practical tutorial hub](d-robotics-rdk-x5-practical-development-tutorials.md)
