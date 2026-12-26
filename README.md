# MarderLinuxLight

The light desktop of [MarderLinux](https://github.com/MarderLinux) for old computers and tablets. It has a panel with a start menu, a login window and the usual programs, and it leaves most of the memory to them.

![The small desktop with fastfetch](https://raw.githubusercontent.com/MarderLinux/MarderLinuxDesktop/main/images/small-desktop.jpg)

> **Status: early development.** It has been installed and started on two real computers, one of them a tablet with 2 GB of memory. An installation image is not public yet.

## What you get

| | |
|---|---|
| Windows and panel | labwc and sfwbar, less than 100 MB of memory together |
| Internet | Firefox |
| Files and text | Dolphin, Kate, Gwenview for pictures |
| Video | mpv |
| Tablets | A keyboard on the screen, also in the login window, and a picture that turns with the tablet |
| More programs | Discover with Flathub |

Install it on MarderLinux with `sudo emperor install marder-light`. The [handbook](docs/light.md) explains the keys, WiFi, sound, Bluetooth and how to change the settings.

For newer computers there is KDE Plasma in [MarderLinuxDesktop](https://github.com/MarderLinux/MarderLinuxDesktop). Firefox, the KDE programs and the pictures of the light desktop come from there too.

## Where things are

| Place | What is in it |
|---|---|
| [recipes](recipes) | How the packages that only this desktop needs are built |
| [desktop](desktop) | Settings, panel, menu and the `marder-` commands |
| [docs](docs/light.md) | The handbook |

## Building

The recipes here need the ones of the base system. `bootstrap/collect.sh` in MarderLinuxServer puts the three repositories together. Clone them next to each other:

```sh
git clone https://github.com/MarderLinux/MarderLinuxServer
git clone https://github.com/MarderLinux/MarderLinuxDesktop
git clone https://github.com/MarderLinux/MarderLinuxLight
sh MarderLinuxServer/bootstrap/collect.sh marderlinux
```

[Writing recipes](https://github.com/MarderLinux/MarderLinuxServer/blob/main/docs/recipes.md) explains how a package is made.

## License

MIT, see [LICENSE](LICENSE). The programs in the packages have their own licenses.
