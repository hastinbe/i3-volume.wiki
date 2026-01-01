# Common Issues and FAQ

Troubleshooting guide for common issues and frequently asked questions.

## Table of Contents

- [Before You Ask](#before-you-ask)
- [Common Issues](#common-issues)
- [FAQ](#faq)
- [Diagnostic Commands](#diagnostic-commands)

## Before You Ask

Before reporting an issue, try these steps:

1. **Check PipeWire is running**:
   ```bash
   systemctl --user status pipewire pipewire-pulse
   ```

2. **Verify wpctl is available**:
   ```bash
   which wpctl
   wpctl status
   ```

3. **Test basic functionality**:
   ```bash
   volume up 5
   volume down 5
   volume mute
   ```

4. **Check your configuration**:
   ```bash
   volume config show
   volume config validate
   ```

5. **Use verbose mode**:
   ```bash
   volume -v up 5
   ```

6. **Check exit codes**:
   ```bash
   volume --exit-code
   ```

## Common Issues

### PipeWire is not running or not accessible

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

**Related:** [Getting Started](Getting-Started) - Prerequisites section

### Wrong volume is showing in the status bar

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

4. Verify the signal matches your status bar configuration:
   ```bash
   # For i3blocks
   volume -t i3blocks -u SIGRTMIN+10 output i3blocks

   # Check your i3blocks config matches
   ```

**Related:** [Examples](Examples) - Status Bar Integration

### Sink not found error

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

4. Use sink nicks (short names) instead of full sink IDs for better stability:
   ```bash
   # More stable - uses nick
   SINK_MAX_VOL[USB Audio]=150

   # Less stable - uses full ID
   SINK_MAX_VOL[alsa_output.pci-0000_00_1f.3.analog-stereo]=150
   ```

**Related:** [Configuration](Configuration) - Per-Sink Configuration

### [dunst] isn't displaying icons in notifications

The `icon_position` needs to be set to either `left` or `right` in your `~/.config/dunst/dunstrc`. In some distributions the default is `off`!

Add to your `~/.config/dunst/dunstrc`:
```ini
icon_position=left
# or
icon_position=right
```

**Related:** [Notifications](Notifications) - Notification setup

### [dunst] icons are too small

Change `icon_path` in your `~/.config/dunst/dunstrc` to a path containing larger icons, such as `/usr/share/icons/gnome/32x32/status/:/usr/share/icons/gnome/32x32/devices/`. Alternatively try increasing `max_icon_size`:

```ini
icon_path=/usr/share/icons/gnome/32x32/status/:/usr/share/icons/gnome/32x32/devices/
max_icon_size=32
```

**Related:** [Notifications](Notifications) - Notification customization

### Volume changes are not being detected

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

4. Check if your status bar is configured correctly:
   ```bash
   # Test listen command directly
   volume listen "%i %v %p\n"
   ```

**Related:** [Features](Features) - Enhanced Listen Mode

### Port switching not working

Port switching features are experimental and may not work on all devices:

1. Check if your device supports port switching:
   ```bash
   volume port list
   ```

2. If no ports are shown, your device may not support port switching (this is normal for many devices)

3. Port availability detection may vary by device - some devices don't expose port information through PipeWire

**Note:** This is expected behavior for many devices. Not all audio hardware supports port switching.

**Related:** [Features](Features) - Port Management

### Keyboard volume keys don't work

If your keyboard volume keys aren't working:

1. **Check keybindings are correct**:
   ```bash
   # For i3wm - check ~/.config/i3/config
   bindsym XF86AudioRaiseVolume exec --no-startup-id ~/i3-volume/volume -n up 5
   ```

2. **Reload window manager**:
   ```bash
   # i3wm
   mod+Shift+r

   # Or restart your window manager
   ```

3. **Test keys are mapped correctly**:
   ```bash
   # Check what keys are detected
   xev | grep -A2 --line-buffered '^KeyRelease' | sed -n '/keycode /p'
   ```

4. **Verify script path is correct**:
   ```bash
   # Test the command directly
   ~/i3-volume/volume up 5
   ```

**Related:** [Keybindings](Keybindings) - Keybinding examples

### Notifications don't appear

If notifications aren't showing:

1. **Check notification daemon is running**:
   ```bash
   # For dunst
   pgrep dunst

   # For notify-osd
   pgrep notify-osd
   ```

2. **Verify notifications are enabled**:
   ```bash
   # Check config
   volume config show | grep DISPLAY_NOTIFICATIONS

   # Or use -n flag
   volume -n up 5
   ```

3. **Test notification method**:
   ```bash
   volume -n -N dunst up 5
   volume -n -N notify-osd up 5
   ```

4. **Check notification daemon configuration** (for dunst, see icon issues above)

**Related:** [Notifications](Notifications) - Notification setup

### Status bar not updating

If your status bar isn't updating:

1. **Check signal matches**:
   ```bash
   # For i3blocks (default: SIGRTMIN+10)
   volume -t i3blocks -u SIGRTMIN+10 output i3blocks

   # Verify i3blocks config matches
   ```

2. **Use listen mode** (recommended):
   ```bash
   # For polybar
   volume listen "%i %v %p\n"
   ```

3. **Check status bar is receiving updates**:
   ```bash
   # Test manually
   killall -SIGRTMIN+10 i3blocks  # Should update
   ```

4. **Verify status bar configuration**:
   ```bash
   # Check your status bar config file
   # Make sure command and signal match
   ```

**Related:** [Examples](Examples) - Status Bar Integration

### Per-sink configuration not working

If per-sink settings aren't being applied:

1. **Verify sink identifier**:
   ```bash
   volume list sinks  # Check exact name/nick/ID
   ```

2. **Use correct identifier format**:
   ```bash
   # Can use ID, name, or nick
   SINK_MAX_VOL[42]=150  # ID
   SINK_MAX_VOL[USB Audio]=150  # Nick (recommended)
   SINK_MAX_VOL[alsa_output.pci-0000_00_1f.3.analog-stereo]=150  # Name
   ```

3. **Check configuration is loaded**:
   ```bash
   volume config show  # Should show per-sink settings
   ```

4. **Validate configuration**:
   ```bash
   volume config validate
   ```

**Related:** [Configuration](Configuration) - Per-Sink Configuration

### Decimal values are being rounded

If you set `volume set 45.5` but it becomes 46%:

This is expected behavior. While `i3-volume` accepts decimal values, the underlying audio system (wpctl) may round to the nearest integer percentage depending on hardware capabilities.

**Note:** Decimal values are still useful for:
- Intermediate calculations (fade, wheel, normalize)
- User convenience (accepting "45.5" even if it becomes 46%)
- Future compatibility if precision improves

**Related:** [Features](Features) - Decimal and dB Support

## FAQ

### How do I install i3-volume?

See the [Installation](Installation) guide for detailed instructions for your setup (i3wm, polybar, i3blocks, etc.).

### What are the dependencies?

- `awk` (POSIX compatible)
- `bc` (for calculations)
- `jq` (for JSON parsing)
- WirePlumber (provides `wpctl` command)
- PipeWire (audio server)

### Can I use this with PulseAudio?

No, `i3-volume` uses PipeWire/WirePlumber. However, PipeWire can act as a PulseAudio replacement and is compatible with PulseAudio applications.

### How do I switch between audio devices?

Use the `switch`, `next`, or `prev` commands:

```bash
volume switch          # Switch to next device
volume next            # Switch to next device
volume prev            # Switch to previous device
volume switch "USB Audio"  # Switch to specific device
```

**Related:** [Features](Features) - Sink Management

### How do I control individual application volumes?

Use the `app` command:

```bash
volume app list                # List all applications
volume app firefox up 5        # Increase Firefox volume
volume app mpv set 80          # Set mpv to 80%
volume app firefox mute        # Mute Firefox
```

**Related:** [Features](Features) - Per-Application Volume Control

### How do I save and load volume presets?

Use volume profiles:

```bash
volume profile save quiet     # Save current settings
volume profile load quiet     # Load saved settings
volume profile list           # List all profiles
```

**Related:** [Features](Features) - Volume Profiles

### Can I use this with other window managers besides i3wm?

Yes! `i3-volume` works with any window manager. See [Keybindings](Keybindings) for examples with sxhkd, bspwm, and others.

### How do I customize notifications?

See the [Notifications](Notifications) page for all notification methods and customization options.

### How do I create custom plugins?

See the [Plugins](Plugins) page for detailed plugin development guide.

### Why are my volume keys not working?

Check:
1. Keybindings are configured correctly
2. Window manager config is reloaded
3. Script path is correct
4. See [Common Issues](#keyboard-volume-keys-dont-work) above

### How do I migrate from pulseaudio-utils or amixer?

See the [Migration](Migration) guide for step-by-step migration instructions.

### Can I use this with systemd?

Yes! You can create systemd user services or timers. See [Tips & Tricks](Tips-and-Tricks) for examples.

### How do I debug issues?

Use verbose mode, logging, and check exit codes:

```bash
volume -v up 5                    # Verbose output
volume --log /tmp/debug.log up 5  # Log operations to file
volume --log --debug up 5         # Debug mode with verbose logging
volume --exit-code                # Exit code information
volume config validate            # Validate configuration
```

## Diagnostic Commands

Use these commands to diagnose issues:

### Check System Status

```bash
# Check PipeWire
systemctl --user status pipewire pipewire-pulse

# Check wpctl
which wpctl
wpctl status

# Check sinks
volume list sinks
wpctl status
```

### Test Basic Functionality

```bash
# Test volume control
volume up 5
volume down 5
volume mute

# Test notifications
volume -n up 5

# Test status bar output
volume output i3blocks
volume output json
```

### Check Configuration

```bash
# View current configuration
volume config show

# Validate configuration
volume config validate

# View configuration docs
volume config docs
```

### Debug Commands

```bash
# Verbose mode
volume -v up 5

# Logging to file
volume --log /tmp/volume.log up 5

# Debug mode with logging
volume --log /tmp/debug.log --debug up 5

# Log to syslog
volume --log syslog up 5

# Check exit codes
volume --exit-code

# Test with specific sink
volume -s "<sink_name>" up 5

# Monitor volume changes
volume listen --watch
```

### Viewing Logs

If you've enabled logging, you can view the logs:

```bash
# View file logs
cat /tmp/volume.log
tail -f /tmp/volume.log  # Follow logs in real-time

# View syslog entries
journalctl --user -u i3-volume -n 50
journalctl --user -u i3-volume -f  # Follow in real-time
```

### Check Integration

```bash
# Test status bar integration
volume -t i3blocks -u SIGRTMIN+10 output i3blocks

# Test notification method
volume -n -N dunst up 5

# List available methods
volume notifications
volume outputs
```

## Getting More Help

If you're still having issues:

1. **Check the documentation**:
   - [Getting Started](Getting-Started)
   - [Features](Features)
   - [Examples](Examples)
   - [Configuration](Configuration)

2. **Search existing issues**: Check the [GitHub issues](https://github.com/hastinbe/i3-volume/issues)

3. **Create a new issue**: Include:
   - Verbose output: `volume -v up 5`
   - Configuration: `volume config show`
   - System info: `wpctl status`, `volume list sinks`
   - Steps to reproduce

## See Also

- [Getting Started](Getting-Started) - Setup guide
- [Installation](Installation) - Installation instructions
- [Configuration](Configuration) - Configuration options
- [Features](Features) - Feature documentation
- [Examples](Examples) - Common use cases
- [Tips & Tricks](Tips-and-Tricks) - Advanced usage

**Note:** Only one notification daemon can be running at the same time. [dunst] can't be running for notifications to go through [notify-osd] and vice-versa.

[dunst]: https://dunst-project.org
[notify-osd]: https://launchpad.net/notify-osd
