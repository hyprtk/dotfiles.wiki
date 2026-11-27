# Installation

This page is the zero-to-hero path: from a clean system to a themed Hyprland
session. For *why* the installer is built the way it is, see
[Installer Internals](Installer-Internals); for *what runs where*, see
[Supported Distributions](Supported-Distributions).

---

## Before you start

1. **Back up your existing configuration.** The installer replaces
   `~/.config` entries (via symlinks) and edits system services. It does not
   back anything up for you.

   ```bash
   cp -a ~/.config ~/.config.bak
   ```

2. **Use a path with no spaces or special characters.** `1-install.sh` refuses
   to run from a path containing anything outside `[A-Za-z0-9_/.+-]`, because
   its spinner runs commands through `bash -c` and a space would be re-parsed as
   code (`1-install.sh:23`). `~/hyprtk` is the canonical location.

3. **Have `bash` available.** The installer and every package script use bash
   arrays and `BASH_SOURCE`. On Alpine and minimal Void install it first:

   ```sh
   apk add bash          # Alpine
   xbps-install -S bash  # Void
   ```

4. **Be on a graphical target with `sudo` (or `doas`, or be root).** Package
   installation needs elevation; see [Installer Internals](Installer-Internals)
   for how the installer handles password prompts and non-`sudo` systems.

---

## Install

```bash
git clone https://github.com/hyprtk/dotfiles.git ~/hyprtk
cd ~/hyprtk
sh ./1-install.sh
```

The installer is a guided `gum` TUI. It auto-detects your distro from
`/etc/os-release` and shows the detection result before asking you to confirm
(`1-install.sh:495`). If auto-detection fails, it presents a manual menu that
includes the generic families (`1-install.sh:517`).

---

## What the installer does, in order

Each phase below is a section in `1-install.sh`. Steps that can fail are
collected and reported truthfully at the end rather than printing a false `OK`
(`1-install.sh:47`).

| # | Phase | Detail |
| --- | --- | --- |
| 1 | **Preflight** | Runs `check_gum` (proves the bundled `gum` executes — matters on musl), prints the disclaimer |
| 2 | **Distro detection** | Reads `ID` then `ID_LIKE` from `/etc/os-release`; manual fallback menu |
| 3 | **Distro hooks** | Sources `installer/steps/<distro>.sh` (Arch-based distros only) |
| 4 | **Elevation** | Authenticates once, visibly, and keeps the credential alive; installs a temporary nopass rule on run0/doas systems |
| 5 | **Libraries** | Sources `library.sh` → `pkgmanager.sh`; exports helpers for spinner subshells |
| 6 | **Timezone** | `installer/scripts/set-timezone.sh` |
| 7 | **AUR helper** | On Arch only: builds `yay` if no helper is present |
| 8 | **Graphics card** | `hypr/packages/graphics-card.sh` (Intel/AMD/NVIDIA detection) |
| 9 | **Extra repositories** | RPMFusion (dnf), contrib/non-free (Debian), nonfree (Void) |
| 10 | **Core packages** | Loops over `hyprland xfce4 filetools webtools printers network media terminaltools systemtools system sddm-check sddmgrub matuwall 3dprinting` |
| 11 | **Interactive package steps** | `hyprviz`, `wallpapers`, `fonts` run outside the spinner (they prompt) |
| 12 | **Wallpaper daemon** | `awww-install.sh` then `awww-wrapper.sh` |
| 13 | **Hyprland ≥ 0.55** | `hyprland-src-install.sh` builds it from source where the distro is too old |
| 14 | **Source-built apps** | `srcapps-install.sh` (gtk4-layer-shell, swappy, nwg-look, starship, …) |
| 15 | **pywal16** | Provisions the bundled pywal16 from hyprtk-bar-qt (`--wal-only`) |
| 16 | **Root icons** | Papirus icons for the root account |
| 17 | **pywal init** | Renders the palette from `assets/Wallpapers/default.png` and sets the wallpaper |
| 18 | **Hyprland config** | Confirms, then enables Bluetooth, cleans cross-desktop autostart, os-release branding, Cockpit, Samba |
| 19 | **Dotfiles** | Symlinks every `configs/*` and `hypr/` entry into `~/.config` (see below) |
| 20 | **Shell** | Installs zsh, oh-my-zsh + plugins, sets zsh as the login shell |
| 21 | **Standalone apps** | Links `installer/standalone/` into `~/.local/bin` |
| 22 | **hyprtk-bar-qt** | Runs the vendored bar installer (autostarted later by `autostart.lua`; it also provisions the vendored file manager and terminal) |
| 23 | **hyprtk-usb** | Builds the venv + GUI entry |
| 24 | **Root config + sudoers** | Copies `configs/root/.` into `/root/`, installs sudoers drop-ins |
| 25 | **Completion** | Prints the install log path, next steps, and any failed steps |

### How dotfiles are deployed

Configuration is **symlinked**, not copied. `_installSymLink`
(`installer/scripts/library.sh:62`) links each config directory from the repo
clone into `~/.config`, so editing `~/hyprtk/...` edits the live config and
`git pull` updates it. Two exceptions are symlinked to the **pywal-rendered**
file when present, falling back to the static repo config:

- `~/.config/swaylock/config` → `~/.cache/wal/swaylock-config` (or the
  `swaylock-plain` variant when the binary lacks effects) (`1-install.sh:923`)
- `~/.config/matuwall/config.toml` → `~/.cache/wal/matuwall-config.toml`
  (`1-install.sh:941`)

---

## Dry run

Set `HYPRTK_DRYRUN=1` to make the package/source steps print what they *would*
do without touching the system:

```bash
HYPRTK_DRYRUN=1 sh ./1-install.sh
```

This is the same switch the container test harnesses use — see
[Troubleshooting](Troubleshooting#verification).

---

## After the install

The completion screen points at three follow-ups (`1-install.sh:1078`):

1. **Set your keyboard layout** in `~/hyprtk/hypr/input.lua` (the default is
   `gb`).
2. **Set your screen resolution / monitors** in `~/hyprtk/hypr/monitors.lua`.
3. **Reboot.**

If any step failed, the installer lists them and points at the log:
`~/hyprtk/install.log` (also written as `$SCRIPT_DIR/install.log`,
`1-install.sh:46`).

---

## Next

- Learn the keys: **[Keybindings](Keybindings)**
- Understand the config: **[Hyprland Configuration](Hyprland-Configuration)**
- Change the look: **[Theming and pywal16](Theming-and-pywal16)**
- Something broke: **[Troubleshooting](Troubleshooting)**
