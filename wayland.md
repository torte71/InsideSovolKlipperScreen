---
title: Wayland vs. XOrg
layout: page
parent: Configuring
nav_order: 7
---
# Wayland vs. XOrg
{: .no_toc }
### Contents:
{: .no_toc }
- TOC
{:toc}
----

{: .note }
> This is experimental and has only been tested with Armbian Bookworm images.
>
> It does NOT work with Debian Trixie images.
>
> It has NOT been tested with the original Sovol image at all.

## Pros and Cons

Pros:
- Wayland consumes less RAM

Cons:
- Wayland consumes more CPU power
- Wayland needs helper script for rotation on Debian Trixie (and newer)
- Wayland does not support DPMS blanking
- Wayland is less tested

Benchmark:

| Szenario        | XOrg fbdev (CW)      | XOrg modesetting     | Wayland cage         |
| :--- | :--- | :--- | :--- |
| 1_Graph_Anim    | 59.8 FPS / 25.3% CPU | 59.4 FPS / 42.2% CPU | 58.4 FPS / 72.3% CPU |
| 2_List_Scroll   | 60.1 FPS / 46.8% CPU | 37.0 FPS / 74.6% CPU | 45.3 FPS / 94.5% CPU |
| 3_Page_Switch   | 59.8 FPS / 27.8% CPU | 55.0 FPS / 53.9% CPU | 52.2 FPS / 89.8% CPU |
| RAM total       | ~164.5 MB            | ~198.2 MB            | ~140.8 MB            |

Staying with the default setup (simple fbdev) seems the best choice.

## Setup

### Option 1: KIAUH

The simplest way is using KIAUH.

During KlipperScreen you will be asked whether to use XOrg (default) or Wayland.\
Just choose Wayland there.

If you have already set up KlipperScreen, you can deinstall it and then reinstall it using KIAUH

### Option 2: Manual setup

If you have already installed KlipperScreen with XOrg support, you can switch to Wayland manually.

{: .note }
> The next steps need to be done as root. Execute
>
````
sudo su
cd
```
>
> And when you are done, execute `exit` to switch back to the default user.

- **Install required packages:**\
    `apt install -y cage seatd xwayland`
- **Modify KlipperScreen service** to switch XOrg backend to Wayland:\
  `sudo nano /etc/systemd/system/KlipperScreen.service`
  - Locate the line\
```
Environment="KS_XCLIENT=/home/mks/.KlipperScreen-env/bin/python /home/mks/KlipperScreen/screen.py" BACKEND=X
```
  - Replace `BACKEND=X` with `BACKEND=W` ("W" is for Wayland, "X" is for XOrg), so it looks like\
```
Environment="KS_XCLIENT=/home/mks/.KlipperScreen-env/bin/python /home/mks/KlipperScreen/screen.py" BACKEND=W
```
  - Save the file and exit nano
- **Enable udev touchscreen rotation** and **remove XOrg InputClass rotation**\
  See [Rotating input driver](screen.html#rotating-input-driver)
- **Reload udev rules**
```
udevadm control --reload-rules && udevadm trigger
```

Now the display rotation has to be configured.

### Wayland rotation on current images
E.g. Debian Trixie - cage 0.2.0 (or newer) needs `wlr-randr`:

- **Create rotation script** as described in [Screen rotation](screen.html#alternative-backend-wayland) to
  - Create the rotation script `/usr/local/bin/rotate-wayland-klipperscreen.sh` 
  - Add the line `ExecStartPost=/usr/local/bin/rotate-wayland-klipperscreen.sh` to `/etc/systemd/system/KlipperScreen.service`
- **Restart KlipperScreen**: Execute `systemctl restart KlipperScreen`

### Wayland rotation on older images
E.g. Debian Bookworm - cage pre 0.2.0 has `-r` rotation parameter:

- **Modify KlipperScreen service**: `/etc/systemd/system/KlipperScreen.service`
  - Replace the line
```
Environment="KS_XCLIENT=/home/mks/.KlipperScreen-env/bin/python /home/mks/KlipperScreen/screen.py" BACKEND=X
```
  - With this line
```
Environment="KS_XCLIENT=-rrr /home/mks/.KlipperScreen-env/bin/python /home/mks/KlipperScreen/screen.py" BACKEND=W
```
  - Don't overlook the `-rrr` and `BACKEND=` option ;)
- **Restart KlipperScreen**: Execute `systemctl restart KlipperScreen`

## Reverting to XOrg

- Edit `/etc/systemd/system/KlipperScreen.service` and
  - **Revert the `Environment` line** to this:\
```
Environment="KS_XCLIENT=/home/mks/.KlipperScreen-env/bin/python /home/mks/KlipperScreen/screen.py" BACKEND=X
```
  - **Remove (or comment out) the `ExecStartPost` line**
- **Restart KlipperScreen**: `systemctl restart KlipperScreen`

----

Note about **screensaver**
- There is no real screensaver support yet
- Consider the [backlight-gpio](backlight.html#option-a-direct-access-via-gpios) approach for KlipperScreen, it works with Wayland and XOrg.
- Incomplete recipe: You may implement your own screensaver using "swayidle", e.g. if you use the [backlight-device](backlight.html#option-b-indirect-access-via-backlight-device-driver) approach.
  - Install: `sudo apt install swayidle`
  - Execute `sudo chown mks:mks /sys/class/backlight/backlight/bl_power`
  - Execute `swayidle timeout 300 'echo 4 > /sys/class/backlight/backlight/bl_power' resume 'echo 0 > /sys/class/backlight/backlight/bl_power'`\
    (This will turn off backlight after 300 seconds of inactivity by writing "4" to `bl_power` and on activity it will write "0" to `bl_power` to turn it back on.)

