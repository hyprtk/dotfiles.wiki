<p align="center"><img src="hyprtk-banner.png" alt="hyprtk dots — part of the hyprtk suite" width="100%" /></p>

# hyprtk dots

**Any distro. One install. One pywal-powered theme.**

A single installer for a fully themed **Hyprland (Wayland)** desktop on **any Linux
distribution** — with **XFCE (Xorg)** kept as a safety net. One wallpaper drives
every colour on screen via **pywal16** (bundled): the bar, the app launcher,
the file manager, the editor, the lock screen and even your icons all stay in sync.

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
| **App launcher** | The bar's own launcher (search, run, files, windows, categories) |
| **Status bar** | [hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt) — Qt6/QML taskbar: launcher, quick settings, tray, notifications, desktop widgets |
| **Desktop widgets** | Free-floating clock, weather, audio visualizer, hard disks, network, CPU/RAM and system info — drag to place, snap into groups, pywal-themed |
| **Theming** | pywal16 (bundled), live, from your wallpaper |
| **Wallpaper** | The bar's Themer (wallpaper grid + pywal) and matuwall's film-strip picker (awww daemon) |
| **Screenshots** | grim & slurp |
| **Screen recording** | wf-recorder |
| **Clipboard** | cliphist |
| **Screen lock** | swaylock-effects (swaylock on non-Arch) |
| **Files** | hyprtk-fm (`Super+F`), Thunar kept as a fallback |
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

hyprtk is a suite; this repo is the installer and desktop configuration. The
apps are documented in their own repositories and wikis:

| Project | What it is | Docs |
| --- | --- | --- |
| **hyprtk-bar-qt** | The Qt6/QML taskbar: launcher, quick settings, tray, notifications, desktop widgets | **[wiki ↗](https://github.com/hyprtk/hyprtk-bar-qt/wiki)** |
| **hyprtk-file-manager** | The file manager (`Super+F`), Quickshell + Python | **[wiki ↗](https://github.com/hyprtk/hyprtk-file-manager/wiki)** |
| **hyprtk-term** | The terminal (`Super+Return`), libvterm core | **[wiki ↗](https://github.com/hyprtk/hyprtk-term/wiki)** |
| **hyprtk-editor** | The text editor (`Super+E`) | **[wiki ↗](https://github.com/hyprtk/hyprtk-editor/wiki)** |
| **hyprtk-calc** | The calculator | **[wiki ↗](https://github.com/hyprtk/hyprtk-calc/wiki)** |
| **hyprtk-shot** | Screenshot overlay: annotate, pin, slurp | **[wiki ↗](https://github.com/hyprtk/hyprtk-shot/wiki)** |
| **hyprtk-rec** | Screen recorder: HUD, audio, replay, GIF | **[wiki ↗](https://github.com/hyprtk/hyprtk-rec/wiki)** |
| **hyprtk-system-manager** | `hyprtk-settings`: displays, users, network, power, privacy | **[wiki ↗](https://github.com/hyprtk/hyprtk-system-manager/wiki)** |
| **hyprtk-usb** | Write a hyprtk ISO to a USB stick (+ persistence) | [repository ↗](https://github.com/hyprtk/hyprtk-usb) |

The bar, the file manager and the terminal are each vendored the same way — see
**[Architecture](Architecture)** for the model and **[Installation](Installation)**
for where the steps run.

---

## License

[GPL-2.0](https://github.com/hyprtk/dotfiles/blob/main/LICENSE)

---

## Part of the hyprtk suite

hyprtk is one desktop kept in twelve repositories — this wiki documents one of
them, and every project installs or configures part of the same pywal-themed,
Arch-first Hyprland setup:

| project | what it is |
| --- | --- |
| [**dotfiles**](https://github.com/hyprtk/dotfiles) | the desktop itself: the any-distro installer, the Hyprland Lua config, themes and 60+ scripts |
| [**hyprtk-bar-qt**](https://github.com/hyprtk/hyprtk-bar-qt) | the Qt6/QML (Quickshell) bar: launcher, notifications, tray, quick settings, desktop widgets |
| [**hyprtk-fm**](https://github.com/hyprtk/hyprtk-file-manager) | the Qt6/QML file manager — default for `Super+F` and `inode/directory` |
| [**hyprtk-editor**](https://github.com/hyprtk/hyprtk-editor) | the Qt Quick text editor — default for `text/plain` and `text/markdown` |
| [**hyprtk-term**](https://github.com/hyprtk/hyprtk-term) | the Qt Quick terminal: libvterm core, tabs, scrollback search, pywal palette |
| [**hyprtk-calc**](https://github.com/hyprtk/hyprtk-calc) | the Qt Quick calculator: exact decimal arithmetic, three modes |
| [**hyprtk-shot**](https://github.com/hyprtk/hyprtk-shot) | the screenshot tool: frozen overlay, crop grips, annotations, window picker, pin to screen |
| [**hyprtk-rec**](https://github.com/hyprtk/hyprtk-rec) | the screen recorder: wf-recorder/wl-screenrec, mixed audio, GIF, trim, HUD |
| [**hyprtk-system-manager**](https://github.com/hyprtk/hyprtk-system-manager) | the suite's System Settings: displays, users, appearance, fonts, network, updates and suite app settings |
| [**config-manager**](https://github.com/hyprtk/hyprtk-hyprland-config-manager) | the Hyprland settings GUI, opened from the bar's Settings |
| [**hyprtk-usb**](https://github.com/hyprtk/hyprtk-usb) | writes a hyprtk ISO to a USB stick, with optional persistence |
| [**Hyprtk-ISO-Creator**](https://github.com/hyprtk/Hyprtk-ISO-Creator) | builds the installable ISO: `airootfs`, package lists, first-run seed |

Wikis: [dots](https://github.com/hyprtk/dotfiles/wiki) · [bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki) · [file-manager](https://github.com/hyprtk/hyprtk-file-manager/wiki) · [terminal](https://github.com/hyprtk/hyprtk-term/wiki) · [editor](https://github.com/hyprtk/hyprtk-editor/wiki) · [calculator](https://github.com/hyprtk/hyprtk-calc/wiki) · [screenshot](https://github.com/hyprtk/hyprtk-shot/wiki) · [recorder](https://github.com/hyprtk/hyprtk-rec/wiki) · [system manager](https://github.com/hyprtk/hyprtk-system-manager/wiki)
