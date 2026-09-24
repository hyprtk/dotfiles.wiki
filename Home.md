# hyprtk dots

**Any distro. One install. One pywal-powered theme.**

A single installer for a fully themed **Hyprland (Wayland)** desktop on **any Linux
distribution** — with **XFCE (Xorg)** kept as a safety net. One wallpaper drives
every colour on screen via **pywal16** (bundled): the bar, rofi, the app menu,
the lock screen and even your icons all stay in sync.

`Arch` · `Archbang` · `Archcraft` · `Archman` · `BSLX` · `CachyOS` · `EndeavourOS` · `Garuda` · `Kiro` · `Manjaro` · `RebornOS` · `Debian/Ubuntu` · `Fedora/RHEL` · `openSUSE` · `Void` · `Alpine` · `Gentoo` · `NixOS`

---

## Install

> Back up your existing `~/.config` before running.

```bash
git clone https://github.com/hyprtk/dotfiles.git ~/hyprtk
cd ~/hyprtk
sh ./1-install.sh
```

The installer is a guided `gum` TUI: it detects your distro, then asks about
package groups, dotfiles and services before installing everything.

> Every system is different — results can vary. Review the prompts before accepting.

See **[Installation](Installation)** for a step-by-step walkthrough and
**[Supported Distributions](Supported-Distributions)** for the per-family matrix.

---

## What you get

| Area | What it is |
| --- | --- |
| **Compositor** | Hyprland (Wayland), floating/split hybrid workflow, Lua config (Hyprland ≥ 0.55) |
| **Fallback** | XFCE stays installed as an Xorg safety net |
| **Terminal** | Alacritty + starship prompt |
| **Editor** | Neovim (Vim fallback) |
| **App launcher** | Rofi (plus the in-bar start menu) |
| **Status bar** | [hyprtk-bar](hyprtk-bar) — pywal-themed taskbar with built-in menus |
| **Desktop widgets** | Free-floating clock, weather, audio visualizer, hard disks, network, CPU/RAM and system info — drag to place, snap into groups, pywal-themed |
| **Theming** | pywal16 (bundled), live, from your wallpaper |
| **Wallpaper** | Matuwall film-strip picker + rofi list + random (awww daemon) |
| **Screenshots** | grim & slurp |
| **Screen recording** | wf-recorder |
| **Clipboard** | cliphist |
| **Screen lock** | swaylock-effects (swaylock on non-Arch) |
| **Files** | Thunar |
| **USB writer** | [hyprtk-usb](hyprtk-usb) — write a hyprtk ISO to a USB stick (+ optional persistence) |

---

## Wiki contents

### Onboarding

| Page | For |
| --- | --- |
| **[Installation](Installation)** | Zero-to-hero: prerequisites → clone → run → first boot |
| **[Architecture](Architecture)** | How the repo and the installer fit together (principal-level overview) |
| **[Supported Distributions](Supported-Distributions)** | What runs where, and what is Arch-only |

### Using it

| Page | Covers |
| --- | --- |
| **[Keybindings](Keybindings)** | Every keybinding shipped with the dotfiles |
| **[Hyprland Configuration](Hyprland-Configuration)** | The Lua config modules: input, monitors, windowrules, autostart |
| **[Theming and pywal16](Theming-and-pywal16)** | How one wallpaper recolours the whole desktop |
| **[hyprtk-bar](hyprtk-bar)** | The status bar, start menu, arc menu and notification center |
| **[hyprtk-usb](hyprtk-usb)** | Writing a hyprtk ISO to a USB stick |
| **[Troubleshooting](Troubleshooting)** | Common gotchas, manual gaps and verification |

### Internals

| Page | Covers |
| --- | --- |
| **[Installer Internals](Installer-Internals)** | `1-install.sh` — detection, elevation, spinner, distro hooks |
| **[Package-Manager Abstraction](Package-Manager-Abstraction)** | `pkgmanager.sh` — one API across pacman/apt/dnf/zypper/xbps/apk |
| **[Source Builds](Source-Builds)** | awww, Hyprland and apps built from source where no package exists |

---

## Companion wikis

hyprtk is a small suite; this repo is the installer and desktop config, but two
companion projects are documented in their own wikis:

| Project | What it is | Docs |
| --- | --- | --- |
| **hyprtk-bar** | The GTK3 taskbar, start/arc menus and notification centre | **[hyprtk-bar wiki ↗](https://github.com/hyprtk/hyprtk-bar/wiki)** |
| **hyprtk-usb** | Write a hyprtk ISO to a USB stick (+ persistence) | [repository ↗](https://github.com/hyprtk/hyprtk-usb) |

Within this wiki, see **[hyprtk-bar](hyprtk-bar)** and **[hyprtk-usb](hyprtk-usb)**
for how the dotfiles vendor and install them.

---

## License

[GPL-2.0](https://github.com/hyprtk/dotfiles/blob/main/LICENSE)
