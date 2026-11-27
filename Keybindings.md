# Keybindings

Every keybinding is defined in `hypr/keybindings.lua` with `mainMod = "SUPER"`
(`hypr/keybindings.lua:6`). **`Super` is the Windows key.** This page mirrors
that file — it is the source of truth.

---

## Apps and windows

| Key | Action | Command |
| --- | --- | --- |
| `Super + Return` | Terminal | `alacritty` |
| `Super + Space` | Start menu (in-bar) | `hyprtk-bar-qt-menu-toggle` |
| `Super + D` | App launcher (in-bar) | `hyprtk-bar-qt-launcher-toggle` |
| `Super + Q` | Close window | `window.close` |
| `Super + M` | Toggle fullscreen | `window.fullscreen` |
| `Super + F` | File manager (**hyprtk-fm**, Thunar fallback) | `hyprtk-fm` |
| `Super + B` | Brave | `brave` |
| `Super + Ctrl + B` | Chromium | `chromium` |
| `Super + X` | Exit session | `exit` |
| `Super + V` | Float / resize 1024×768 / center | composite bind |
| `Super + J` | Toggle split | `layout togglesplit` |
| `Super + K` | Swap split | `layout swapsplit` |
| `Super + ←/→/↑/↓` | Move focus | `focus` |
| `Super + R` | Reload Hyprland config | `hyprctl reload` |

> `Super + V` is a composite bind: it toggles floating, then resizes to
> 1024×768 and centers the window (`hypr/keybindings.lua:41`).

---

## Workspaces

| Key | Action |
| --- | --- |
| `Super + 1…0` | Switch to workspace 1–10 |
| `Super + Shift + 1…0` | Move window to workspace 1–10 |
| `Super + mouse_down` / `mouse_up` | Next / previous workspace (`e+1` / `e-1`) |

---

## Wallpaper and theming

| Key | Action | Command |
| --- | --- | --- |
| `Super + W` | Matuwall film-strip picker | `matuwall-toggle.sh` |
| `Super + Shift + W` | Random wallpaper | `updatewal-awww.sh` |
| `Super + Ctrl + W` | Wallpaper list (gum picker) | `wallpaper-awww.sh` |
| `Super + Ctrl + C` | Clipboard history (bar) | `hyprtk-bar-qt-clipboard-toggle` |
| `Super + Ctrl + M` | Arc menu (bar FAB) | `hyprtk-bar-qt-arc-toggle` |

> The old waybar-theme binds (`Super + Ctrl + T`, `Super + Shift + B`) are gone:
> all system theming now lives in the bar's Theme Manager, opened from the
> wallpaper glyph in the bar (see the
> [hyprtk-bar-qt wiki ↗](https://github.com/hyprtk/hyprtk-bar-qt/wiki)).

---

## Media and system

| Key | Action | Command |
| --- | --- | --- |
| `Super + Print` / `Super + P` | Screenshot | `ssdetect.sh` |
| `Super + Shift + Print` | Start screen recording | `wf-record-start.sh` |
| `Super + Alt + Print` / `Super + Alt + P` | Stop screen recording | `wf-record-stop.sh` |
| `Super + C` | Color picker | `hyprpicker` |
| `Super + Ctrl + Q` | Power menu | `hyprlogout/logout.sh` |
| `Super + Ctrl + U` | Volume control | `pavucontrol` |
| `Super + Ctrl + P` | Package manager GUI | `pamac-manager` |
| `Super + Ctrl + F` | File manager helper | `filemanager.sh` |
| `XF86MonBrightnessUp/Down` | Brightness (repeat) | `brightnessctl` |

---

## Window manipulation

| Key | Action |
| --- | --- |
| `Super + mouse:272` (left) | Drag window |
| `Super + mouse:273` (right) | Resize window |
| `Super + Shift + ←/→` | Resize width ±100px |
| `Super + Shift + ↑/↓` | Resize height ±100px |

---

## Desktop widgets

| Key | Action |
| --- | --- |
| `Super + Shift + mouse:272` (left) | Move a desktop widget — drop it near another to **snap** them into a group |

> Desktop widgets are the free-floating clock / weather / visualizer / disks /
> network / CPU-RAM / sysinfo surfaces owned by the bar. `Super + left mouse`
> stays window-drag; the widget move is compositor-side — a Hyprland bind runs
> `hyprtk-bar-qt-widget-move` (see the
> [bar wiki's Desktop Widgets page ↗](https://github.com/hyprtk/hyprtk-bar-qt/wiki/Desktop-Widgets)).

---

## Passthrough submap (VMs)

`Super + Shift + P` enters the `passthru` submap so the **Super key passes
through to a virtual machine**; `Super + Escape` resets it back to the main
keymap (`hypr/keybindings.lua:100`).

```mermaid
stateDiagram-v2
    [*] --> Main
    Main --> passthru: Super + Shift + P
    passthru --> Main: Super + Escape
```

---

## Customising

Edit `~/hyprtk/hypr/keybindings.lua`, then reload with `Super + R` (or
`hyprctl reload`). Because the config is Lua, a bind is a function call:

```lua
hl.bind(mainMod .. " + RETURN", hl.dsp.exec_cmd("alacritty"))
hl.bind(mainMod .. " + Q",      hl.dsp.window.close())
```

See **[Hyprland Configuration](Hyprland-Configuration)** for the rest of the
config modules.
