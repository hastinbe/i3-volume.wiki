# Installation

This page provides installation instructions for different setups. For a complete getting started guide, see [Getting Started](Getting-Started).

## Dependencies

Before installing, ensure you have:

* **awk** (POSIX compatible)
* **bc** (for calculations)
* **jq** (for JSON parsing)
* **WirePlumber** (provides `wpctl` command)
* **PipeWire** (audio server)

### Verify Dependencies

Check if dependencies are installed:

```bash
# Check basic tools
which awk bc jq

# Check PipeWire
systemctl --user status pipewire pipewire-pulse

# Check WirePlumber
which wpctl
wpctl status
```

### Installing Dependencies

#### Arch Linux

```bash
sudo pacman -S pipewire pipewire-pulse wireplumber awk bc jq
```

#### Debian/Ubuntu

```bash
sudo apt install pipewire pipewire-pulse wireplumber awk bc jq
```

#### Fedora

```bash
sudo dnf install pipewire pipewire-pulseaudio wireplumber awk bc jq
```

### Arch Linux Package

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

**Next Steps:**
- Configure notifications: See [Configuration](Configuration)
- Set up status bar: See [Usage with i3blocks](Usage-with-i3blocks)
- Customize settings: See [Examples](Examples)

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

**Next Steps:**
- Customize the output format: See [Features](Features) - Output Formats
- Configure notifications: See [Configuration](Configuration)
- See more examples: See [Examples](Examples)
***

### Notifications

`i3-volume` supports several different programs for on-screen notifications. Including but not limited to [dunst] and [notify-osd]. [Read more](Notifications)

## After Installation

### Verify Installation

Test that everything works:

```bash
# Test basic commands
~/i3-volume/volume up 5
~/i3-volume/volume down 5
~/i3-volume/volume mute

# Test with notifications
~/i3-volume/volume -n up 5

# List available audio devices
~/i3-volume/volume list sinks
```

### Next Steps

1. **Configure notifications**: See [Configuration](Configuration) - Notification Settings
2. **Set up status bar**: See integration guides:
   - [Usage with i3blocks](Usage-with-i3blocks)
   - [polybar setup](Installation#polybar) (above)
3. **Customize settings**: See [Examples](Examples) for common configurations
4. **Explore features**: See [Features](Features) for all capabilities
5. **Get help**: See [Getting Started](Getting-Started) for complete setup guide

### Troubleshooting Installation

If you encounter issues:

- **Volume keys don't work**: See [Common Issues](Common-Issues#keyboard-volume-keys-dont-work)
- **Notifications don't appear**: See [Common Issues](Common-Issues#notifications-dont-appear)
- **Status bar not updating**: See [Common Issues](Common-Issues#status-bar-not-updating)
- **PipeWire issues**: See [Common Issues](Common-Issues#pipewire-is-not-running-or-not-accessible)

For more help, see [Common Issues](Common-Issues) or [Getting Started](Getting-Started).

## See Also

- [Getting Started](Getting-Started) - Complete setup guide
- [Configuration](Configuration) - Configuration options
- [Examples](Examples) - Common use cases
- [Keybindings](Keybindings) - Keybinding examples
- [Common Issues](Common-Issues) - Troubleshooting

[aur]: https://aur.archlinux.org/packages/i3-volume/
[dunst]: https://dunst-project.org
[i3wm]: https://i3wm.org
[notify-osd]: https://launchpad.net/notify-osd
[polybar]: https://github.com/polybar/polybar

