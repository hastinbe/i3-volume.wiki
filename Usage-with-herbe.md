`i3-volume` can be used with [herbe] notifications. [herbe] is a minimal, lightweight, daemon-less program for displaying on-screen notifications without the need for D-Bus. Setup is simple and straight forward and requires little modification to your `i3-volume` commands. 

![herbe notifications](https://user-images.githubusercontent.com/195790/95669559-c6aa4b00-0bb4-11eb-8516-6beb500222f3.png)

### Example with PulseAudio
```
bindsym XF86AudioRaiseVolume exec $volumepath/volume -np -i $volumestep -t $statuscmd -u $statussig -N herbe
bindsym XF86AudioLowerVolume exec $volumepath/volume -np -d $volumestep -t $statuscmd -u $statussig -N herbe
bindsym XF86AudioMute        exec $volumepath/volume -mnp -t $statuscmd -u $statussig -N herbe
```

### Example with amixer
```
bindsym XF86AudioRaiseVolume exec $volumepath/volume -anp -i $volumestep -t $statuscmd -u $statussig -N herbe
bindsym XF86AudioLowerVolume exec $volumepath/volume -anp -d $volumestep -t $statuscmd -u $statussig -N herbe
bindsym XF86AudioMute        exec $volumepath/volume -amnp -t $statuscmd -u $statussig -N herbe
```

Then reload [i3wm] with `mod+Shift+r`

[herbe]: https://github.com/dudik/herbe
[i3wm]: https://i3wm.org
