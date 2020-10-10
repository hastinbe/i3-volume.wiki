## Notifications

`i3-volume` supports a different methods of displaying on-screen notifications for volume changes.

The standard and recommended method is with a [libnotify] compatible notification daemon such as [notify-osd] and [dunst]. Some alternatives include [xob] and [xosd]. [xob] which is lightweight and has minimal dependencies, and likewise has a limited subset of features (such as the current lack of support for icons). [xosd] is another lightweight alternative with a limited feature set, but is also very customizable.

### Examples

| [notify-osd] | [dunst] | [xob] |
| ------------ | ------- | ----- |
| ![notify-osd notifications](https://user-images.githubusercontent.com/195790/95647280-c3558780-0b00-11eb-987e-5924f2522bdb.png) | ![dunst notifications](https://user-images.githubusercontent.com/195790/95647273-afaa2100-0b00-11eb-8e2c-eb3eede89d7c.png) | ![xob notifications](https://user-images.githubusercontent.com/195790/95647285-d0727680-0b00-11eb-9600-56e4371b9a58.png) |

| [xosd] |
| ------ |
| ![xosd notifications](https://user-images.githubusercontent.com/195790/95656224-60371580-0b3f-11eb-9463-54698dadfd44.png) |

If you are using [dunst], you may optionally choose to use `dunstify` instead of `notify-send` by specifying the `-y` option.

## Using xob

[Read the wiki](https://github.com/hastinbe/i3-volume/wiki/Usage-with-xob).

## Using XOSD

[Read the wiki](https://github.com/hastinbe/i3-volume/wiki/Usage-with-XOSD).

### Expiration / Timeout

Expiration time of notifications for [libnotify]-compatible daemons can be specified using the `-e <time_in_milliseconds>` option. Default is 1500 ms. (Ubuntu's Notify OSD and GNOME Shell both ignore the expiration parameter.) It can also be used with [xosd].

With [xob] you can't specify the expiration with `i3-volume`, instead you must specify the timeout on the `xob` binary itself with the `-t` option.

[dunst]: https://dunst-project.org
[libnotify]: https://developer.gnome.org/libnotify
[notify-osd]: https://launchpad.net/notify-osd
[xob]: https://github.com/florentc/xob
[xosd]: https://sourceforge.net/projects/libxosd/
