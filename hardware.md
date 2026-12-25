---
title: Hardware
layout: page
nav_order: 2
---
# Hardware
{: .no_toc }
### Contents:
{: .no_toc }
- TOC
{:toc}
----

## MKS-Klipad50

![MKS-Klipad50 v1.2](files/mks-klipad50-1536x864.png)

These single board computers are built by Makerbase and sold as Sovol's "KlipperScreen", an addon  for their SV06/SV07 3D-printers that contains a preinstalled Klipper system. The boards are not sold separately and there is absolutely no information about them on either the Makerbase web site or their github repository. In well-known Makerbase tradition, they don't offer any support or information (at least not to end-users).

## Hardware components

<!-- The boards come with a hard-wired 5-inch HDMI-LCD display and touchpanel (via internal USB), external USB-2/3/C ports, an external SPI port (mainly for the included adxl345-spi acceleration sensor), two external LEDs and 802.11b/g Wifi (2.4GHz, 54MB/s max). -->

- 5-Inch HDMI-Display (hardwired, "Designware HDMI", 800x480x32)
- Touchpanel (hardwired, "QinHeng Electronics USB2IIC_CTP_CONTROL", USB-ID 1a86:e5e3, 2048x2048)
- 2 x USB-2, 1 x USB-3, 1 x USB-C
- External SPI port
- WiFi (rtl8723bs or bcm43430, 2.4Ghz, 54MB/s, 802.11b/g)
- Bluetooth 4.1 + BTLE (AP6212 / BCM43430A1) - v1.2 boards only
- 2 status-LEDs ("gpio-leds" via rk805 gpio-controller)
- System on eMMC card
- Internal I2C bus
- 1GB RAM
- RK3328 Rockchip CPU (Quad-Core ARM Cortex-A53)

## Board revisions

There are three revisions of the board (all are supported by the new Armbian images):
- v1.0 
  - WiFi chip: Realtek RTL8723bs
- v1.1
  - WiFi chip: Realtek RTL8723bs
  - Additional fan connector
- v1.2
  - WiFi chip: Broadcom BCM43430
  - Additional fan connector

Pictures of the 1.0 and 1.1 revisions can be found in this [thread](https://forum.sovol3d.com/t/mks-board-inside/3384/13).


## Hardware Interfaces & Connectors

### External Connectors

- **DC power input** (DC 12V-24V, barrel jack, bottom left): Primary power input (12V–24V DC, usually from the 3D printer's power supply), stepped down internally to 5V (vcc_sys).
- **USB 2.0 host** (USB2.0, white type-A, side): Connected to an internal 4-port USB 2.0 hub on the EHCI controller (usb_host0_ehci / 0xff5c0000), shared with the internal touchscreen controller. Supports USB booting in U-Boot.
- **USB 2.0 host** (USB2.0, white type-A, bottom left): Connected to the RK3328 DWC2 controller (usb20_otg / 0xff580000) configured in host mode. Fully functional under Linux, but disabled in U-Boot (cannot be used for USB booting). Technically OTG capable, but fixed to host mode via DeviceTree (no OTG pin in socket, risk of back-currents).
- **USB 3.0 host** (USB3.0, blue type-A, bottom right): Connected to the RK3328 DWC3 controller (usbdrd3 / 0xff600000). Supports full USB 3.0 SuperSpeed (5 Gbps) and USB booting in U-Boot.
- **USB C debug UART** (D-USB, USB Type-C, bottom right): Onboard USB-to-UART bridge connected to uart2 (serial2 / 0xff130000) at 1,500,000 baud (1500000n8). Also supplies 5V power to the board.
- **SPI ADXL345 connector** (4-pin white JST, bottom right): SPI expansion header for connecting the bundled ADXL345 input-shaping accelerometer, exposed in Linux via /dev/spidev0.0 (spi0 / cs2).
- **Power button**: Momentary ACPI-style power button wired to the RK805 PMIC (GPIO2_A6 IRQ). A short press triggers a clean Linux soft-shutdown (or boots the board when powered off); a long press forces an immediate hardware power-cut.

### Internal Connectors & Components

- **eMMC module socket**: Removable eMMC flash module (mmc1 / 0xff520000, 8-bit HS200). There is no physical SD card slot on the board.
- **Fan header** (FAN, 2-pin JST): Power header for a 24V cooling fan (probably supplied directly from the main 12V-24V DC input voltage).
- **Piezo buzzer**: Onboard buzzer for audible alerts.
- **Wireless antenna connector** (ANT U.FL/I-PEX MHF connector - this is *not* IPEX4/MHF4):
  - Boards v1.0/v1.1: Realtek RTL8723BS SDIO Wi-Fi module.
  - Board v1.2: Ampak AP6212 (Broadcom BCM43430A1 / BCM43438A1) SDIO Wi-Fi + UART0 Bluetooth 4.0 combo module.
- **TOUCH jumpers** (two 3-pin jumpers): Must remain in the upper position for normal operation. (Unverified: Likely routes display/touch signals between the internal LCD connector and an external header, since the built-in touchscreen itself enumerates as a USB HID device on the internal EHCI hub rather than SPI).
- "Hidden" **DOWNLOAD USB-C port**: Can power the board via 5V; does not enumerate as a Rockchip Maskrom USB device when powered solely via USB-C (even with eMMC removed or CH-D+ held — exact purpose remains unverified).
- **Buttons** (RESET & CH-D+):
  - RESET: Hardware reset button for the RK3328 SoC.
  - CH-D+: Likely a recovery/Maskrom button bridging the USB D+ line on power-up to enter Rockchip loader mode (unverified, see "Hidden" DOWNLOAD USB-C port).
- **Supercapacitors** (2-cell BITWELL BWC5R4 355QD, 5.4V, 3.5F): Inherited from the MKS Pi / SKIPR power-loss protection design, but non-functional on the MKS-KLIPAD50
  - Verified via testing: They neither back up the RK805 RTC nor hold up the 5V rail when main 12V–24V power is cut, and the vendor's `makerbase-soft-shutdown.service` logic is left unfinished/commented out). Always use short press of the physical Power Button (working in the new releases) or `poweroff` for a clean shutdown rather than cutting main power directly.
  - Note: On aging boards, failed/shorted supercapacitors can pull down the 5V rail and prevent booting until removed. But the shutdown script can't do anything against that (contradicting certain rumors).
- **Auxiliary MCU & Programming pads** (GND, RST, PDA, PCK, 3V3): Small QFP microcontroller with adjacent SWD/ICP factory flashing pads. (Unverified: likely handles power-button/power-rail sequencing on the board; requires no Linux driver).

### Booting from USB in U-Boot

USB booting is supported on the blue USB 3.0 port and the side (top-right) white USB 2.0 port. To boot from a USB drive via the U-Boot serial console:
```
setenv boot_targets usb
boot
```

## Armbian integration

The Klipad50 boards require the same kernel patches as the MKS-PI/MKS-SKIPR boards, but their devicetree configuration is quite different.

The [MKS-Klipad50](https://www.armbian.com/mks-klipad50) changes are now integrated into mainline Armbian.

The devicetree definitions in the Armbian images have been reverse-engineered from the decompiled dtb of the [original image](https://github.com/Sovol3d/SOVOL_KLIPAD50_SYSTEM) for that board.

See [Armbian images](armbian_images.html) for details how this board is supported.

