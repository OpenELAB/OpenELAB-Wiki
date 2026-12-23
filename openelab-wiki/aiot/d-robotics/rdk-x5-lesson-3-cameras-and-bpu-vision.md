---
description: >-
  Capture USB and MIPI camera frames on D-Robotics RDK X5, validate formats and
  run repeatable BPU image classification or detection.
keywords:
  - RDK X5 camera
  - RDK X5 MIPI camera
  - RDK X5 USB camera
  - RDK X5 BPU inference
---

# RDK X5 Lesson 3: Cameras and BPU Vision

{% hint style="info" %}
Separate physical connection, frame capture and inference. A preview proves only that a frame exists. The model, preprocessing, runtime and camera profile must also match.
{% endhint %}

## USB camera first result

```bash
lsusb
v4l2-ctl --list-devices
v4l2-ctl --list-formats-ext -d /dev/video0
ffmpeg -f v4l2 -i /dev/video0 -frames:v 1 ~/x5-project/logs/usb-frame.jpg
```

Open the saved image and record its resolution, pixel format and frame rate. If `/dev/video0` is absent, use the path reported by `v4l2-ctl` and check permissions.

## MIPI CSI camera

Power off before opening the FFC latch. Use the documented 22-pin cable orientation, a supported sensor and the correct ISP profile. Select one capture mode, reboot after changing it and inspect the media topology. The official [MIPI camera guide](https://developer.d-robotics.cc/rdk_x_doc/en/Basic_Application/vision/RDK_X5/mipi_camera) and [V4L2 guide](https://developer.d-robotics.cc/rdk_x_doc/en/Advanced_development/hardware_development/rdk_x5/V4l2) define the current modes.

Start with one saved frame. Add scaling and encoding only after that frame is valid. Add inference last.

## BPU inference from a static image

Keep model, labels, preprocessing, input dimensions, quantization and runtime versions together. Use the X5 toolchain paired with the installed OS lane.

For a TROS feedback check:

```bash
source /opt/tros/humble/setup.bash
mkdir -p ~/x5-feedback-check
cp -r /opt/tros/humble/lib/dnn_node_example/config/ ~/x5-feedback-check/
cd ~/x5-feedback-check
ros2 launch dnn_node_example dnn_node_example_feedback.launch.py \
  dnn_example_config_file:=config/fcosworkconfig.json \
  dnn_example_image:=config/target.jpg
```

Expected result is a detection log and a rendered file such as `render_feedback_0_0.jpeg`. Confirm the file visually. A startup log alone is not evidence of inference.

## Debugging wrong results

Check, in order:

1. Input pixel format and channel order.
2. Resize, crop and letterbox reversal.
3. Normalization and quantization.
4. Label file and class order.
5. Model/runtime/toolchain pairing.
6. Camera calibration and exposure.

Do not copy S100 or X3 libraries into an X5 installation.

## Next lesson

Continue with [Lesson 4: ROS 2, Depth and Deployment](rdk-x5-lesson-4-ros2-depth-and-deployment.md).
