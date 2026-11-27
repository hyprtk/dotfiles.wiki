# Installer Internals

`1-install.sh` is the single entry point for every distribution. It is a
~1100-line bash script built around a `gum` TUI. This page explains how it is
structured and the mechanisms that make one script work across pacman, apt, dnf,
zypper, xbps and apk.

For the package layer specifically, see
**[Package-Manager Abstraction](Package-Manager-Abstraction)**.

---

## Shape of the script

```mermaid
flowchart TD
    A["preflight<br>check_gum + disclaimer"] --> B["detect distro<br>/etc/os-release"]
    B --> C{"detected?"}
    C -->|no| D["manual distro menu"]
    C -->|yes| E["source installer/steps/&lt;distro&gt;.sh"]
    D --> E
    E --> F["_sudo_auth<br>elevation bootstrap"]
    F --> G["source library.sh → pkgmanager.sh"]
    G --> H["timezone · yay · graphics · extra repos"]
    H --> I["core package loop<br>hypr/packages/*.sh"]
    I --> J["awww · hyprland-src · srcapps"]
    J --> K["pywal16 · icons · wallpaper"]
    K --> L["dotfile symlinks<br>configs/* → ~/.config"]
    L --> M["zsh · standalone · hyprtk-bar-qt · hyprtk-usb"]
    M --> N["root config · sudoers"]
    N --> O["completion + failure report"]
```

---

## Guards and logging

- **Install path guard** — refuses to run if `$SCRIPT_DIR` contains spaces or
  shell metacharacters, because the spinner runs commands through `bash -c`
  where a space would be re-parsed as code (`1-install.sh:23`).
- **PATH fixup** — prepends `~/.local/bin` and appends `/usr/local/bin` so bare
  `wal`/`hyprtk-bar-qt` resolve on openSUSE and minimal installs (`1-install.sh:35`).
- **Install log** — every phase writes to `$SCRIPT_DIR/install.log` via `log()`
  (`1-install.sh:46`).
- **Failure accounting** — `HYPRTK_FAILED` collects the titles of steps that
  exited non-zero, so the final screen reports the truth instead of printing
  `OK` for a failure (`1-install.sh:47`, `1-install.sh:1062`).

---

## Gum preflight

The bundled `gum` is a glibc ELF. On musl (Alpine) the file exists and is
executable but cannot run — so `check_gum` **executes** each candidate
(`gum --version`) before trusting it, and falls back to installing gum through
the package manager (`1-install.sh:72`).

---

## TUI helpers

| Helper | Role | Source |
| --- | --- | --- |
| `_box` | Double-border `gum style` panel (purple border) | `1-install.sh:101` |
| `_step` | Clear screen + titled box + log | `1-install.sh:111` |
| `_ok` / `_warn` / `_fail` | Cyan ✓ / yellow ! / red ✗ status lines | `1-install.sh:118` |
| `die` | `_fail` + `FATAL` log + `exit 1` | `1-install.sh:133` |
| `_spin` | Runs a command under `gum spin`, logs, records failures | `1-install.sh:197` |
| `_run` | Same as `_spin` but without the spinner | `1-install.sh:233` |
| `_script_packages` | Prints a package script's list for the spinner subtitle | `1-install.sh:168` |
| `_fit_detail` | Truncates that subtitle to the terminal width | `1-install.sh:152` |

### The spinner and its detail line

`_spin "Installing $pkg..." "bash $pkg_script" "$LOG_FILE" "$pkg_detail"`
(`1-install.sh:688`) shows the packages about to be installed under the spinner.
`_script_packages` gets them two ways:

- **New-style scripts** print their `PKGS`/`AUR` arrays when run with `--list`
  (they are marked with a `hyprtk-pkglist` comment and source `pkgmanager.sh` —
  see `hypr/packages/hyprland.sh:136`).
- **Older scripts** are parsed for `pacman -S` / `yay -S` argument lists
  (`1-install.sh:175`).

A wrapped spinner title breaks gum's cursor accounting, so the detail line is
trimmed to fit one terminal line (`1-install.sh:139`).

```mermaid
sequenceDiagram
    autonumber
    participant I as 1-install.sh
    participant G as gum spin
    participant S as hypr/packages/x.sh
    I->>I: _script_packages(x.sh) → "pkg1 pkg2 …"
    I->>G: gum spin -- bash -c "x.sh >> install.log"
    G->>S: run step
    S-->>G: exit code
    alt non-zero
        I->>I: HYPRTK_FAILED+=("Installing x...")
    end
```

---

## Elevation bootstrap

Package steps run **inside** `gum spin`, which hides the terminal and would bury
a native password prompt — the install would just look like it hung. So
`_sudo_auth` authenticates once, visibly, before any spinner starts
(`1-install.sh:377`).

Three elevation models are handled (`1-install.sh:299`):

| System | Mechanism |
| --- | --- |
| **Classic sudo** | `sudo -v`, then a background `sudo -n true` keepalive every 50s so a long build can't expire the timestamp (`1-install.sh:384`) |
| **openSUSE run0/polkit** | run0 keeps no reusable timestamp and refuses non-interactive callers. The installer writes a temporary `polkit._run0_nopasswd` rule for this user, then removes it on exit. run0 also needs a real PTY, so `HYPRTK_PTY_WRAP=1` makes `_spin`/`_run` run steps through `script` (`1-install.sh:304`) |
| **doas-only (Alpine)** | `pkgmanager.sh` defines a `sudo`→`doas` shim; the installer installs a lexically-last `/etc/doas.d/99-hyprtk-install.conf` nopass drop-in, removed on exit (`1-install.sh:342`) |

A `trap _cleanup_keepalive EXIT` removes the temporary polkit/doas rules and
kills the keepalive no matter how the script exits (`1-install.sh:288`).

---

## Distro detection and hooks

`_detect_distro` (`1-install.sh:411`) reads `ID`, `NAME`, `VERSION_ID`,
`PRETTY_NAME` and `ID_LIKE` from `/etc/os-release`, mapping the 11 Arch-based
distros to their own keys and everything else to a generic family
(`1-install.sh:434`, `1-install.sh:450`). `_distro_family`
(`1-install.sh:481`) maps the key to a package-manager family.

Arch-based distros have **per-distro hooks** in `installer/steps/<distro>.sh`.
The script sources the file and exports these optional functions so spinner
subshells can call them (`1-install.sh:598`):

| Hook | Purpose |
| --- | --- |
| `pre_install` | Distro-specific cleanup before packages |
| `install_os_release` | Install `/usr/lib/os-release-<distro>` branding |
| `install_boot` | Boot splash (e.g. `mkinitcpio -P` — `installer/steps/arch.sh:5`) |
| `pre_hypr_symlink` | Run before linking `~/.config/hypr` |
| `wal_init` | Distro-specific pywal initialisation |
| `grub_wallpaper` / `grudupdater` | GRUB theming/update |
| `setup_sudoers` | Distro-specific sudoers |

Non-Arch families have no hook file and fall through to generic behaviour.

---

## Core package loop

```bash
for pkg in hyprland xfce4 filetools webtools printers network media \
           terminaltools systemtools system sddm-check sddmgrub matuwall 3dprinting; do
    pkg_script="$SCRIPT_DIR/hypr/packages/$pkg.sh"
    pkg_detail="$(_fit_detail "$(_script_packages "$pkg_script")")"
    _spin "Installing $pkg..." "bash $pkg_script" "$LOG_FILE" "$pkg_detail"
    _ok "$pkg installed"
done
```

Three steps run **outside** the spinner because they prompt the user:
`hyprviz`, `wallpapers` and `fonts` (`1-install.sh:692`, `1-install.sh:697`,
`1-install.sh:702`).

---

## Completion

The final screen prints the install log path and the three manual next steps
(edit `input.lua`, edit `monitors.lua`, reboot), then lists any failed steps with
a pointer to the log (`1-install.sh:1078`).

---

## See also

- **[Package-Manager Abstraction](Package-Manager-Abstraction)** — `pkgmanager.sh`
- **[Architecture](Architecture)** — where the installer sits in the whole suite
- **[Source Builds](Source-Builds)** — the non-package steps the installer calls
