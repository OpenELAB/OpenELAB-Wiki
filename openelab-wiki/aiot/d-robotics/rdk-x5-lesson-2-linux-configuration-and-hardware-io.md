---
description: >-
  Learn the RDK X5 Linux tools, srpi-config, config.txt, GPIO, I2C, SPI, UART
  and CAN commissioning with safe verification procedures.
keywords:
  - RDK X5 GPIO
  - RDK X5 CAN
  - RDK X5 srpi-config
  - RDK X5 40 pin header
---

# RDK X5 Lesson 2: Linux, Configuration and Hardware I/O

{% hint style="info" %}
Use this lesson with the [RDK X5 hardware and pin-map reference](rdk-x5.md). Physical pin numbers, SoC GPIO identifiers and alternate functions are different namespaces.
{% endhint %}

## Outcome

You will make a reversible configuration change, inventory Linux device nodes and prove interfaces with low-risk tests before attaching a real peripheral.

## Update and back up

```bash
sudo apt update
sudo apt upgrade
sudo cp -a /boot/config.txt ~/x5-project/config/config.txt.$(date +%F)
grep -nE 'overlay|spi|i2c|uart|can|camera' /boot/config.txt
```

Use `sudo srpi-config` for supported interface selection. Reboot after pinmux changes. Do not edit overlays by copying an X3 or Module example.

## Inventory the hardware interface

```bash
ls -l /dev/gpiochip* /dev/i2c-* /dev/spidev* /dev/ttyS* 2>/dev/null
ip -details link show can0 2>/dev/null || true
```

If a device node is missing, check pinmux ownership and the selected bus configuration before changing code.

## GPIO

Use the documented `Hobot.GPIO` API, select one numbering mode and call cleanup in a `finally` block. The header uses 3.3 V logic. Never drive a 5 V signal into an X5 input, and do not connect a motor or servo directly to a GPIO.

## I2C, SPI and UART

* I2C needs ground, correct logic voltage, pull-ups and the documented address/register format.
* SPI requires the correct chip-select and mode. Use a short isolated loopback before connecting a slave.
* UART crosses host TX to peripheral RX and host RX to peripheral TX. Match baud, framing and flow control.

A loopback proves the host path only. It does not prove the external peripheral is electrically compatible.

## CAN FD

The X5 CAN connector carries CANH, CANL and GND. It is not TTL UART. Keep the CAN driver enabled and do not claim SPI5 with `dtoverlay_spi5_spidev`.

Local loopback:

```bash
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 125000 loopback on
sudo ip link set can0 up
candump can0
# second terminal
cansend can0 123#10203040
sudo ip link set can0 down
```

Expected result is ID `0x123` with payload `10 20 30 40`. Restore the intended bitrate and disable loopback before connecting a second node.

## Configuration recovery

If GPIO, CAN or SPI disappears after a change, compare `/boot/config.txt`, active overlays and the srpi-config selection with the saved copy. Reboot and inspect device nodes again. Keep a serial or SSH recovery path before enabling a service automatically.

## Next lesson

Continue with [Lesson 3: Cameras and BPU Vision](rdk-x5-lesson-3-cameras-and-bpu-vision.md).
