---
title: Armbian images
layout: page
parent: Custom firmware options
nav_order: 1
---
# Armbian images
{: .no_toc }
### Contents:
{: .no_toc }
- TOC
{:toc}
----

Support for the MKS-Klipad50 board is now integrated in mainline Armbian.

That means, that the kernel (and related stuff) can now simply be updated just like any other package, without any hazzles from overwritten devicetree files and similar problems.

## Download options

- **Latest MKS-Klipad50 [images](https://www.armbian.com/mks-klipad50/) on Armbian**
<!-- - ** Archived MKS-Klipad [images](https://archive.armbian.com/mksklipad50/archive/) on Armbian** -->

### Available image types
- Debian (Trixie) Minimal/IOT
  - Smallest images containing just a minimal set of installed packages
  - Require some work replacing networkd with NetworkManager (for installing KlipperScreen)

- Ubuntu (Noble) Minimal/IOT
  - Smallest images containing just a minimal set of installed packages
  - Require some work replacing networkd with NetworkManager (for installing KlipperScreen)

- Experimental Rolling / Nightly builds (Debian Forky, Ubuntu Plucky) *- Not recommended! -*
  - These are **only for linux experts**. Unless you are familiar with e.g. udev, systemd, shell-scripts and able to debug them on your own, you should not use them.

- Dedicated Applications
  - Make no sense on klipper boards.

## What works well
  - Summarized: Everything that worked with the original image.
  - HDMI-Display (hardwired, "Designware HDMI"): Runs at native 800x480x32.
  - Touchpanel (hardwired, "QinHeng Electronics USB2IIC_CTP_CONTROL", USB-ID 1a86:e5e3): Works as expected.
  - USB2/3/C (running ethernet adapters, webcams, storage, hubs, serial console)
  - External SPI: Tested OK in Klipper using attached ADXL345 sensor.
  - WiFi (rtl8723bs): Always in use, no flaws showed up.
  - Status-LEDs ("gpio-leds" via rk805 gpio-controller): Setting triggers, states, etc. via sysfs works correctly.
  - Internal I2C buses, MMC devices: Device would be "dead" without them working.

## Known issues and limitations
  - RTL8152-USB3-ethernet adapter on USB3-port
    - This specific usb-ethernet adapter tends to stop working in the usb3 port after some time.
      - Constant error messages: `xhci-hcd xhci-hcd.0.auto: WARN: HC couldn't access mem fast enough for slot 1 ep 6`
      - This does not happen when plugged into an USB-2 port.
      - Other devices on that USB-3 port seem not to be affected. (Needs more investigation)
      - After removing the usb-ethernet, the driver needs several seconds before it detects the removal.
        - Once the removal is detected and `usb usb5-port1: attempt power cycle` appears in dmesg output, the adapter seems to work OK after re-inserting it into the same usb3 port.
    - Similar issue: <https://forum.radxa.com/t/rtl8153-usb3-not-working/2888>

  - Backlight not turned off for DPMS powersave
    - Original image behaviour: Identical
    - It is possible to use the gpio-backlight driver by adding a backlight node to the devicetree, then the backlight will be toggled whenever the screensaver gets activated/deactivated.\
      See [Backlight section](backlight.html)
      - There seems to be a bug in current kernels, which does not initialize the driver correctly. Once this gets resolved, I will add backlight support to the devicetree.

## Resolved issues
  - ~~IRQ#33 / IRQ#40 "nobody cared"~~
    - Original image behaviour: IRQ Exception (IRQ#58 instead)
    - These IRQs cause an unhandled IRQ exception some seconds after boot.\
      When this happens, RTC and power buttton stop working
  - ~~Power button~~
    - Original image behaviour: Not working (kernel lacks required option)
    - Pressing this button short now safely shuts down the device (or keep it pressed for 3 seconds to force power off)
  - ~~RTC (hwclock)~~
    - Original image behaviour: Not working
    - The "hwclock" command tends to time out ("hwclock: select() to /dev/rtc0 to wait for clock tick timed out").
  - ~~Bluetooth~~
    - Original image behaviour: Not working
    - The bluetooth hardware can be used e.g. with the `bluez` package

## Device customization (devicetree overlays / dtbo)

Devicetree overlays can be used to modify certain hardware configurations.

To enable these overlays:
- Execute `sudo armbian-config`
- Select "System" --> "Kernel" --> "SY210 - Manage device tree overlays"
- Press SPACE to select/unselect:
  - `rk3328-mksklipad50-v10-v11-wifi.dtbo`
    - Only useful for v1.0/v1.1 boards
    - May improve wifi stability of realtek r8723bs chipset\
      Also add `rtw_ips_mode=0` to your `/etc/modprobe.d/r8723bs.conf`:
```
options r8723bs rtw_power_mgnt=0 rtw_enusbss=0 rtw_ips_mode=0
```
  - `rk3328-mksklipad50-enable-v4l2`
    - Enables some video4linux devices (/dev/video[012] and /dev/media[01])
    - Maybe it is possible to use the hardware video encoder?

