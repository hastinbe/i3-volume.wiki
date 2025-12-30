# Features

This page documents the features available in `i3-volume`, including recently added capabilities.

## Table of Contents
- [Volume Control](#volume-control)
- [Microphone Control](#microphone-control)
- [Sink Management](#sink-management)
- [Per-Application Volume Control](#per-application-volume-control)
- [Volume Profiles](#volume-profiles)
- [Volume Boost](#volume-boost)
- [Volume Synchronization](#volume-synchronization)
- [Smooth Volume Transitions](#smooth-volume-transitions)
- [Mouse Wheel Support](#mouse-wheel-support)
- [Enhanced Listen Mode](#enhanced-listen-mode)
- [Port Management](#port-management)
- [Exit Codes](#exit-codes)
- [Plugin System](#plugin-system)
- [Output Formats](#output-formats)
- [Per-Sink Configuration](#per-sink-configuration)

## Volume Control

### Basic Commands

- `up [value]` - Increase volume (uses default step if value omitted)
- `down [value]` - Decrease volume (uses default step if value omitted)
- `set <value>` - Set volume to specific percentage
- `mute` - Toggle mute state

### Advanced Features

- **Default Step Size**: Configure `DEFAULT_STEP` in config file or use `-D` option
- **Maximum Volume**: Set `MAX_VOL` to limit maximum volume
- **Multi-Sink Operations**: Use `-a` flag to operate on all sinks simultaneously

### Examples

```bash
volume up              # Increase by default step (5%)
volume up 10           # Increase by 10%
volume down 5          # Decrease by 5%
volume set 50          # Set to 50%
volume set +10         # Increase by 10% (relative)
volume set -5          # Decrease by 5% (relative)
volume -a up 5         # Increase all sinks by 5%
```

## Microphone Control

Control your microphone volume and mute state.

### Commands

- `mic mute` - Toggle microphone mute
- `mic up [value]` - Increase microphone volume
- `mic down [value]` - Decrease microphone volume
- `mic set <value>` - Set microphone volume

### Examples

```bash
volume mic mute        # Toggle microphone mute
volume mic up 5        # Increase microphone volume by 5%
volume mic down 10     # Decrease microphone volume by 10%
volume mic set 75      # Set microphone volume to 75%
```

## Sink Management

Manage multiple audio output devices (sinks).

### Commands

- `list sinks` - List all available audio sinks
- `list sources` - List all available audio input sources
- `switch [sink]` - Switch to next sink or specified sink
- `next` - Switch to next sink
- `prev` / `previous` - Switch to previous sink

### Examples

```bash
volume list sinks      # Show all available sinks
volume list sources    # Show all available input sources
volume switch          # Switch to next sink
volume next            # Switch to next sink
volume prev            # Switch to previous sink
volume switch "USB Audio"  # Switch to specific sink
```

## Per-Application Volume Control

Control volume for individual applications.

### Commands

- `app list` - List all applications with audio streams
- `app <name> up [value]` - Increase application volume
- `app <name> down [value]` - Decrease application volume
- `app <name> set <value>` - Set application volume
- `app <name> mute` - Toggle application mute

### Examples

```bash
volume app list                    # Show all active applications
volume app firefox up 5            # Increase Firefox volume by 5%
volume app mpv down 10             # Decrease mpv volume by 10%
volume app vlc set 80              # Set VLC volume to 80%
volume app firefox mute            # Mute/unmute Firefox
```

## Volume Profiles

Save and load volume presets for different scenarios.

### Commands

- `profile save <name>` - Save current settings as profile
- `profile load <name>` - Load a saved profile
- `profile list` - List all saved profiles
- `profile delete <name>` - Delete a profile
- `profile <name>` - Load profile (shortcut for load)

### Examples

```bash
volume profile save quiet      # Save current settings as "quiet"
volume profile save loud       # Save current settings as "loud"
volume profile list            # Show all saved profiles
volume profile quiet           # Load "quiet" profile
volume profile load loud       # Load "loud" profile
volume profile delete quiet    # Delete "quiet" profile
```

## Volume Boost

Temporarily boost volume for a specified duration.

### Commands

- `boost <amount> [timeout]` - Boost volume by amount for timeout seconds
- `boost off` - Cancel active boost

### Examples

```bash
volume boost 20         # Boost by 20% for 30 seconds (default)
volume boost 20 60      # Boost by 20% for 60 seconds
volume boost off        # Cancel active boost
```

## Volume Synchronization

Synchronize volume across all active sinks.

### Commands

- `sync` - Sync volume across all active sinks

### Examples

```bash
volume sync             # Set all sinks to the same volume level
```

## Smooth Volume Transitions

Fade volume smoothly between levels.

### Commands

- `fade <from> <to> [duration_ms]` - Fade volume from one level to another

### Examples

```bash
volume fade 0 100           # Fade from 0% to 100% (default 500ms)
volume fade 0 100 2000     # Fade from 0% to 100% over 2 seconds
volume fade 50 0 1000      # Fade from 50% to 0% over 1 second
```

## Mouse Wheel Support

Automatic mouse wheel support when used with i3blocks.

### Features

- **Automatic Detection**: Works automatically when i3blocks passes `BLOCK_BUTTON` environment variable
- **Smooth Scrolling**: Accumulates small changes for natural scrolling experience
- **Accumulation**: Volume changes are applied when accumulated delta reaches 1%

### Usage

Simply scroll up or down on the volume block in your i3bar:
- **Scroll Up** (Button 4): Increases volume
- **Scroll Down** (Button 5): Decreases volume

No additional configuration needed!

### Manual Wheel Control

You can also use the `wheel` command directly:

```bash
volume wheel 2.0      # Scroll up (positive delta)
volume wheel -2.0     # Scroll down (negative delta)
```

## Enhanced Listen Mode

Monitor volume changes in real-time with advanced filtering options.

### Commands

- `listen [options] [output_format]` - Monitor volume changes

### Options

- `-a, --all` - Monitor all sinks
- `-I, --input` - Monitor input sources (microphones)
- `--watch` - Show real-time updates in terminal
- `--volume-only` - Only show volume change events
- `--mute-only` - Only show mute change events

### Examples

```bash
volume listen                          # Monitor default sink
volume listen -a                       # Monitor all sinks
volume listen -I                       # Monitor all input sources
volume listen --watch                  # Show terminal output
volume listen -a --watch               # Monitor all sinks with terminal output
volume listen --volume-only            # Only volume changes
volume listen --mute-only              # Only mute changes
volume listen i3blocks                 # Output in i3blocks format
```

## Port Management

Control audio ports (BETA/EXPERIMENTAL feature).

### Commands

- `port list` - List available ports with availability status
- `port set <port>` - Set active port

### Port Status

Ports are marked with their availability status:
- `[plugged]` - Port is available and ready to use
- `[unplugged]` - Port is not currently available
- `[unknown]` - Availability status cannot be determined

### Examples

```bash
volume port list           # Show all available ports
volume port set analog-output-speaker  # Switch to speaker port
```

**Note**: Port features are experimental and may not work on all devices. Not all audio devices support port switching or expose port information through PipeWire.

## Exit Codes

`i3-volume` uses standard exit codes to indicate command execution results.

### Exit Code Reference

| Code | Constant | Description |
|------|----------|-------------|
| 0 | `EX_OK` | Success - command executed successfully |
| 33 | `EX_URGENT` | Urgent - volume exceeds maximum limit (MAX_VOL) |
| 64 | `EX_USAGE` | Usage error - invalid command, option, or argument |
| 69 | `EX_UNAVAILABLE` | Unavailable - required tool or feature not available |

### Viewing Exit Code Information

Use the `--exit-code` option to view detailed information:

```bash
volume --exit-code
```

### Example Usage in Scripts

```bash
#!/bin/bash
if ! volume up 5; then
    case $? in
        64) echo "Usage error - check command syntax" ;;
        69) echo "Tool unavailable - check dependencies" ;;
        33) echo "Volume limit exceeded" ;;
    esac
fi
```

## Plugin System

Extend `i3-volume` with custom notification methods and output formats.

### Plugin Types

- **Notification Plugins**: Custom notification methods
- **Output Format Plugins**: Custom output formats for status bars

### Plugin Locations

- `~/.config/i3-volume/plugins/notify/` - Notification plugins
- `~/.config/i3-volume/plugins/output/` - Output format plugins

### Listing Plugins

```bash
volume notifications    # List all notification methods (including plugins)
volume outputs          # List all output formats (including plugins)
```

See the [Plugins](Plugins) page for detailed information on creating custom plugins.

## Output Formats

Customize how volume information is displayed.

### Built-in Formats

- `i3blocks` - i3blocks format
- `json` - JSON output for programmatic use

### Format Placeholders

- `%v` - Volume percentage
- `%s` - Sink name
- `%p` - Volume progress bar
- `%i` - Volume icon/emoji
- `%P` - Active port description (includes availability status when available)
- `%m` - Microphone volume
- `%a` - Active application name
- `%b` - Balance (L=left, R=right, C=center)
- `%c` - Color codes (ANSI terminal colors)
- `%n` - Node display name/alias
- `%d` - Node ID

### Conditional Formatting

- `%v{>50:high:low}` - If volume > 50, show "high", else "low"
- `%v{<30:quiet:normal}` - If volume < 30, show "quiet", else "normal"
- `%m{>80:loud:normal}` - Conditional on microphone volume
- `%b{!=0:unbalanced:centered}` - Conditional on balance

### Examples

```bash
volume output json              # JSON format
volume output "%i %v %p"       # Icon, volume, progress bar
volume output "Volume: %v%"     # Simple text format
volume output "%v{>50:high:low}" # Conditional formatting
```

See the [Plugins](Plugins) page for creating custom output formats.

## Per-Sink Configuration

Configure different settings for different audio devices.

### Supported Settings

- `SINK_MAX_VOL[sink_identifier]` - Maximum volume limit
- `SINK_DEFAULT_STEP[sink_identifier]` - Default step size
- `SINK_DISPLAY_NOTIFICATIONS[sink_identifier]` - Enable/disable notifications

### Finding Sink Identifiers

```bash
volume list sinks  # Shows sink ID, name, and nick
```

### Example Configuration

```bash
# Global defaults
DEFAULT_STEP=5
MAX_VOL=100

# Per-sink overrides
SINK_MAX_VOL[USB Audio]=150
SINK_DEFAULT_STEP[USB Audio]=2
SINK_DISPLAY_NOTIFICATIONS[USB Audio]=false

SINK_MAX_VOL[Speakers]=100
SINK_DEFAULT_STEP[Speakers]=10
SINK_DISPLAY_NOTIFICATIONS[Speakers]=true
```

See the [Configuration](Configuration) page for more details.

## See Also

- [Installation](Installation) - Getting started
- [Configuration](Configuration) - Configuration options
- [Notifications](Notifications) - Notification methods
- [Plugins](Plugins) - Custom plugin development
- [Common Issues](Common-Issues) - Troubleshooting

