# Architecture

This page is the principal-level view: what the pieces are, how they fit, and the
design decisions that make one repo install a full desktop on any Linux
distribution. For the *why* behind individual mechanisms, follow the links into
[Installer Internals](Installer-Internals) and
[Package-Manager Abstraction](Package-Manager-Abstraction).

---

## The suite

hyprtk is one desktop kept in twelve repositories; this one is the
orchestrator.

| Project | Role | Relationship |
| --- | --- | --- |
| **[dotfiles](https://github.com/hyprtk/dotfiles)** (this repo) | The installer + Hyprland config + per-app configs | The orchestrator |
| **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt)** | Qt6/QML (Quickshell) bar: launcher, quick settings, tray, notifications, desktop widgets | **Vendored** into `installer/hyprtk-bar-qt/` (it also vendors the file manager and terminal) |
| **[hyprtk-file-manager](https://github.com/hyprtk/hyprtk-file-manager)** · **[hyprtk-term](https://github.com/hyprtk/hyprtk-term)** | File manager (`Super+F`) and terminal (`Super+Return`) | **Vendored** into `installer/hyprtk-file-manager/` and `installer/hyprtk-term/` |
| **[hyprtk-usb](hyprtk-usb)** | Write a hyprtk ISO to a USB stick | **Vendored** into `installer/standalone/` + `installer/hyprtk-usb/` |

The rest of the suite — editor, calculator, screenshot, recorder, system manager,
config manager and the ISO creator — is installed by `1-install.sh` from the
vendored copies in `installer/`. The GTK3 `hyprtk-bar` is retired and archived;
`hyprtk-bar-qt` replaced it in v1.5.0.

```mermaid
graph TD
    subgraph "~/hyprtk (git clone of dotfiles)"
        I["1-install.sh"]
        INS["installer/<br>scripts · steps · verify"]
        HYPR["hypr/<br>Lua config + packages/*.sh"]
        CFG["configs/<br>per-app configs"]
        AST["assets/<br>fonts · icons · themes · wallpapers"]
    end
    I --> INS
    I --> HYPR
    I --> CFG
    I --> AST
    BAR["hyprtk-bar-qt<br>(vendored)"] --> I
    USB["hyprtk-usb<br>(vendored)"] --> I
    HYPR -. "symlink" .-> HOME["~/.config/hypr"]
    CFG -. "symlink" .-> HOME2["~/.config/*"]
    AST -. "symlink" .-> HOME3["~/.local/share/icons · themes"]
```

---

## Repository layout

| Path | What lives there |
| --- | --- |
| `1-install.sh` | The single entry point (gum TUI) — see [Installer Internals](Installer-Internals) |
| `installer/scripts/` | Portability layer (`pkgmanager.sh`, `library.sh`), source builds, misc helpers |
| `installer/steps/` | Per-distro hooks for the 11 Arch-based distros (`arch.sh`, `garuda.sh`, …) |
| `installer/standalone/` | Vendored single-file binaries (`gum`, `hyprtk-usb`, `oh-my-posh`, `papirus-folders`, …) symlinked to `~/.local/bin` |
| `installer/hyprtk-bar-qt/` | Vendored [hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt) shell + `install.sh` |
| `installer/hyprtk-file-manager/`, `installer/hyprtk-term/` | Vendored file manager and terminal |
| `installer/hyprtk-{editor,calc,shot,rec,system-manager}/` | Vendored suite apps installed by `1-install.sh` |
| `installer/hyprtk-usb/` | Vendored [hyprtk-usb](hyprtk-usb) package + GUI `install.sh` |
| `installer/os-release/` | Per-distro `os-release-*` branding files |
| `installer/scripts/verify/` | T1/T2/T3 test harnesses (gitignored) |
| `hypr/` | Hyprland **Lua** config modules + `packages/*.sh` (native package lists) + `scripts/` |
| `configs/` | Per-app configs (alacritty, nvim, gtk, swaylock, …) symlinked into `~/.config` |
| `configs/wal/templates/` | pywal16 templates — see [Theming and pywal16](Theming-and-pywal16) |
| `distro/` | Per-distro READMEs and `.zshrc` overlays |
| `assets/` | Fonts, Papirus icons, GTK themes, wallpapers, boot splash, screenshots |
| `PORTABILITY.md` | The cross-distro reference (matrix, gotchas, verification) |
| `MANUAL-GAPS.md` | The seven packages that need manual install |

---

## Design principles

### 1. One entry point, one package API
`1-install.sh` never calls a package manager directly. Everything goes through
`installer/scripts/pkgmanager.sh`, which detects the host manager and exposes
`pkg_install` / `pkg_remove` / `pkg_is_installed` / `aur_install`
(`installer/scripts/pkgmanager.sh:19`). Adding a family means adding a `case`
branch, not editing every script. See
[Package-Manager Abstraction](Package-Manager-Abstraction).

### 2. Explicit per-family package lists
Each `hypr/packages/*.sh` carries the complete native name list for every family
it supports — no name-guessing fallback (`PORTABILITY.md:30`). A missing package
is isolated by `pkg_install` rather than aborting a transaction.

### 3. Non-fatal, idempotent source builds
Where no package exists, a source-build script fills the gap: skip if present,
warn (never die) on failure, and honour `HYPRTK_DRYRUN=1`
(`installer/scripts/srcapps-install.sh:1`). See [Source Builds](Source-Builds).

### 4. Symlink deployment
Configs are symlinked from the clone into `~/.config`, not copied, so `git pull`
updates the live desktop and edits are two-way
(`installer/scripts/library.sh:62`). Two files point at their **pywal-rendered**
counterpart when present (`1-install.sh:923`, `1-install.sh:941`).

### 5. Truthful reporting
Failed steps are recorded in `HYPRTK_FAILED` and re-listed at the end instead of
printing `OK` for a failure (`1-install.sh:47`).

---

## The install pipeline

```mermaid
flowchart TD
    A["1-install.sh"] --> B["pkgmanager.sh<br>detect + wrappers"]
    B --> C["hypr/packages/*.sh<br>native packages"]
    B --> D["distro hooks<br>installer/steps/*.sh"]
    A --> E["source builds<br>awww · hyprland · srcapps"]
    A --> F["pywal16<br>(bundled in bar)"]
    A --> G["configs/* → ~/.config<br>(symlinks)"]
    A --> H["hyprtk-bar-qt · hyprtk-usb<br>(vendored installers)"]
```

A full phase-by-phase walkthrough is in **[Installation](Installation)**.

---

## Where to go deep

| If you want to… | Read |
| --- | --- |
| Understand the entry script | [Installer Internals](Installer-Internals) |
| Add or fix a package | [Package-Manager Abstraction](Package-Manager-Abstraction) |
| Support a new distro | [Supported Distributions](Supported-Distributions) + `installer/steps/` |
| Understand what gets built from source | [Source Builds](Source-Builds) |
| Change the look | [Theming and pywal16](Theming-and-pywal16) |
| Change keybinds | [Keybindings](Keybindings) |
| Work on the bar | [hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt) |

---

## See also

- **[Installation](Installation)** — the practical path
- **[Supported Distributions](Supported-Distributions)** — the matrix and gotchas
- **[Troubleshooting](Troubleshooting)** — verification harnesses
- **[hyprtk-bar-qt wiki ↗](https://github.com/hyprtk/hyprtk-bar-qt/wiki)** — the vendored bar's own docs
