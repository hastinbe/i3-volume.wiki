`i3-volume` can be used with [i3blocks] as a blocklet. The following is a sample configuration section for your `~/.config/i3blocks/config`:

```
[i3volume]
label=
command=~/i3-volume/volume output i3blocks
interval=once
signal=10
color=#b8bb26
separator_block_width=10
markup=pango
```

**Note:** the label key is not blank, the character may appear invisible on this page.

[i3blocks]: https://github.com/vivien/i3blocks