## Notifications

`i3-volume` supports a different methods of displaying on-screen notifications for volume changes.

The standard and recommended method is with a [libnotify] compatible notification daemon such as [notify-osd] and [dunst]. Some alternatives include [xob] and [xosd]. [xob] which is lightweight and has minimal dependencies, and likewise has a limited subset of features (such as the current lack of support for icons). [xosd] is another lightweight alternative with a limited feature set, but is also very customizable. [herbe] is a minimal, lightweight, daemon-less program for displaying on-screen notifications without the need for D-Bus.

### Examples

| [notify-osd] | [dunst] | [xob] |
| ------------ | ------- | ----- |
| [[images/notify-osd.png]] | [[images/dunst.png]] | [[images/xob.png]] |

| [xosd] | [herbe] | [volnoti] |
| ------ | ------- | --------- |
| [[images/xosd.png]] | [[images/herbe.png]] | [[images/volnoti.png]]

| [kosd] |
| ------ |
| [[images/kosd.png]] |

If you are using [dunst], you may optionally choose to use `dunstify` instead of `notify-send` by specifying the `-y` option.

## Using xob

[Read the wiki](https://github.com/hastinbe/i3-volume/wiki/Usage-with-xob).

## Using XOSD

[Read the wiki](https://github.com/hastinbe/i3-volume/wiki/Usage-with-XOSD).

## Using herbe

[Read the wiki](https://github.com/hastinbe/i3-volume/wiki/Usage-with-herbe).

## Using KOSD

[Read the wiki](https://github.com/hastinbe/i3-volume/wiki/Usage-with-KOSD).

## Custom Notification Plugins

`i3-volume` supports a plugin system that allows you to create custom notification methods. This is useful for integrating with custom notification services, webhooks, or any other notification system.

[Read the Plugins documentation](https://github.com/hastinbe/i3-volume/wiki/Plugins) for detailed information on creating custom notification plugins.

### Expiration / Timeout

Expiration time of notifications for [libnotify]-compatible daemons can be specified using the `-e <time_in_milliseconds>` option. Default is 1500 ms. (Ubuntu's Notify OSD and GNOME Shell both ignore the expiration parameter.) It can also be used with [xosd].

With [xob] you can't specify the expiration with `i3-volume`, instead you must specify the timeout on the `xob` binary itself with the `-t` option.

### Custom paths

The following variables can be set to specify the path to notification programs if not in your `$PATH`:

| Variable | Description |
| -------- | ----------- |
| `$DUNSTIFY_PATH` | Path to `dunstify` |
| `$NOTIFY_SEND_PATH` | Path to `notify-send` |
| `$XOSD_PATH` | Path to `osd_cat` |
| `$HERBE_PATH` | Path to `herbe` |
| `$VOLNOTI_PATH` | Path to `volnoti-show` |

#### Example

```bash
env DUNSTIFY_PATH=/path/to/dunst ~/i3-volume/volume -npy -t i3blocks -u SIGRTMIN+10 set 50
```

[dunst]: https://dunst-project.org
[herbe]: https://github.com/dudik/herbe
[kosd]: https://store.kde.org/p/1127472/show/page/5
[libnotify]: https://developer.gnome.org/libnotify
[notify-osd]: https://launchpad.net/notify-osd
[volnoti]: https://github.com/davidbrazdil/volnoti
[xob]: https://github.com/florentc/xob
[xosd]: https://sourceforge.net/projects/libxosd/
