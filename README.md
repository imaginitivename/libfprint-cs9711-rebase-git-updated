# libfprint-cs9711-rebase-pkgbuild

An Arch Linux PKGBUILD for [archeYR/libfprint-CS9711](https://github.com/archeYR/libfprint-CS9711), the libfprint fork that adds support for Chipsailing CS9711 USB fingerprint readers.

This is a modified copy of the AUR package [libfprint-cs9711-rebase-git](https://aur.archlinux.org/packages/libfprint-cs9711-rebase-git) by reburn. It contains packaging only: the driver is downloaded from archeYR's `cs9711-rebase` branch at build time.

## Supported devices

| USB ID | Device |
|---|---|
| `2541:0236` | Chipsailing CS9711 |
| `2541:9711` | Chipsailing CS9711 |

Run `lsusb | grep 2541` to check yours.

## Changes from the AUR version

- **Broken library warning.** The package installs a pacman hook that runs after updates to OpenCV, glib2, fprintd and other related packages. If libfprint is now missing a library it needs, the hook prints a warning. It never rebuilds anything itself.
- **OpenCV version detection.** The fork currently accepts OpenCV 4 and 5. If you have a newer major version installed, the build is pointed at that instead. It may still fail if OpenCV's API has changed.
- **`gcc-libs` replaced.** The package depends on `libgcc` and `libstdc++`, because Arch is retiring `gcc-libs`.

Everything is in the PKGBUILD, with no separate scripts or hook files.

## Install

Read the PKGBUILD first, as you should with any package from outside the official repos. Then:

```bash
sudo pacman -S --needed base-devel git fprintd
git clone https://github.com/imaginitivename/libfprint-cs9711-rebase-pkgbuild.git
cd libfprint-cs9711-rebase-pkgbuild
makepkg -si
```

This replaces the stock `libfprint` package, so pacman will ask you to confirm the conflict.

Enrol a finger and test it:

```bash
sudo systemctl restart fprintd
fprintd-enroll
fprintd-verify
```

To use the reader for login or sudo, see [fprint on the Arch Wiki](https://wiki.archlinux.org/title/Fprint).

### Stop AUR helpers replacing it

This package has the same name as the AUR one, so yay or paru may replace it with the AUR version. To prevent that, add this under `[options]` in `/etc/pacman.conf`:

```
IgnorePkg = libfprint-cs9711-rebase-git
```

## Rebuilding

Rebuild when the hook warns you, or to pick up new driver commits:

```bash
git pull
makepkg -sfiC
sudo systemctl restart fprintd
```

`makepkg` updates `pkgver` in the PKGBUILD when the driver has new commits. If that blocks `git pull`, run `git checkout PKGBUILD` first.

## Troubleshooting

If fprintd fails with `startup job failed`, look for missing libraries:

```bash
ldd /usr/lib/libfprint-2.so.2 | grep "not found"
journalctl -u fprintd -b --no-pager | tail -30
```

Any output from the first command means the package needs rebuilding.

Please report driver problems to [archeYR/libfprint-CS9711](https://github.com/archeYR/libfprint-CS9711/issues), and packaging problems here.

## Credits

- **reburn:** the original AUR package
- **archeYR:** the maintained libfprint fork
- **ddlsmurf (Eric Doughty-Papassideris):** the original CS9711 driver
- **Natasha England-Elbro and Matthieu Charette:** the SIGFM matching code
- **The [libfprint](https://fprint.freedesktop.org/) project**

The changes in this repo and this README were made with the help of an LLM (Claude).
