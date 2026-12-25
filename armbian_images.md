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

That means, that the kernel (and related stuff) can now simply be updated just like any other package, without any hassles from overwritten devicetree files and similar problems.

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
  - Summarized: Everything that worked in the original image - and a bit more.
  - HDMI-Display (hardwired, "Designware HDMI"): Runs at native 800x480x32.
  - Touchpanel (hardwired, "QinHeng Electronics USB2IIC_CTP_CONTROL", USB-ID 1a86:e5e3): Works as expected.
  - USB2/3/C (running ethernet adapters, webcams, storage, hubs, serial console)
  - External SPI: Tested OK in Klipper using attached ADXL345 sensor.
  - WiFi (rtl8723bs): Always in use, no flaws showed up.
  - Status-LEDs ("gpio-leds" via rk805 gpio-controller): Setting triggers, states, etc. via sysfs works correctly.
  - Internal I2C buses, MMC devices: Device would be "dead" without them working.

## Known issues and limitations
  - Backlight not turned off for DPMS powersave
    - Original image behaviour: Identical
    - It is possible to use the gpio-backlight driver by adding a backlight node to the devicetree, then the backlight will be toggled whenever the screensaver gets activated/deactivated.\
      See [Backlight section](backlight.html)
      - There seems to be a bug in current kernels, which does not initialize the driver correctly. Once this gets resolved, I will add backlight support to the devicetree.

## Resolved issues
  - Solved in Armbian v26.11.10:
    - ~~IRQ#33 / IRQ#40 "nobody cared"~~
      - Original image behaviour: IRQ Exception (IRQ#58 instead)
      - These IRQs cause an unhandled IRQ exception some seconds after boot.\
	When this happens, RTC and power button stop working
    - ~~Power button~~
      - Original image behaviour: Not working (kernel lacks required option)
      - Pressing this button short now safely shuts down the device (or keep it pressed for 3 seconds to force power off)
    - ~~RTC (hwclock)~~
      - Original image behaviour: Not working
      - The "hwclock" command does now work correctly
    - ~~Bluetooth~~
      - Original image behaviour: Not working
      - Only works on v1.2 boards
      - The bluetooth hardware can be used e.g. with the `bluez` package
  - ~~RTL8152-USB3-ethernet adapter on USB3-port~~
    - USB-3 issues seem to have disappeared

## Original Sovol firmware vs. current Armbian setup

| Feature / Aspect | Original Sovol Image (Armbian Buster) | Sovolized Armbian (Trixie / Noble) |
| :--- | :--- | :--- |
| **OS & Security Updates** | **End of Life** (Debian 10 Buster; repositories offline since spring 2024) | **Actively maintained** (Debian 13 Trixie / Ubuntu Noble; standard `apt upgrade` works) |
| **Kernel & DTB Updates** | Updating kernel/DTB bricks display, WiFi & SPI | **Mainline Armbian support** – kernel updates work out of the box |
| **Klipper Ecosystem** | Stuck on old Python 3.7 (modern KlipperScreen / Moonraker plugins fail) | **Current Python 3.13+** – full KIAUH, Klipper, Moonraker, Mainsail, Fluidd & Crowsnest support |
| **Power Button** | Hard power-cut only (no clean shutdown trigger) | **ACPI-style soft shutdown** on short press; forced cut on 3s hold |
| **Hardware RTC (`hwclock`)** | Broken (unhandled IRQ exceptions) | **Working** (`hwclock` supported) |
| **Bluetooth (v1.2 boards)** | Not working | **Working** (AP6212 / BCM43430A1 via `bluez`) |
| **USB Ports & USB Boot** | Legacy U-Boot; USB 3.0 quirks | **Fixed USB 3.0 & U-Boot USB boot** (requires U-Boot update on older installs) |
| **Boot Animation** | Sovol custom kernel bootsplash | Standard Armbian/Plymouth boot screen (original Sovol splash format is incompatible) |
| **KlipperScreen UI & Tweaks** | Custom Sovol theme/icons & first-boot timezone screen | Upstream KlipperScreen (more features, slightly different menu layout) |
| **Power Loss Recovery (PLR)** | Pre-integrated | Available via optional `plr-klipper.deb` package |

### Potential trade-offs to keep in mind
- **Different KlipperScreen look & feel:** Upstream KlipperScreen replaces Sovol's custom icons and "sovol dark" theme with the standard KlipperScreen interface.
- **No original Sovol boot logo:** The proprietary ~250 MB `/usr/lib/firmware/bootsplash.armbian` animation cannot be reused directly with modern Plymouth-based kernels.
- **U-Boot updates are manual:** Running `apt upgrade` updates the Linux kernel and packages, but does not automatically overwrite the bootloader on the eMMC (see [Custom firmware bugfixes](firmware_custom_bugfixes.html#step-2-update-bootloader) if you need newer U-Boot USB-boot fixes).

## Device customization (devicetree overlays / dtbo)

Devicetree overlays can be used to modify certain hardware configurations.

To enable these overlays:
- Execute `sudo armbian-config`
- Select "System" --> "Kernel" --> "SY210 - Manage device tree overlays"
- Press SPACE to select/unselect:
  - `rk3328-mksklipad50-v10-v11-wifi`
    - Only useful for v1.0/v1.1 boards
    - May improve wifi stability of realtek r8723bs chipset\
      Also add `rtw_ips_mode=0` to your `/etc/modprobe.d/r8723bs.conf`:
```
options r8723bs rtw_power_mgnt=0 rtw_enusbss=0 rtw_ips_mode=0
```
  - `rk3328-mksklipad50-enable-v4l2`
    - Enables some video4linux devices (/dev/video[012] and /dev/media[01])
    - Maybe it is possible to use the hardware video encoder?

