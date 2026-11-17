# hyprtk-bar

> **Retired.** The GTK3 `hyprtk-bar` was replaced by **hyprtk-bar-qt**
> (Qt6/QML on Quickshell). This page is kept for history — see the
> [hyprtk-bar-qt wiki ↗](https://github.com/hyprtk/hyprtk-bar-qt/wiki)
> and the [repository ↗](https://github.com/hyprtk/hyprtk-bar-qt).


**hyprtk-bar** is the centrepiece of the desktop: a modern, feature-complete
taskbar for the Hyprland Wayland compositor, built with GTK3 and the
layer-shell protocol. It hosts app launchers, workspaces, a task list, system
monitoring, a system tray, quick settings and a built-in notification centre —
all themed live from your pywal16 palette (`installer/hyprtk-bar/README.md:1`).

> **Full bar documentation lives in its own wiki:**
> **[hyprtk-bar wiki ↗](https://github.com/hyprtk/hyprtk-bar/wiki)** — modules,
> configuration, theming, menus, notifications, the tray and the system monitor.

---

## Features

- **Fully modular bar** — arrange modules across left / centre / right sections,
  show/hide and reorder them from the built-in settings window.
- **Live theming** — one wallpaper drives the whole palette via pywal16; the bar
  re-themes the moment the palette changes, with no restart.
- **Task list** — pinned + running apps grouped by class, hover previews, click
  to focus/minimise, middle-click to close.
- **Workspaces** — compact chips; click to switch; occupied/empty shown, active
  highlighted.
- **Notification centre** — a built-in `org.freedesktop.Notifications` daemon
  renders floating toasts and collects them in a panel with actions. **No
  separate daemon needed.**
- **System tray** — full StatusNotifier (SNI) support, including native
  `com.canonical.dbusmenu` menus.
- **Quick settings** — Wi-Fi / Bluetooth toggles, volume slider with mute,
  brightness slider (auto-hidden when no backlight exists).
- **System monitor** — live CPU, RAM and disk readouts with warning levels.
- **Desktop widgets** — free-floating clock, weather, audio visualizer, hard
  disks, network, CPU/RAM and system info, dragged into place with
  `Super + Shift + left mouse` and **snapped into groups** with a uniform cell;
  they keep clear of the bar and follow the pywal palette.
- **Show-desktop sliver** — a slim strip that minimises/restores every window on
  the active workspace.
- **Multi-monitor** — one bar per monitor; tray and notification daemon stay on
  the primary bar.
- **Start menu** — a full application menu built into the bar (search,
  favourites, recents, power buttons; whisker/win7/win11/plasma layouts),
  toggled with `Super + Space` or the start button.
- **Arc menu** — a FAB in a screen corner that fans its items out on click
  (`Super + Ctrl + M`).
- **Floating settings window** — drag by the header, change everything live.

---

## Desktop widgets

The bar also owns a set of **free-floating desktop widgets** — clock, weather,
audio visualizer, hard disks, network, processor / RAM and system info — as
layer-shell surfaces independent of the bar itself. Move one with
`Super + Shift + left mouse`; drop it near another to **snap** them into a
horizontal / vertical group with a uniform size and content scaled to fit. They
theme from pywal and are clamped so they never overlay the bar. Configured from
the settings window's **Widgets** page.

> Full details in the bar wiki:
> **[Desktop Widgets ↗](https://github.com/hyprtk/hyprtk-bar/wiki/Desktop-Widgets)**.

---

## How it fits the dotfiles

hyprtk-bar is a **separate shared project**
([`hyprtk/hyprtk-bar`](https://github.com/hyprtk/hyprtk-bar)) and is **vendored**
into the dotfiles at `installer/hyprtk-bar/`. The installer runs the vendored
`install.sh` near the end of the run (`1-install.sh:1013`), and `autostart.lua`
launches `~/.local/bin/hyprtk-bar` on session start (`hypr/autostart.lua:10`).

```mermaid
graph LR
    BAR["hyprtk/hyprtk-bar<br>(source repo)"] --> VEND["dotfiles: installer/hyprtk-bar/"]
    VEND --> INST["1-install.sh → install.sh"]
    INST --> L1["~/.local/share/hyprtk-bar/ (venv + source)"]
    INST --> L2["~/.local/bin/hyprtk-bar"]
    INST --> L3["~/.local/bin/wal (bundled pywal16)"]
    AUTO["hypr/autostart.lua"] --> L2
```

> The vendored copy must never drift from the bar repo — bar changes are made in
> `hyprtk-bar/`, then vendored byte-identically.

---

## Installation

The dotfiles installer runs this for you. To install the bar standalone:

```bash
cd installer/hyprtk-bar
./install.sh
```

`install.sh` (`installer/hyprtk-bar/install.sh:1`):

1. Detects the package manager and installs any missing system dependencies
   (GTK3, `gtk-layer-shell`, PyGObject, pycairo, venv tooling).
2. Creates `~/.local/share/hyprtk-bar/` with a `--system-site-packages` venv.
3. Pip-installs `dbus-next` and editable-installs the bar (`--no-deps` —
   PyGObject/pycairo come from the system).
4. Drops a `hyprtk-bar` launcher on `~/.local/bin`.
5. Vendors pywal16 and drops a `wal` launcher — **no separate pywal install**.
   `--wal-only` provisions just this (used by `1-install.sh:740`).
6. Installs a desktop entry.

Flags: `--dry-run`, `--no-deps`, `--no-extras`, `--wal-only`, `--uninstall`,
`--help`.

### Requirements

A Hyprland session, Python ≥ 3.10, GTK3 + `gtk-layer-shell`
(GObject-Introspection typelibs), PyGObject/pycairo from the package manager, and
`dbus-next` in the venv (`installer/hyprtk-bar/README.md:47`).

### Cross-distro

`install.sh` detects pacman / apt / dnf / zypper / xbps / apk / emerge / nix and
installs the right typelib + PyGObject/pycairo + venv packages per family. It
warns (never fails) when `gtk-layer-shell` is below **0.9**. A container CI matrix
(`.github/workflows/install-matrix.yml`) exercises the installer on seven distro
families.

### NixOS

```bash
nix run github:hyprtk/hyprtk-bar
```

or add `inputs.hyprtk-bar.url = "github:hyprtk/hyprtk-bar";`. The derivation
(`derivation.nix`) installs the bar and surfaces its data dir via
`HYPRTK_BAR_DATA_DIR`; config stays at `~/.config/hyprtk-bar/config.json`.

---

## Configuration

Config is JSON at **`~/.config/hyprtk-bar/config.json`**. The shipped default
sets the bar at the bottom, height 42, radius 12, `use_pywal: true`, a
Tokyo-Night-ish fallback theme, and a start menu with Brave/Alacritty/Thunar
pinned (`installer/hyprtk-bar/config.json:1`). Most people change it through the
bar's own settings window rather than by hand.

---

## Toggle scripts

The keybindings call small launcher scripts installed to `~/.local/bin`:

| Script | Binding | Purpose |
| --- | --- | --- |
| `hyprtk-bar-menu-toggle.sh` | `Super + Space` | Toggle the start menu |
| `hyprtk-bar-arc-toggle.sh` | `Super + Ctrl + M` | Toggle the arc menu |
| `hyprtk-bar-clipboard-toggle.sh` | `Super + Ctrl + C` | Toggle clipboard history |
| `hyprtk-bar-widget-move.sh` | `Super + Shift + left mouse` | Start/stop a desktop-widget move (writes the bar's move FIFO) |
| `appsmenu.sh` | `Super + D` / `Super + Ctrl + Return` | Rofi app menu |

---

## See also

- **[Theming and pywal16](Theming-and-pywal16)** — the palette the bar follows
- **[Keybindings](Keybindings)** — how to open the menus
- **[Hyprland Configuration](Hyprland-Configuration)** — the autostart entry
- **[hyprtk-bar wiki ↗](https://github.com/hyprtk/hyprtk-bar/wiki)** — the bar's full docs
