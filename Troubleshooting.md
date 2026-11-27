# Troubleshooting

This page collects the known failure modes, where to look, and how to verify the
install. The authoritative deep references are
[`PORTABILITY.md`](https://github.com/hyprtk/dotfiles/blob/main/PORTABILITY.md)
and
[`MANUAL-GAPS.md`](https://github.com/hyprtk/dotfiles/blob/main/MANUAL-GAPS.md).

---

## First: read the install log

Every phase logs to **`~/hyprtk/install.log`** (`1-install.sh:46`). Steps that
exited non-zero are collected and re-listed on the completion screen with a
pointer to the log (`1-install.sh:1062`). Search it for the failure markers:

```bash
grep -E 'FAIL|FATAL|SPIN FAILED|RUN FAILED' ~/hyprtk/install.log
```

---

## The desktop doesn't pick up the config

**Symptom:** keybindings, autostart and window rules do nothing.

**Cause:** Hyprland < 0.55 ignores the Lua config and generates a stock
`hyprland.conf` (`PORTABILITY.md:147`).

```bash
Hyprland --version                 # must be >= 0.55
hyprctl configerrors               # should be empty
hyprctl binds | grep -c dispatcher # must be > 0
```

On Debian the archive Hyprland predates 0.55 and there is no PPA — build it or
use a backport. On Ubuntu the installer adds the `cppiber/hyprland` PPA; on
Alpine/Void it builds from source (see [Source Builds](Source-Builds)).

---

## Keyboard layout / monitor is wrong

Expected on a fresh install — edit the two files the completion screen names:

- `~/hyprtk/hypr/input.lua` (default `gb`) — `hypr/input.lua:7`
- `~/hyprtk/hypr/monitors.lua` — `hypr/monitors.lua:9`

Then `Super + R` to reload. See [Hyprland Configuration](Hyprland-Configuration).

---

## The install appears frozen on Mint/Ubuntu

**Cause:** Mint's background updaters hold the dpkg lock, or `debconf`/
`needrestart` prompt invisibly inside the `gum spin`.

`pkgmanager.sh` already funnels apt through a non-interactive, lock-tolerant
wrapper and `1-install.sh` waits **visibly** for the lock ("apt is locked by a
background updater — waiting…") (`installer/scripts/pkgmanager.sh:107`). If it
still stalls past the 10-minute cap, stop the updaters and re-run.

---

## The bar won't start / has a fixed palette

- **Quickshell missing or Qt too old** — the bar runs on Quickshell and needs
  **Qt ≥ 6.6**. Only Arch, Gentoo and Nix package it; every other family builds
  it from source (`installer/scripts/srcapps-install.sh`), and the build fails
  with a clear warning where the system Qt is older — Debian 12, Ubuntu ≤ 24.04
  and Mint 22 ship Qt 6.4 (`installer/hyprtk-bar-qt/install.sh:154`).
- **awww missing** — if the wallpaper daemon failed to build, the bar degrades to
  its fixed palette until awww is present. Re-run
  `bash installer/scripts/awww-install.sh` (see [Source Builds](Source-Builds)).
- **Check the bar log** — the bar is started by `hypr/autostart.lua:10`; run
  `~/.local/bin/hyprtk-bar-qt` from a terminal to see its errors.

---

## Screen lock problems

- **swaylock refuses to lock** — plain `swaylock` rejects the effects config
  (clock, fade-in, pixelate). The installer picks the variant the installed
  binary accepts (`1-install.sh:923`); if you swapped binaries, re-run the
  symlink step or point `~/.config/swaylock/config` at
  `~/.cache/wal/swaylock-plain-config`.
- **Session hangs when locking** — an upstream aquamarine DRM page-flip race.
  The dotfiles keep the session **recoverable**: `misc.allow_session_lock_restore
  = true` (`hypr/misc.lua:12`) and `hypr/scripts/lock.sh` restarts swaylock after
  an abnormal exit (`PORTABILITY.md:220`).

---

## Alpine: no greeter / tty session dies

Alpine defaults to busybox **mdev**, which never applies elogind's udev rules, so
SDDM never starts a greeter and a tty session dies with
`XDG_RUNTIME_DIR is not set`. The installer installs eudev, enables the OpenRC
services and writes an `XDG_RUNTIME_DIR` profile fallback — **you must reboot**
(`PORTABILITY.md:279`).

If the SDDM password box cannot be typed into, the X input driver is missing;
`sddmgrub.sh` installs it per family (`PORTABILITY.md:299`).

---

## Elevation

`hyprtk_run_root` uses `sudo`, then `doas`, and runs directly when already root.
On doas-only systems (Alpine) a `sudo`→`doas` shim makes every call site work
(`installer/scripts/pkgmanager.sh:56`). openSUSE's run0 needs a real PTY, which
the installer provides via `script` (`1-install.sh:304`).

---

## Manual gaps

Seven package-audit entries cannot be provided automatically — Alpine `unrar`,
Void `nvidia-settings`, and the musl/systemd-incompatible `nvidia`, `nss-mdns`
and `cockpit`. Full recipes are in
[`MANUAL-GAPS.md`](https://github.com/hyprtk/dotfiles/blob/main/MANUAL-GAPS.md).

---

## Verification

The portability claims are gated by three harnesses.

### T1 — package-name container matrix

Resolves every native package name against each family's real repos in throwaway
rootless containers (no install). Result: **1173 resolvable, 21 AUR, 77
allow-listed, 0 unexpected** (`PORTABILITY.md:352`).

```bash
installer/scripts/verify/container-matrix.sh
```

### T2 — full installer dry-run in containers

Runs the whole installer inside a container for every family/variant with
`HYPRTK_DRYRUN=1` and stubbed commands; requires the `hyprtk installation
completed` marker and no failures. Result: **12/12** (`PORTABILITY.md:382`).

```bash
installer/scripts/verify/container-dryrun.sh
```

### T3 — source builds

Real builds of awww / gtk4-layer-shell / swappy / nwg-look / starship (see
[Source Builds](Source-Builds)).

### Local dry-run

The non-container harness simulates all 11 Arch-based distros in a sandbox
`$HOME` (`installer/scripts/verify/installer-dryrun.sh:1`):

```bash
installer/scripts/verify/installer-dryrun.sh
```

---

## FAQ

**How do I update?**
`cd ~/hyprtk && git pull` — configs are symlinked, so changes are live
immediately (reload Hyprland with `Super + R`).

**How do I change the wallpaper / theme?**
`Super + W` for the matuwall picker, `Super + Shift + W` for random, or the
wallpaper glyph in the bar for the Theme Manager. See
[Theming and pywal16](Theming-and-pywal16).

**How do I uninstall the bar?**
`bash installer/hyprtk-bar-qt/install.sh --uninstall` (`installer/hyprtk-bar-qt/install.sh:12`).
There is no uninstaller for the dotfiles themselves — restore your `~/.config`
backup.

**Where are the pywal colours?**
`~/.cache/wal/` (e.g. `colors-hyprland.lua`, `colors-waybar.css`).

---

## See also

- **[Supported Distributions](Supported-Distributions)** — the full matrix and gotchas
- **[Installer Internals](Installer-Internals)** — failure accounting and elevation
- **[Source Builds](Source-Builds)** — when no package exists
