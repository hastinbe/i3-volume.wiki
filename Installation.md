## Installation

### Dependencies

* awk (POSIX compatible)
* [pulseaudio-utils] - if using PulseAudio
* [alsa-utils] - if using amixer

### Optional / Supported

##### Desktop environments

* [i3wm] - a tiling window manager designed for X11

##### Notification methods

* [notify-osd] - Canonical's on-screen-display notification agent
* [dunst] - a customizeable and lightweight notification daemon
* [xob] - a lightweight configurable overlay bar for X11

##### Status bars

* [i3blocks] - i3blocks is a highly flexible status line generator for status bars
* [i3status] - a small status bar for i3bar, dzen2, xmobar or similar programs

### Arch Linux

Arch Linux users may find PKGBUILD in [aur].

### Manual setup for i3wm

Clone this repository:
``` bash
git clone https://github.com/hastinbe/i3-volume.git ~/i3-volume
```

Volume control can be done through either [alsa-utils], [pulseaudio-utils], or both. Use one of the example configuration files below:

#### PulseAudio

``` bash
cat i3volume-pulseaudio.conf >> ~/.config/i3/config
```

#### Alsamixer

``` bash
cat i3volume-alsa.conf >> ~/.config/i3/config
```

Reload [i3wm] by pressing `mod+Shift+r` and use the volume keys on your keyboard.

[alsa-utils]: https://alsa.opensrc.org/Alsa-utils
[aur]: https://aur.archlinux.org/packages/i3-volume/
[dunst]: https://dunst-project.org
[i3blocks]: https://github.com/vivien/i3blocks
[i3status]: https://github.com/i3/i3status
[i3wm]: https://i3wm.org
[notify-osd]: https://launchpad.net/notify-osd
[pulseaudio-utils]: https://www.freedesktop.org/wiki/Software/PulseAudio/
[xob]: https://github.com/florentc/xob

