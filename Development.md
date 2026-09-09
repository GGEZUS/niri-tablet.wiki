How the patchset is built and maintained. Start here if you want to hack on
the gesture code, port it forward, or understand why it exists as patches at
all.

## Why a patchset

niri has no native touchscreen gestures (see the upstream
[discussion](https://github.com/niri-wm/niri/discussions/463)). This repo
maintains a small series on top of a current niri release: animated 3-finger
swipes reusing niri's touchpad gesture pipeline, 3/4-finger taps, discrete
4-finger flicks, hold-swipes, gesture ownership (multi-finger touches are
cancelled client-side so apps don't react to them), single-finger edge and
corner swipes (8 zones, any action), a horizontal-swipe mode that resizes the
focused window's width live, touch point visualization, clean recovery when a
touch device disappears mid-gesture, and opt-in gesture event logging.

The base swipe implementation comes from
[niri-touch-gestures](https://github.com/pir0c0pter0/niri-touch-gestures) by
Mario St Jr (author of the Noctalia shell); this repo extends it with taps,
discrete flicks, finger-count and deadlock fixes, and packaging.

Upstream is working on
[configurable gesture binds](https://github.com/niri-wm/niri/pull/3771); when
that lands, this patchset can be retired.

## The patch series

`pkg/` holds the Arch PKGBUILD plus the patches as `git am`-able files
(authorship preserved), numbered in application order:

1. `feat(input): add touchscreen 3-finger swipe gestures`
2. `feat(config): add touchscreen-swipe gesture configuration`
3. `docs: document touchscreen swipe gestures`
4. `feat(input): touchscreen tap and bottom-edge swipe gestures`
5. `feat(input): discrete 4-finger vertical swipe gestures`
6. `fix(input): count late-joining fingers and fix deadlock in discrete swipes`
7. `test(config): refresh the parse insta snapshot for the touchscreen gesture fields`
8. `feat(ui): show-touch-points: compositor-rendered touch point visualization`
9. `feat(input): hold-swipe touchscreen gestures: move windows with a held swipe`
10. `fix(input): own multi-finger touch sequences: gestures stop leaking to apps`
11. `fix(input): latch gesture ownership through smithay's implicit touch grab`
12. `fix(input): clear touch gesture state when a touch device is removed`
13. `feat(input): gesture debug logging behind gestures debug-log`
14. `feat(input): single-finger edge and corner swipe gestures`
15. `docs: document touchscreen edge and corner swipe gestures`
16. `fix(test): edge-swipe test helper rectangle construction`
17. `feat(input): horizontal swipe column-resize mode`
18. `docs: document the touchscreen-swipe action options`

Patches 3, 15 and 18 extend niri's own wiki docs inside the niri source tree;
that documentation is mirrored (and expanded for this fork's specifics) on
[[Gestures]] and [[Configuration]].

## Repo layout

```
pkg/       Arch PKGBUILD + the patch series against upstream niri
update-niri-tablet.sh   user-facing updater (install/update/pin)
scripts/   OSK toggle + auto-rotate helpers
config/    example niri config fragments
extras/    optional extras (wvkbd build with mobile layouts)
test.kdl   minimal config for nested (in-window) testing
niri/      maintainer's dev clone for rebasing (not part of the repo)
```

## Maintainer workflow (rebasing onto a new niri release)

Three scripts, all runnable from any cwd inside the clone:

- `update.sh` - fetch upstream tags, rebase the patch branch onto the latest
  niri release, regenerate the patch series, and rebuild the package. After
  it finishes: `sudo pacman -U pkg/niri-tablet-*.pkg.tar.zst`, then log out
  and back in.
- `install.sh` - rebuild the package from the current patchset state
  (regenerates the series from the dev clone first).
- `regen-patches.sh` - regenerate `pkg/*.patch` from the dev clone's branch.

Each rebase gets a new tag `v<niri-version>.<patch-count>`, matching the
installed pkgver, and the release notes append the changelog. The dev clone of
niri lives in `niri/` (not part of the repo); `update.sh` and `install.sh`
need it.

`update-niri-tablet.sh` at the repo root is the user-facing updater
([[Updating]]); it never touches the dev clone or the patch series.

## Design notes for gesture-code changes

- **Never run a niri action from inside a smithay touch-grab callback**: the
  seat touch mutex deadlocks. Actions are deferred via
  `Niri::pending_touch_action` and executed outside the grab.
- Gesture ownership must latch through smithay's implicit touch grab (patch
  0011): without the latch, a grab started before the gesture began keeps
  delivering touches to the app.
- Late-joining fingers count toward the gesture (patch 0006): a 4-finger
  gesture where one finger lands a few ms late must still be recognized as 4.
- Touch-device removal mid-gesture must clear all gesture state (patch 0012),
  or the session wedges waiting for fingers that will never lift.

## Tests and CI

`cargo test touch_` runs the patchset's unit tests. The full niri test suite
passes with the patches applied (236 tests plus the config and wiki-doc
suites) and runs in CI on every push:
[workflow](https://github.com/GGEZUS/niri-tablet/actions/workflows/ci.yml).

`test.kdl` at the repo root is a minimal config for running the compositor
nested (in a window) for quick manual testing.

## Credits and license

License: **GPL-3.0-only** (the patches modify niri, also GPL-3.0-only).
Swipe foundation by Mario St Jr; taps, flicks, fixes, scripts and packaging by
[GGEZUS](https://github.com/GGEZUS); NixOS instructions by
[lamarios](https://github.com/lamarios) (PR #1).
