# Hyprland Configuration

The Hyprland config is **Lua**, loaded from `hypr/hyprland.lua`. This requires
**Hyprland ≥ 0.55** — earlier versions ignore `hyprland.lua` and generate a stock
`hyprland.conf`, so none of the autostart, keybindings or window rules apply
(`PORTABILITY.md:147`). See [Supported Distributions](Supported-Distributions)
for how each distro reaches ≥ 0.55.

The whole `hypr/` tree is symlinked to `~/.config/hypr` by the installer
(`1-install.sh:914`), so editing files in `~/hyprtk/hypr/` edits the live config.

---

## Module map

`hypr/hyprland.lua` is a thin loader (`hypr/hyprland.lua:9`):

```lua
require("environment")   -- env vars + $TERMINAL
require("autostart")     -- what launches with the session
require("input")         -- keyboard, mouse, touchpad
require("monitors")      -- output layout
require("window")        -- gaps, borders (pywal-driven)
require("decoration")    -- rounding, blur, shadow
require("layouts")       -- dwindle/master settings
require("misc")          -- logo/splash, session-lock restore
require("keybindings")   -- every keybinding
require("windowrules")   -- floating/centering rules
require("nvidia")        -- NVIDIA environment tweaks
require("animations-high")  -- or animations-low
```

```mermaid
graph LR
    H["hyprland.lua"] --> ENV["environment"]
    H --> AUTO["autostart"]
    H --> CFG["input · monitors · window ·<br>decoration · layouts · misc"]
    H --> KEYS["keybindings"]
    H --> RULES["windowrules"]
    H --> NV["nvidia"]
    H --> ANIM["animations-high / -low"]
    W["~/.cache/wal/colors-hyprland.lua"] --> WIN["window.lua<br>(border colours)"]
```

| Module | Purpose | Source |
| --- | --- | --- |
| `environment.lua` | `WLR_*`, cursor theme/size, `GTK_THEME`, `XDG_SESSION_TYPE`, `TERMINAL=alacritty` | `hypr/environment.lua:5` |
| `autostart.lua` | Starts awww, hyprsunset, hyprtk-bar-qt, cliphist, nm-applet, blueman, wal, wob, polkit agent | `hypr/autostart.lua:5` |
| `input.lua` | Keyboard layout (`gb` default), `grp:win_space_toggle`, follow-mouse, touchpad | `hypr/input.lua:5` |
| `monitors.lua` | A single `preferred`/`auto`/scale-1 monitor rule | `hypr/monitors.lua:9` |
| `window.lua` | Gaps, border size, and the **pywal** active/inactive border gradients | `hypr/window.lua:40` |
| `decoration.lua` | Rounding 10, blur (size 6, 2 passes, xray), shadow | `hypr/decoration.lua:6` |
| `layouts.lua` | Dwindle/master layout parameters | `hypr/layouts.lua` |
| `misc.lua` | Disables the logo/splash, sets `allow_session_lock_restore` | `hypr/misc.lua:6` |
| `keybindings.lua` | All binds (see [Keybindings](Keybindings)) | `hypr/keybindings.lua` |
| `windowrules.lua` | Float/center rules for the bar settings, updates window, browsers, etc. | `hypr/windowrules.lua:5` |
| `nvidia.lua` | NVIDIA-specific env/settings | `hypr/nvidia.lua` |
| `animations-high.lua` / `animations-low.lua` | Animation profiles (high is active) | `hypr/hyprland.lua:29` |

---

## Things you'll want to edit first

### Keyboard layout — `hypr/input.lua`
The default is **`gb`** with `grp:win_space_toggle` for layout switching
(`hypr/input.lua:7`). The completion screen reminds you to change it
(`1-install.sh:1087`).

```lua
hl.config({
    input = {
        kb_layout  = "gb",                 -- ← your layout
        kb_options = "grp:win_space_toggle",
        follow_mouse = 1,
        touchpad = { natural_scroll = false },
    },
})
```

### Monitors — `hypr/monitors.lua`
Ships a single catch-all rule; replace it with your outputs or use
`nwg-displays` to overwrite the file (`hypr/monitors.lua:9`):

```lua
hl.monitor({ output = "", mode = "preferred", position = "auto", scale = 1 })
```

### NVIDIA — `hypr/nvidia.lua`
The installer points NVIDIA users at this file after install
(`1-install.sh:850`). See the [Troubleshooting](Troubleshooting) page for the
Alpine `nouveau` fallback (`MANUAL-GAPS.md:61`).

---

## Autostart

`autostart.lua` runs on the `hyprland.start` event (`hypr/autostart.lua:5`). Key
entries:

- `awww-daemon` — the wallpaper daemon
- `hyprsunset --identity` — gamma-based brightness on monitors without a backlight
- `~/.local/bin/hyprtk-bar-qt` — the bar (it owns `org.freedesktop.Notifications`)
- `wl-paste --watch cliphist store` — clipboard history
- `wal -R -q` — restore the last pywal palette
- `wob` — volume/brightness OSD (via a FIFO at `/tmp/wobpipe`)
- `wallpaper-restore.sh` + `wal-watcher.sh` — restore the wallpaper and watch for palette changes
- `polkit-agent.sh` — starts whichever polkit agent exists
- `dbus-update-activation-environment …` — registers the session with D-Bus
  (the systemd variant falls back to the plain update on non-systemd systems)

> **Note:** autostart deliberately does **not** call `hyprctl setcursor`. On a
> system with no D-Bus session bus (Void/runit) that lookup blocks the
> compositor's main thread and leaves a black screen; the cursor theme comes from
> `XCURSOR_THEME`/`XCURSOR_SIZE` instead (`hypr/autostart.lua:11`).

---

## Theming the borders

`window.lua` reads `~/.cache/wal/colors-hyprland.lua` (rendered by pywal) and
applies `color11`/`color4` to the active border and `color7`/`color1` to the
inactive border as a 45° gradient (`hypr/window.lua:35`). There are **no
fallback values** — the file must exist (pywal writes it during install), or the
config errors. See [Theming and pywal16](Theming-and-pywal16).

---

## Applying changes

- **Reload the config:** `Super + R` → `hyprctl reload` (`hypr/keybindings.lua:23`).
- **Check for config errors:** `hyprctl configerrors`.
- **Confirm the Lua config is live:** `hyprctl binds | grep -c dispatcher`
  should be > 0 (`PORTABILITY.md:166`).

---

## See also

- **[Keybindings](Keybindings)** — the full key list
- **[Theming and pywal16](Theming-and-pywal16)** — where the border colours come from
- **[hyprtk-bar-qt wiki ↗](https://github.com/hyprtk/hyprtk-bar-qt/wiki)** — the bar autostarted by `autostart.lua`
