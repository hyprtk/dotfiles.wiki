# Theming and pywal16

One wallpaper drives every colour on screen. This page explains how that works
end to end: the wallpaper daemon, the pywal16 pipeline, the template files, and
what re-themes live when the palette changes.

---

## The idea

**pywal16** (a maintained fork of pywal) extracts a 16-colour palette from the
current wallpaper and renders it into every application's config through
**templates**. Nothing is colour-configured by hand — change the wallpaper and
the whole desktop follows.

pywal16 is **bundled inside hyprtk-bar-qt** at `installer/hyprtk-bar-qt/vendor/pywal16`
and exposed as the `wal` command by the bar's installer, so there is **no AUR or
PyPI dependency** (`README.md:27`). The installer provisions it early with
`installer/hyprtk-bar-qt/install.sh --wal-only` (`1-install.sh:762`).

---

## The pipeline

```mermaid
flowchart LR
    W["Wallpaper<br>assets/Wallpapers/default.png"] --> P["wal (pywal16)<br>extract palette"]
    P --> C["~/.cache/wal/<br>colors.json + rendered templates"]
    C --> H["colors-hyprland.lua → window borders"]
    C --> R["colors-rofi-pywal.rasi → legacy (rofi retired)"]
    C --> S["swaylock-config → lock screen"]
    C --> M["matuwall-config.toml → wallpaper picker"]
    C --> B["the bar's live palette"]
    C --> I["change-icons.sh → recoloured Papirus"]
    C --> GTK["GTK / Xresources"]
```

During install, pywal is initialised twice: once early from
`assets/Wallpapers/default.png` (`1-install.sh:767`) and again after the dotfile
symlinks are in place so the templates render (`1-install.sh:886`). The
`wal -n` flag skips pywal's own wallpaper-setting — the installer sets the
wallpaper via awww instead, because letting pywal also set it can block
(`1-install.sh:761`).

### The ImageMagick TXT-coder trap
pywal reads the palette with `magick … -unique-colors txt:-`. ImageMagick 7
ships a security policy that denies the TXT coder, in which case the command
exits 0 with no output and `~/.cache/wal/colors.json` is never written — pywal
"succeeds" with no result. The bundled bar script
`fix-imagemagick-policy.sh` removes TXT from the policy before init
(`1-install.sh:756`).

---

## Templates

Templates live in `configs/wal/templates/` and are rendered into
`~/.cache/wal/`:

| Template | Renders to | Consumed by |
| --- | --- | --- |
| `colors-hyprland.lua` | `~/.cache/wal/colors-hyprland.lua` | `hypr/window.lua` border colours |
| `colors-hyprland.conf` | `~/.cache/wal/hyprland-colors.conf` | legacy conf consumers |
| `colors-rofi-pywal.rasi` | rofi theme | legacy — rofi was replaced by the in-bar launcher |
| `colors-waybar.css` | `@define-color` block | the bar / legacy waybar CSS |
| `colors-wlogout.css` | wlogout CSS | logout screen |
| `matuwall-config.toml` | `~/.cache/wal/matuwall-config.toml` | matuwall picker |
| `swaylock-config` | `~/.cache/wal/swaylock-config` | swaylock-effects |
| `swaylock-plain-config` | `~/.cache/wal/swaylock-plain-config` | plain swaylock |
| `cava_config` | cava visualiser | cava |

For example, `colors-hyprland.lua` defines `local color0 … color15` from the
palette (`configs/wal/templates/colors-hyprland.lua:3`), which `hypr/window.lua`
loads to build the active/inactive border gradients.

> **Two configs are symlinked to their rendered file** when it exists, falling
> back to the static repo copy: `~/.config/swaylock/config` and
> `~/.config/matuwall/config.toml` (`1-install.sh:923`, `1-install.sh:941`).

---

## Wallpaper management

The daemon is **awww** (the renamed `swww`), installed by the installer via
`awww-install.sh` — native package on Void/Alpine, otherwise built from source
(`1-install.sh:710`, see [Source Builds](Source-Builds)).

| Tool | What it does | Opened with |
| --- | --- | --- |
| **Matuwall** | Film-strip picker of installed wallpapers | `Super + W` |
| **Random wallpaper** | `updatewal-awww.sh` picks one and re-themes | `Super + Shift + W` |
| **Wallpaper list** | gum picker of installed wallpapers | `Super + Ctrl + W` |

When the wallpaper changes, `hypr/scripts/wal-watcher.sh` watches `awww query`,
runs `wal -i … -n -q`, copies the rendered colours where needed, reloads
Hyprland, recolours the Papirus icons, and restarts the `wob` OSD pipe
(`hypr/scripts/wal-watcher.sh:8`).

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant A as awww
    participant WW as wal-watcher.sh
    participant WAL as wal (pywal16)
    participant H as Hyprland / bar / icons
    U->>A: pick wallpaper (Super+W)
    A->>WW: awww query reports new image
    WW->>WAL: wal -i <img> -n -q
    WAL-->>WW: ~/.cache/wal/* rendered
    WW->>H: hyprctl reload · change-icons.sh · wob restart
```

---

## What the bar owns

All system theming — wallpaper, pywal, icons, swaylock, SDDM/GRUB — now lives
in **hyprtk-bar-qt**'s **Theme Manager**, opened from the wallpaper glyph in the
bar (`README.md:134`). It re-themes live from the pywal palette with no bar
restart. See the **[hyprtk-bar-qt wiki ↗](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**.

---

## Icons, cursor and GTK

- **Icons** — Papirus, recoloured to match the theme. The repo ships the icon
  set under `assets/papirus-icons/` (symlinked to `~/.local/share/icons`), and
  `change-icons.sh` recolours it on each wallpaper change.
- **Cursor** — Adwaita, set for the session via `XCURSOR_THEME`/`XCURSOR_SIZE`
  (`hypr/environment.lua:7`).
- **GTK** — `configs/gtk/gtk.sh` sets the GTK theme, `Papirus-Dark` icons,
  Adwaita cursor and `prefer-dark` via `gsettings` (`configs/gtk/gtk.sh:2`).

---

## See also

- **[Hyprland Configuration](Hyprland-Configuration)** — the border colours that consume the palette
- **[hyprtk-bar-qt wiki ↗](https://github.com/hyprtk/hyprtk-bar-qt/wiki)** — the Theme Manager and live re-theming
- **[Keybindings](Keybindings)** — wallpaper and clipboard binds
