# Common Issues

#### PipeWire is not running or not accessible

If you see an error that PipeWire is not running:

1. Check if PipeWire services are running:
   ```bash
   systemctl --user status pipewire pipewire-pulse
   ```

2. Start PipeWire if needed:
   ```bash
   systemctl --user start pipewire pipewire-pulse
   ```

3. Enable PipeWire to start on login:
   ```bash
   systemctl --user enable pipewire pipewire-pulse
   ```

4. Verify WirePlumber is installed and `wpctl` is available:
   ```bash
   which wpctl
   ```

If `wpctl` is not found, install WirePlumber for your distribution.

***

#### Wrong volume is showing in the status bar

If the volume shown in your status bar doesn't match the actual volume:

1. Make sure both your keybindings and statusbar configuration use the same sink:
   ```bash
   volume list sinks  # See available sinks
   volume -s <sink_name> output i3blocks  # Test with specific sink
   ```

2. Check if you have multiple sinks and verify which one is default:
   ```bash
   wpctl status
   ```

3. Ensure your statusbar is using the `listen` command to monitor changes:
   ```bash
   volume listen "%i %v %p\n"
   ```

***

#### Sink not found error

If you see "Sink not found" errors:

1. List available sinks:
   ```bash
   volume list sinks
   ```

2. Use the exact sink name, ID, or nick from the list:
   ```bash
   volume -s "<sink_name>" up 5
   ```

3. Check if the sink name has changed (sink names can change after system updates):
   ```bash
   volume list sinks  # Update your config with the new name
   ```

***

#### [dunst] isn't displaying icons in notifications

The `icon_position` needs to be set to either `left` or `right` in your `~/.config/dunst/dunstrc`. In some distributions the default is `off`!

***

#### [dunst] icons are too small

Change `icon_path` in your `~/.config/dunst/dunstrc` to a path containing larger icons, such as `/usr/share/icons/gnome/32x32/status/:/usr/share/icons/gnome/32x32/devices/`. Alternatively try increasing `max_icon_size`

***

#### Volume changes are not being detected

If volume changes aren't being detected in listen mode:

1. Check if PipeWire is running:
   ```bash
   systemctl --user status pipewire
   ```

2. Try using the `--watch` option to see real-time updates:
   ```bash
   volume listen --watch
   ```

3. Verify the listen command is working:
   ```bash
   volume listen -a  # Monitor all sinks
   ```

***

#### Port switching not working

Port switching features are experimental and may not work on all devices:

1. Check if your device supports port switching:
   ```bash
   volume port list
   ```

2. If no ports are shown, your device may not support port switching (this is normal for many devices)

3. Port availability detection may vary by device - some devices don't expose port information through PipeWire

***

**Note** only one notification daemon can be running at the same time. [dunst] can't be running for notifications to go through [notify-osd] and vice-versa.

***

[dunst]: https://dunst-project.org
[notify-osd]: https://launchpad.net/notify-osd

