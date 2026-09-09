Two independent helpers: an OSK toggle and an auto-rotate daemon. Take either,
both, or neither. Both work on stock niri too: nothing in them depends on the
patchset.

```bash
# OSK: any touchscreen device, no sensors involved
cp scripts/niri-osk.sh ~/.local/bin/

# auto-rotate: only for devices with an accelerometer
cp scripts/niri-rotate.sh ~/.local/bin/
cp scripts/niri-rotate.service ~/.config/systemd/user/
systemctl --user enable --now niri-rotate.service
```

Edit `OUTPUT`/heights at the top of the scripts for your device.

## niri-osk.sh (on-screen keyboard)

Toggles [wvkbd](https://git.sr.ht/~proycon/wvkbd). On Arch, install the AUR
package **`wvkbd-git`**, which provides the `wvkbd-deskintl` binary the
script launches; `python3` must be installed (it parses the output transform).

The script reads the transform from niri itself, not from sensors: in portrait
it doubles the keyboard height, and if you use a two-group xkb layout like
`"pt,us"` it flips the active group on toggle (the OSK is US-labelled; with a
single-group layout the flip is a no-op, so a US-only machine needs nothing
special).

The two-group layout, if you want it, lives in your input config:

```kdl
input {
    keyboard {
        xkb {
            layout "pt,us"   // your layout first, us second
        }
    }
}
```

Off-Arch, build wvkbd from source; `extras/wvkbd/` in the repo carries a
PKGBUILD variant if you prefer building the package yourself.

The shipped edge-swipe config ties these together: a one-finger swipe up from
the bottom edge runs `~/.local/bin/niri-osk.sh`
([[Configuration#touchscreen-edge-swipe]]).

## niri-rotate.sh (auto-rotation)

Follows the accelerometer via
[iio-sensor-proxy](https://github.com/hadess/iio-sensor-proxy) and sets
`niri msg output <name> transform` as the tablet turns; it also resizes a
running keyboard. Enable it with the user unit above.

Only useful with a real accelerometer. Check yours with:

```bash
monitor-sensor    # after starting iio-sensor-proxy.service
```

Many touch laptops have none, in which case skip this helper: nothing else
depends on it.
