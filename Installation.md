## Installation

### Dependencies

* awk (POSIX compatible)
* [pulseaudio-utils] - if using PulseAudio
* [alsa-utils] - if using amixer

### Arch Linux

Arch Linux users may find PKGBUILD in [aur].

***

### [i3wm]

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

***

### [polybar]

Clone this repository:
``` bash
git clone https://github.com/hastinbe/i3-volume.git ~/i3-volume
```

Add the following module entry to your polybar config:
```ini
[module/i3-volume]
type = custom/script
tail = true
label = %output%
exec = ~/i3-volume/volume listen "%i %v %p\n"
scroll-up = ~/i3-volume/volume up
scroll-down = ~/i3-volume/volume down
click-left = ~/i3-volume/volume mute
click-right = exec pavucontrol &
```

Don't forget to specify where to put the module. Example:
```ini
modules-right = i3-volume
```

And lastly, restart [polybar].
***

### Notifications

`i3-volume` supports several different programs for on-screen notifications. Including but not limited to [dunst] and [notify-osd]. [Read more](Notifications)

[alsa-utils]: https://alsa.opensrc.org/Alsa-utils
[aur]: https://aur.archlinux.org/packages/i3-volume/
[dunst]: https://dunst-project.org
[i3wm]: https://i3wm.org
[notify-osd]: https://launchpad.net/notify-osd
[polybar]: https://github.com/polybar/polybar
[pulseaudio-utils]: https://www.freedesktop.org/wiki/Software/PulseAudio/

