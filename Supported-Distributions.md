# Supported Distributions

hyprtk targets **Hyprland sessions on any Linux distribution**. It is **not**
cross-compositor: the dotfiles, keybindings and hyprtk-bar-qt all drive Hyprland
through `hyprctl` and the Hyprland event socket, so they will not run under
GNOME/KDE/X11/sway (`PORTABILITY.md:3`).

This page summarises what the installer does on each family, what is Arch-only,
and where it degrades gracefully. The full detail lives in
[`PORTABILITY.md`](https://github.com/hyprtk/dotfiles/blob/main/PORTABILITY.md).

---

## Distro support matrix

| Family | Package manager | Status |
| --- | --- | --- |
| Arch / Manjaro / CachyOS / EndeavourOS / Garuda / RebornOS / Archbang / Archcraft / Archman / Bluestar / Kiro | pacman (+ AUR) | Supported (baseline, per-distro hooks) |
| Debian / Ubuntu (+ Mint, Pop, Kali, …) | apt | Supported |
| Fedora / RHEL / CentOS / Rocky / Alma (+ Amazon, Oracle) | dnf | Supported |
| openSUSE (Tumbleweed / Leap) | zypper | Supported |
| Void Linux | xbps | Supported |
| Alpine Linux | apk | Supported (needs `bash`) |
| Gentoo | emerge | Manual (packages listed, never installed) |
| NixOS | nix | Declarative (packages listed as inputs) |
| Anything else | — | Detected as `unknown`; dotfiles still install, packages are listed for manual install |

Detection is from `/etc/os-release` (`ID` then `ID_LIKE`), with a manual fallback
menu (`1-install.sh:411`, `1-install.sh:512`).

---

## How portability works

```mermaid
graph TD
    A["1-install.sh"] --> B["pkgmanager.sh<br>detect + wrappers"]
    B --> C{"HYPRTK_PM"}
    C -->|pacman| D["pacman -S / yay (AUR)"]
    C -->|apt| E["apt-get (lock-tolerant)"]
    C -->|dnf| F["dnf (+ RPMFusion)"]
    C -->|zypper| G["zypper"]
    C -->|xbps| H["xbps-install"]
    C -->|apk| I["apk"]
    C -->|emerge/nix| J["print names only"]
    K["hypr/packages/*.sh"] --> B
    L["installer/scripts/*.sh"] --> B
    M["distro hooks<br>installer/steps/&lt;distro&gt;.sh"] --> A
```

Every `hypr/packages/*.sh` script carries a `case "$HYPRTK_PM"` with the
**complete native package list** for each family — there is no
"assume-the-Arch-name" fallback. A package that does not exist on a family is
simply absent from that family's list, and `pkg_install` isolates a bad name
instead of aborting the batch (`installer/scripts/pkgmanager.sh:164`). See
**[Package-Manager Abstraction](Package-Manager-Abstraction)**.

---

## What is Arch-only

These features are AUR- or tooling-specific and are **skipped with a warning**
on other families (the rest of the install continues) (`PORTABILITY.md:56`):

| Feature | Why |
| --- | --- |
| AUR packages (`swaylock-effects`, `brave-bin`, `bibata-cursor-theme`, `sublime-text-4`, `sddm-theme-sugar-candy-git`, `waypaper`, `vmware-*`, `orca-slicer-bin`, …) | No AUR off Arch. Where a repo equivalent exists it is listed in the family's `PKGS` |
| `hyprviz-bin` build | AUR-only GUI |
| `mkinitcpio` module edits + `install_boot` splash | Arch initramfs; other families use `update-initramfs`/`dracut` |
| `os-release-<distro>` branding → `/usr/lib/` | The 11 Arch-based distros only |
| `snap-pac`, `pacman -Syu` update alias | Arch tooling |

---

## Feature availability

| Area | Arch | Debian/Ubuntu | Fedora | openSUSE | Void | Alpine |
| --- | --- | --- | --- | --- | --- | --- |
| Hyprland + portals | ✅ repo | ✅ PPA¹ | ⚠️ COPR³ | ✅ Tumbleweed | ⚠️ source⁴ | ✅ source⁴ |
| GTK3/4 + gtk-layer-shell | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| XFCE fallback | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (plugins) |
| Terminal/editor/browser set | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| GPU drivers (Intel/AMD/NVIDIA) | ✅ | ✅ | ✅ (RPMFusion) | ✅ | ✅ | ✅ |
| QEMU/KVM + virt-manager | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| VMware Workstation | ✅ AUR | ✗ bundle | ✗ bundle | ✗ bundle | ✗ bundle | ✗ bundle |
| SDDM + Sugar-Candy theme | ✅ | ✅ (theme AUR) | ✅ (theme AUR) | ✅ (theme AUR) | ✅ SDDM | ✅ SDDM |
| pywal16 (`wal`) | ✅ bundled | ✅ bundled | ✅ bundled | ✅ bundled | ✅ bundled | ✅ bundled |
| Wallpaper daemon (`awww`) | ✅ AUR | ✅ source² | ✅ source² | ✅ source² | ✅ `swww` | ✅ `swww` |
| hyprtk-bar-qt (Quickshell) | ✅ package | ✅⁵ source | ✅⁵ source | ✅⁵ source | ✅⁵ source | ✅⁵ source |

`¹` Ubuntu: the installer adds the `cppiber/hyprland` PPA so Hyprland ≥ 0.55 is
installed. `²` built from source by `awww-install.sh`. `³` Fedora packages
Hyprland only in a COPR (`lionheartp/Hyprland`, then `solopasha/hyprland`).
`⁴` built from source by `hyprland-src-install.sh`. `⁵` the bar needs Quickshell
(Qt ≥ 6.6): only Arch/Gentoo/Nix package it, elsewhere `srcapps-install.sh`
builds it — which rules out Debian 12, Ubuntu ≤ 24.04 and Mint 22 (Qt 6.4).

---

## Gotchas

### bash is required
`1-install.sh`, the package scripts and the helpers use bash (arrays,
`BASH_SOURCE`). Install bash first on Alpine/minimal Void (`PORTABILITY.md:115`).

### Hyprland ≥ 0.55 (Lua config)
Since Hyprland 0.55 the config language is Lua. The dotfiles are entirely
Lua-based (`hypr/hyprland.lua` + `require(...)`), so **Hyprland < 0.55 ignores
them and generates a stock `hyprland.conf`** — autostart, keybindings and
windowrules then never apply (`PORTABILITY.md:147`).

- **Ubuntu**: `hypr/packages/hyprland.sh` adds the community `cppiber/hyprland`
  PPA before installing (`hypr/packages/hyprland.sh:86`).
- **Debian**: no equivalent PPA; the installer warns and installs the archive
  package anyway.
- **Alpine** (0.54.3 even on edge) and **Void** (packages neither Hyprland nor
  its libraries): `hyprland-src-install.sh` builds the pinned upstream release
  (`v0.56.2`) — and on Void the whole hyprwm library chain — from source.

Verify a live session with:

```bash
Hyprland --version                 # >= 0.55
hyprctl configerrors               # empty
hyprctl binds | grep -c dispatcher # > 0
```

### Quickshell / Qt version
hyprtk-bar-qt is a Quickshell app and needs **Qt ≥ 6.6**. Debian 12, Ubuntu ≤ 24.04
and Mint 22 ship Qt 6.4, so the source build of Quickshell fails there with a
clear warning (`installer/hyprtk-bar-qt/install.sh:154`); Arch, Gentoo and Nix
package it outright.

### Wallpaper daemon (awww)
`installer/scripts/awww-install.sh` acquires awww without the AUR: already
installed → nothing to do; native package (Void/Alpine `swww`) → symlinked; else
build `LGFae/awww v0.12.1` from source with `cargo build --release --locked`
(bootstrapping Rust via rustup when the system `rustc` is older than the MSRV)
(`PORTABILITY.md:234`). Set `HYPRTK_DRYRUN=1` to print the plan without building.

### sudo vs root
`hyprtk_run_root` uses `sudo`, then `doas`, and runs directly when already root.
On doas-only systems (Alpine) `pkgmanager.sh` defines a `sudo`→`doas`
compatibility function so every `sudo ...` call site works unchanged
(`installer/scripts/pkgmanager.sh:56`, `PORTABILITY.md:269`).

### Alpine needs eudev, OpenRC services and XDG_RUNTIME_DIR
Alpine defaults to busybox **mdev**, which never applies elogind's udev rules, so
SDDM never starts a greeter and a tty session dies with
`XDG_RUNTIME_DIR is not set`. The installer installs eudev, enables the OpenRC
services and writes an `XDG_RUNTIME_DIR` profile fallback — **a reboot is
required** (`PORTABILITY.md:279`).

### SDDM Sugar-Candy greeter (Qt6)
On Qt6, the upstream theme metadata lacks `QtVersion`, the user-field icon paints
a black square, and the login handler reads an empty username. `sddmgrub.sh`
patches all three idempotently and installs the X input driver the greeter needs
(`PORTABILITY.md:299`).

### apt installs must be lock-tolerant and non-interactive (Mint/Ubuntu)
Mint's background updaters can hold the dpkg lock (the install looks frozen) and
`debconf`/`needrestart` can prompt invisibly inside the spinner. `pkgmanager.sh`
funnels apt through `_apt` with `DEBIAN_FRONTEND=noninteractive`,
`NEEDRESTART_MODE=a` and a bounded lock timeout, and `1-install.sh` waits
*visibly* for the lock (`installer/scripts/pkgmanager.sh:97`,
`installer/scripts/pkgmanager.sh:107`).

### Package names differ per family
Names are not portable — each package script keeps an explicit list per family.
Audited corrections include `libgtk-layer-shell0` (apt, not `gtk-layer-shell`),
`fonts-firacode` (apt) vs `fira-code-fonts` (Fedora/openSUSE) vs `fira-code`
(Void/Alpine). A wrong name is isolated by `pkg_install` and only warns
(`PORTABILITY.md:130`).

### Session lock can hang the compositor
On some DRM drivers aquamarine can hit a page-flip race during a modeset and hang
the compositor (an upstream bug). The dotfiles keep the session **recoverable**:
`misc.allow_session_lock_restore = true` and a lock script that restarts swaylock
after an abnormal exit (`PORTABILITY.md:220`).

---

## Manual gaps

Seven package-audit entries cannot be provided automatically. The full recipes
are in
[`MANUAL-GAPS.md`](https://github.com/hyprtk/dotfiles/blob/main/MANUAL-GAPS.md):

| Gap | Verdict | Route |
| --- | --- | --- |
| Alpine — `unrar` | Installable | `7zip` / `libarchive-tools`, or build `unrar` from source |
| Void — `nvidia-settings` | Installable | build from source (verified) |
| Alpine — `nvidia` / `nvidia-settings` | Not installable | musl: proprietary driver is glibc-only; use `nouveau` |
| Alpine — `nss-mdns` | Not usable | musl has no NSS modules; use `avahi` tools |
| Alpine / Void — `cockpit` | Not usable | Cockpit requires systemd |

---

## Verification

Two harnesses gate the portability claims (see [Troubleshooting](Troubleshooting)):

- **T1 — package-name container matrix** (`container-matrix.sh`): resolves every
  native package name against each family's real repos in throwaway rootless
  containers. Current result: **1173 resolvable, 21 AUR, 77 allow-listed, 0
  unexpected** (`PORTABILITY.md:352`).
- **T2 — full installer dry-run** (`container-dryrun.sh`): runs the whole
  installer inside a container for every family/variant. Result: **12/12**
  complete cleanly; Gentoo/NixOS complete with package deps skipped
  (`PORTABILITY.md:382`).

### Remaining work

Gentoo/NixOS are listed but never installed (no ebuild set / Nix expression yet);
the matrix is not yet wired into CI; the 77 allow-listed names need third-party
repos at install time (`PORTABILITY.md:408`).
