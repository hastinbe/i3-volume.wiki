## Installation

### Dependencies

* awk (POSIX compatible)
* bc (for calculations)
* jq (for JSON parsing)
* WirePlumber (provides `wpctl` command)
* PipeWire (audio server)

### Arch Linux

Arch Linux users may find PKGBUILD in [aur].

***

### [i3wm]

Clone this repository:
``` bash
git clone https://github.com/hastinbe/i3-volume.git ~/i3-volume
```

`i3-volume` uses PipeWire/WirePlumber for audio control. Add the following to your `~/.config/i3/config`:

``` bash
# Path to volume control, without trailing slash
set $volumepath ~/i3-volume

# Command for the status line
#   ie: i3blocks, i3status
set $statuscmd i3blocks

# Signal used to update the status line
#   i3blocks uses SIGRTMIN+10 by default
#   i3status uses SIGUSR1 by default
set $statussig SIGRTMIN+10

# Volume control keybindings
bindsym XF86AudioRaiseVolume exec --no-startup-id $volumepath/volume -n -t $statuscmd -u $statussig up 5
bindsym XF86AudioLowerVolume exec --no-startup-id $volumepath/volume -n -t $statuscmd -u $statussig down 5
bindsym XF86AudioMute        exec --no-startup-id $volumepath/volume -n -t $statuscmd -u $statussig mute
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
click-right = exec wpctl set-default @DEFAULT_AUDIO_SINK@ &
```

Don't forget to specify where to put the module. Example:
```ini
modules-right = i3-volume
```

And lastly, restart [polybar].
***

### Notifications

`i3-volume` supports several different programs for on-screen notifications. Including but not limited to [dunst] and [notify-osd]. [Read more](Notifications)

[aur]: https://aur.archlinux.org/packages/i3-volume/
[dunst]: https://dunst-project.org
[i3wm]: https://i3wm.org
[notify-osd]: https://launchpad.net/notify-osd
[polybar]: https://github.com/polybar/polybar

