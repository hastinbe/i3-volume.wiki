The following are examples of setting up keybindings with different programs to use `i3-volume` with your volume keys.

### Table of Contents  
- [i3wm](#i3wm)
- [sxkhd](#sxkhd)

### i3wm

#### PulseAudio

Review the lines below and append to `~/.config/i3/config`:

```
# Path to volume control, without trailing slash
set $volumepath ~/i3-volume

# Command for the status line
#   ie: i3blocks, i3status
set $statuscmd i3status

# Signal used to update the status line
#   i3blocks uses SIGRTMIN+10 by default
#   i3status uses SIGUSR1 by default
set $statussig SIGUSR1

# Using pulseaudio-utils (append "-s $sinkname" without quotes to override default sink)
bindsym XF86AudioRaiseVolume exec $volumepath/volume -np -i 5 -t $statuscmd -u $statussig
bindsym XF86AudioLowerVolume exec $volumepath/volume -np -d 5 -t $statuscmd -u $statussig
bindsym XF86AudioMute        exec $volumepath/volume -mn -t $statuscmd -u $statussig
```

#### amixer

Review the lines below and append to `~/.config/i3/config`:

```
# Path to volume control, without trailing slash
set $volumepath ~/i3-volume

# Command for the status line
#   ie: i3blocks, i3status
set $statuscmd i3status

# Signal used to update the status line
#   i3blocks uses SIGRTMIN+10 by default
#   i3status uses SIGUSR1 by default
set $statussig SIGUSR1

bindsym XF86AudioRaiseVolume exec $volumepath/volume -anp -i 5 -t $statuscmd -u $statussig
bindsym XF86AudioLowerVolume exec $volumepath/volume -anp -d 5 -t $statuscmd -u $statussig
bindsym XF86AudioMute        exec $volumepath/volume -amn -t $statuscmd -u $statussig
```

***

### sxkhd

The commands below do not update your statusbar such as `i3status` or `i3blocks`. To do that you have to append `-t i3status -u SIGUSR1` or `-t i3blocks -u SIGRTMIN+10` to the command.

Review the lines below and append to your `~/.config/sxkhd/sxkhdrc`:

#### PulseAudio

```
XF86Audio{Mute,LowerVolume,RaiseVolume}
	~/i3-volume/volume -n{m,d 5,i 5}
```

#### amixer

```
XF86Audio{Mute,LowerVolume,RaiseVolume}
	~/i3-volume/volume -an{m,d 5,i 5}
```

[i3wm]: https://i3wm.org
[sxhkd]: https://github.com/baskerville/sxhkd