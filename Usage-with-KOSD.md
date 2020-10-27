`i3-volume` can be used with [KOSD] notifications. [KOSD] is a simple framework for the KDE Desktop providing an OSD in response to media key presses.

![KOSD notifications](images/kosd.png)

### Example with PulseAudio
```
bindsym XF86AudioRaiseVolume exec --no-startup-id $volumepath/volume -n -t $statuscmd -u $statussig -N kosd up $volumestep
bindsym XF86AudioLowerVolume exec --no-startup-id $volumepath/volume -n -t $statuscmd -u $statussig -N kosd down $volumestep
bindsym XF86AudioMute        exec --no-startup-id $volumepath/volume -n -t $statuscmd -u $statussig -N kosd mute
```

### Example with amixer
```
bindsym XF86AudioRaiseVolume exec --no-startup-id $volumepath/volume -an -t $statuscmd -u $statussig -N kosd up $volumestep
bindsym XF86AudioLowerVolume exec --no-startup-id $volumepath/volume -an -t $statuscmd -u $statussig -N kosd down $volumestep
bindsym XF86AudioMute        exec --no-startup-id $volumepath/volume -an -t $statuscmd -u $statussig -N kosd mute
```

Then reload [i3wm] with `mod+Shift+r`

[KOSD]: https://store.kde.org/p/1127472/show/page/5
