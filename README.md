# Configuration files for Raspberry Pi 5 15kHz

Bare minimum to produce working 15kHz modes on rpi5/cm5 boards using a HDMI DAC, tested with Reflex Prism, although any DAC should support this set up.

## Booting into SDTV

The included EDID file exposes most SDTV modes via the SVD table which means the highest clock mode (2880x576i50) will be the default. Set the boot mode to something more reasonable in `/boot/firmware/cmdline.txt` to `video=HDMI-A-1:720x480@60ie`.

## mpv

Set `drm-mode=8` in mpv.conf.

## RetroArch

Copy `switchres.ini` to `/etc/`, copy `retroarch.cfg` to `~/.config/retroarch/`.