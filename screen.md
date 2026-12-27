---
title: Screen rotation
layout: page
parent: Configuring
nav_order: 4
---
# Screen rotation (for KlipperScreen)
{: .no_toc }
### Contents:
{: .no_toc }
- TOC
{:toc}
----

## Background

Screen rotation requires two separate configurations:
- [Display rotation](#display-rotation)
- [Input (touch) rotation](#input-touch-rotation)

## Display rotation

The default display backend for KlipperScreen is XOrg, see [XOrg rotation](#default-backend-xorg).

If you switch to Wayland, display rotation needs to be configured differently, see [Wayland rotation](#alternative-backend-wayland).

### Default backend: XOrg

XOrg reads rotation settings from files in `/etc/X11/xorg.conf.d`.

Set the `Rotate` Option for the `fbdev` Driver to one of `CW`, `UD`, `CCW` for "ClockWise", "Upside Down", "Counter Clockwise" or leave it empty for no rotation.

When using the standard KlipperScreen case mount, the display needs to be rotated clockwise (`Option "Rotate" "CW"`).

**Example (still without input rotation)**:
```
Section "Device"
        Identifier "default"
        Driver "fbdev"
        Option "Rotate" "CW" #flip direction: "CW" (clockwise, 90 degrees), "UD" (upside down, 180 degrees) and "CCW" (counter clockwise, 270 degrees)
EndSection
```

Continue with [Input (touch) rotation](#input-touch-rotation).

### Alternative backend: Wayland

Wayland has no configuration option for screen rotation, this needs to be done via `wlr-randr`, which has to be started after Wayland's `cage` window manager.

In pre 0.2.0 versions (available in older Debian Bookworm, but not in recent Debian Trixie) , `cage` supported the `-r` parameter for rotation, e.g. `-rrr` achieved a 90° clockwise rotation.

Recent `cage` versions (0.2 and up) require the help of a small script, that waits for the Wayland sockets to be created.

Example:
- Create a skript `/usr/local/bin/rotate-wayland-klipperscreen.sh`:\
  `sudo nano /usr/local/bin/rotate-wayland-klipperscreen.sh`
- Add the following lines, then save and exit nano:
{% raw  %}
```
#!/bin/bash
export XDG_RUNTIME_DIR=/run/user/1000
export WAYLAND_DISPLAY=wayland-0

# Wait max. 10 seconds for Wayland socket
for i in {1..20}; do
    if [ -S "$XDG_RUNTIME_DIR/$WAYLAND_DISPLAY" ]; then
        wlr-randr --output HDMI-A-1 --transform 270
        exit 0
    fi
    sleep 0.5
done
```
{% endraw  %}
- Make that script executable:\
  `sudo chmod +x /usr/local/bin/rotate-wayland-klipperscreen.sh`
- Modify the KlipperScreen service to execute this script after starting Wayland:
  - Execute `sudo nano /etc/systemd/system/KlipperScreen.service`
  - Add following new line after the existing `ExecStart` line:\
    `ExecStartPost=/usr/local/bin/rotate-wayland-klipperscreen.sh`

That script will have no effect on Xorg (it will just stop silently after 10 seconds), so you don't have to explicitely disable it, when switching back to XOrg (though it would be cleaner).

## Input (touch) rotation

After rotating the screen contents, you need to rotate the touchpanel as well.

There are two approaches for touch rotation:
- Configure the driver via `udev` rules
  - Pro: Supports both XOrg and Wayland
  - Con: Separate configuration files
  - Follow [Rotating input driver](#rotating-input-driver)
- Configure the XOrg display backend
  - Pro: All in one configuration file
  - Con: Only works with XOrg, not supported on Wayland
  - Follow [Rotating XOrg only](#rotating-xorg-only)

### Rotating input driver

(This is the recommended way)

- Execute `sudo nano /etc/udev/rules.d/99-calibration.rules`
- Add these lines:
```
#Bus 004 Device 003: ID 1a86:e5e3 QinHeng Electronics USB2IIC_CTP_CONTROL
ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="e5e3", ENV{LIBINPUT_CALIBRATION_MATRIX}="0 1 0 -1 0 1 0 0 1"
```
- Save file and exit `nano`
- Reload `udev` rules: Execute `sudo udevadm control --reload-rules && udevadm trigger`
- Make sure there is no `"InputClass"` section in `/etc/X11/xorg.conf.d/01-armbian-defaults.conf` (this would lead to a double rotation when using XOrg).\
  The file `/etc/X11/xorg.conf.d/01-armbian-defaults.conf` should contain only this:
```
Section "Device"
        Identifier "default"
        Driver "fbdev"
        Option "Rotate" "CW"
EndSection
```

### Rotating XOrg only

Again: "Rotating input driver" is the more flexible option.

- Edit `/etc/X11/xorg.conf.d/01-armbian-defaults.conf`:\
  `sudo nano /etc/X11/xorg.conf.d/01-armbian-defaults.conf`
- Add following section at the end:
```
Section "InputClass"
        Identifier "libinput touchscreen catchall"
        MatchIsTouchscreen "on"
        MatchDevicePath "/dev/input/event*"
        Driver "libinput"
        Option "TransformationMatrix" "1 0 0 0 1 0 0 0 1"
EndSection
# 0°                                      1 0 0 0 1 0 0 0 1
# 90° Clockwise                           0 -1 1 1 0 0 0 0 1
# 90° Counter-Clockwise                   0 1 0 -1 0 1 0 0 1
# 180° (Inverts X and Y)                  -1 0 1 0 -1 1 0 0 1
# invert Y                                -1 0 1 1 1 0 0 0 1
# invert X                                -1 0 1 0 1 0 0 0 1
# expand to twice the size horizontally   0.5 0 0 0 1 0 0 0 1
```
- Save the file and close `nano`.
- Restart KlipperScreen: `sudo systemctl restart KlipperScreen`

#### Example XOrg only configuration

(No Wayland support)

```
Section "Device"
        Identifier "default"
        Driver "fbdev"
        Option "Rotate" "CW"
EndSection
Section "InputClass"
        Identifier "libinput touchscreen catchall"
        MatchIsTouchscreen "on"
        MatchDevicePath "/dev/input/event*"
        Driver "libinput"
        Option "TransformationMatrix" "0 1 0 -1 0 1 0 0 1"
EndSection
```
