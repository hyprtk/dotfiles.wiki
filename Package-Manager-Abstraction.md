# Package-Manager Abstraction

`installer/scripts/pkgmanager.sh` is **the** single portability layer. Every
`hypr/packages/*.sh` script, the misc `installer/scripts/*.sh` helpers and the
top-level `1-install.sh` source it (`installer/scripts/pkgmanager.sh:2`). It
detects the host package manager and provides install / remove / query / AUR
wrappers so the dotfiles install on any Linux distribution — the same model as
`hyprtk-bar-qt/install.sh`.

---

## Detection

`hyprtk_detect_pm` probes for each manager's binary in a fixed order and returns
a short key (`installer/scripts/pkgmanager.sh:19`):

| Key | Manager | Key | Manager |
| --- | --- | --- | --- |
| `pacman` | Arch (+ AUR via yay/paru) | `xbps` | Void |
| `apt` | Debian / Ubuntu | `apk` | Alpine |
| `dnf` | Fedora / RHEL | `emerge` | Gentoo (lists only) |
| `zypper` | openSUSE | `nix` | NixOS (declarative) |
| `none` | unknown — degrade gracefully | | |

`HYPRTK_PM` is exported so `bash -c` subshells inherit it
(`installer/scripts/pkgmanager.sh:31`).

---

## The API

| Function | Purpose | Source |
| --- | --- | --- |
| `hyprtk_detect_pm` | Returns the manager key | `pkgmanager.sh:19` |
| `hyprtk_pm_name` | Human-readable family name for the UI | `pkgmanager.sh:35` |
| `pkg_install` | Install a list; a bad name is isolated, not fatal | `pkgmanager.sh:164` |
| `pkg_remove` | Best-effort remove; never fatal | `pkgmanager.sh:215` |
| `pkg_is_installed` | Query per manager | `pkgmanager.sh:147` |
| `aur_install` | Arch AUR via `yay`/`paru`; warns elsewhere | `pkgmanager.sh:246` |
| `hyprtk_run_root` | Runs as root directly or through `sudo`/`doas` | `pkgmanager.sh:77` |

The historic `_installPackagesPacman` / `_installPackagesYay` /
`_isInstalledPacman` helpers in `library.sh` are kept as thin wrappers so existing
callers keep working (`installer/scripts/library.sh:17`).

### `pkg_install`: batch first, then isolate

A single unavailable name would otherwise abort an entire apt/dnf/pacman
transaction. So `pkg_install` attempts the **whole batch** first; only if that
fails does it retry **one package at a time**, warning for the names that are
genuinely missing and keeping the rest installed
(`installer/scripts/pkgmanager.sh:196`). With `HYPRTK_DRYRUN=1` it just prints
the list (`installer/scripts/pkgmanager.sh:167`).

```mermaid
flowchart TD
    A["pkg_install p1 p2 p3"] --> B{"HYPRTK_DRYRUN?"}
    B -->|yes| C["print names"]
    B -->|no| D["batch install"]
    D -->|ok| E["done"]
    D -->|fail| F["install one-by-one"]
    F --> G["warn for missing names"]
```

---

## Per-family hardening

### apt must be lock-tolerant and non-interactive
`_apt` wraps every apt call with `DEBIAN_FRONTEND=noninteractive` and
`NEEDRESTART_MODE=a`, and passes `-o DPkg::Lock::Timeout=600`,
`--force-confdef` and `--force-confold` (`installer/scripts/pkgmanager.sh:97`).
This stops Mint/Ubuntu background updaters and `debconf`/`needrestart` prompts
from making the install look frozen.

`hyprtk_apt_wait_lock` waits **visibly** for the dpkg/apt locks (via `flock -n`,
5s steps, 10-minute cap) before the core package loop, announcing *"apt is locked
by a background updater — waiting…"* (`installer/scripts/pkgmanager.sh:107`).

### openSUSE versioned Python names
zypper packages Python modules under versioned names (`python313-psutil`) with no
unversioned alias. `hyprtk_zypper_pyname` maps a `python3-FOO` request to
`python3NN-FOO` for the running interpreter (`installer/scripts/pkgmanager.sh:132`).

### doas shim
When no real `sudo` binary exists but `doas` does, a POSIX-safe `sudo`
compatibility function maps the flags the dotfiles use onto `doas`, and is
exported so subshells inherit it (`installer/scripts/pkgmanager.sh:56`). Every
existing `sudo ...` call site then works unchanged.

### Subshell exports
Because `1-install.sh` runs steps through `bash -c`, every helper is exported
with `export -f` — otherwise `pkg_install` runs but its dependencies (`_apt`,
`hyprtk_zypper_pyname`, …) are "command not found" and the install silently does
nothing (`installer/scripts/pkgmanager.sh:413`).

---

## Extra repositories

Some packages live outside the base repos. `hyprtk_enable_extra_repos` enables
the standard extra repo per family, idempotently and best-effort
(`installer/scripts/pkgmanager.sh:399`):

| Family | Repo enabled | Why |
| --- | --- | --- |
| dnf | RPMFusion free + nonfree | NVIDIA, `mesa-*-freeworld`, `unrar` |
| apt | Debian contrib/non-free/non-free-firmware | NVIDIA, `unrar`, intel-media |
| xbps | Void `nonfree` | NVIDIA, `unrar` |
| apk | none exists | Alpine genuinely has no NVIDIA/`unrar` packages |

### Adding a PPA without `add-apt-repository`
`hyprtk_apt_add_ppa` adds a Launchpad PPA by fetching its signing key and writing
a `sources.list.d` entry — needing only `curl` + apt, not
`software-properties-common` or a reachable Launchpad API (which fails in
minimal/containerised Ubuntu & Mint) (`installer/scripts/pkgmanager.sh:305`).
`hyprtk_ubuntu_codename` handles Mint's split `VERSION_CODENAME`/`UBUNTU_CODENAME`
(`installer/scripts/pkgmanager.sh:283`). Used for the `cppiber/hyprland` PPA and
the `zhangsongcui3371/fastfetch` PPA.

---

## The package-script pattern

Each `hypr/packages/<name>.sh` carries the **complete native list** for every
family it supports, plus the AUR list. Example — `hypr/packages/hyprland.sh`:

```bash
case "$HYPRTK_PM" in
pacman) PKGS=(hyprland xdg-desktop-portal-wlr swayidle … ) ; AUR=(awww swaylock-effects … ) ;;
apt)    PKGS=(hyprland xdg-desktop-portal-wlr … libgtk-layer-shell0 …) ;;
dnf)    PKGS=(hyprland … gtk-layer-shell …) ;;
zypper) PKGS=(hyprland … libgtk-layer-shell0 …) ;;
xbps)   PKGS=(… ) ;;   # hyprland built from source, intentionally absent
apk)    PKGS=(hyprland … gtk-layer-shell …) ;;
esac
```

There is **no** "assume the Arch name" fallback — names are explicit, and a
package absent on a family is simply not in that family's list
(`PORTABILITY.md:30`). The script is marked `hyprtk-pkglist` and ends with:

```bash
if [ "${1:-}" = "--list" ]; then printf '%s ' "${PKGS[@]}" "${AUR[@]}"; echo; exit 0; fi
pkg_install "${PKGS[@]}"
aur_install "${AUR[@]}"
```

so the installer can preview the package list in its spinner
(`hypr/packages/hyprland.sh:136`).

---

## See also

- **[Supported Distributions](Supported-Distributions)** — the resulting matrix
- **[Installer Internals](Installer-Internals)** — where `pkgmanager.sh` is sourced
- **[Source Builds](Source-Builds)** — what happens when no package exists
