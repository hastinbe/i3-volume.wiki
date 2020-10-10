`i3-volume` can be used with [XOSD] notifications. XOSD is a library for displaying an on-screen display on your X display. Setup is simple and straight forward and requires little modification to your `i3-volume` commands. 

![xosd notifications](https://user-images.githubusercontent.com/195790/95656224-60371580-0b3f-11eb-9463-54698dadfd44.png)

### Example with PulseAudio
```
bindsym XF86AudioRaiseVolume exec $volumepath/volume -n -i $volumestep -t $statuscmd -u $statussig -N xosd
bindsym XF86AudioLowerVolume exec $volumepath/volume -n -d $volumestep -t $statuscmd -u $statussig -N xosd
bindsym XF86AudioMute        exec $volumepath/volume -mn -t $statuscmd -u $statussig -N xosd
```

### Example with amixer
```
bindsym XF86AudioRaiseVolume exec $volumepath/volume -an -i $volumestep -t $statuscmd -u $statussig -N xosd
bindsym XF86AudioLowerVolume exec $volumepath/volume -an -d $volumestep -t $statuscmd -u $statussig -N xosd
bindsym XF86AudioMute        exec $volumepath/volume -amn -t $statuscmd -u $statussig -N xosd
```

Then reload [i3wm] with `mod+Shift+r`

[i3wm]: https://i3wm.org
[xosd]: https://sourceforge.net/projects/libxosd/
