# Source Builds

Not every app the desktop needs is packaged on every distribution. When no
native package exists, the installer builds it from source instead of failing the
install. Three scripts do this, and all share the same contract:

- **Idempotent** — they skip when the app is already present.
- **Non-fatal** — a failed build warns and the rest of the install continues.
- **Dry-runnable** — `HYPRTK_DRYRUN=1` prints the plan without building.

They run in the core install sequence at `1-install.sh:710` (awww),
`1-install.sh:721` (Hyprland) and `1-install.sh:727` (srcapps).

```mermaid
flowchart TD
    A["native package exists?"] -->|yes| B["hypr/packages/*.sh<br>pkg_install"]
    A -->|no| C{"which app?"}
    C -->|wallpaper daemon| D["awww-install.sh"]
    C -->|Hyprland ≥ 0.55| E["hyprland-src-install.sh"]
    C -->|gtk4-layer-shell, swappy,<br>nwg-look, starship, …| F["srcapps-install.sh"]
    D --> G["/usr/local/bin"]
    E --> H["/usr"]
    F --> I["/usr/local/bin (or /usr)"]
```

---

## awww — the wallpaper daemon

`installer/scripts/awww-install.sh` acquires **awww** (the renamed `swww`)
without the AUR, via an acquisition ladder (`installer/scripts/awww-install.sh:1`):

| Step | Condition | Action |
| --- | --- | --- |
| 1 | Already present | nothing to do |
| 2 | Native repo package | Void/Alpine ship `swww`; install it and add `awww`/`awww-daemon` symlinks in `/usr/local/bin` |
| 3 | Source build | Debian/Ubuntu, Fedora/RHEL, openSUSE (and any family with no package): install per-family build deps, ensure a cargo meeting the MSRV, clone pinned **`LGFae/awww v0.12.1`** and `cargo build --release --locked` |
| 4 | No route | warn + print manual steps (never fatal) |

Upstream's MSRV is **Rust 1.89.0 / edition 2024**, newer than every LTS release's
packaged `rustc`, so when the system cargo is missing or too old the script
bootstraps Rust with **rustup** (`--profile minimal`) into `~/.cargo`
(`PORTABILITY.md:256`). Arch is deliberately skipped here — it gets awww from the
AUR in `hypr/packages/hyprland.sh`.

> The source build needs network + a Rust toolchain and can take a few minutes;
> it is usually the slowest step of a non-Arch install (`PORTABILITY.md:265`).

---

## Hyprland ≥ 0.55

`installer/scripts/hyprland-src-install.sh` builds the pinned upstream release
where the distro is too old for the Lua config
(`installer/scripts/hyprland-src-install.sh:1`):

1. If the installed Hyprland is already ≥ 0.55, do nothing.
2. Install the build deps.
3. Ensure **wayland-protocols ≥ 1.49** (Alpine 3.24 ships 1.48).
4. Ensure **hyprutils ≥ 0.14.0** (0.56.x needs it; Alpine has 0.13.1).
5. Clone pinned **`v0.56.2`**, apply the one source fix musl/Alpine needs
   (`std::ranges::starts_with` is not implemented in Alpine's libstdc++), then
   `cmake` + `ninja` + install into `/usr`.

### Alpine
Alpine ships 0.54.3 on both 3.24 and edge, so the build is required. It also
needs Lua **5.5** (`lua5.5-dev`), `glslang-dev`, `spirv-tools-dev`, `libei-dev`
and `readline-dev`. Expect a few minutes; a reboot is required to start the new
session (`PORTABILITY.md:170`).

### Void
Void packages **neither Hyprland nor any of its libraries**, so the script builds
the pinned `v0.56.2` **and the whole hyprwm library chain** into `/usr`, at the
exact revisions Hyprland's `flake.lock` pins so the ABI matches. Build order:
`hyprland-protocols`, `hyprutils`, `hyprlang`, `hyprcursor`, `hyprgraphics`,
`hyprwire`, `aquamarine` (`PORTABILITY.md:188`). This step runs **before**
`srcapps-install.sh` so `hyprsunset`/`hyprpicker` link the same chain.

Void's toolchain is GCC 14.2, whose libstdc++ predates several C++23/26 features
the 0.56 stack uses, so the build patches them:

- `std::vector::append_range` / `insert_range` → local helper
- `std::ranges::starts_with` → patched inline
- `std::string + std::string_view` (C++26 P2591) → supplied by
  `installer/scripts/hyprtk-gcc14-compat.hpp`, force-included via
  `-DCMAKE_CXX_FLAGS`
- `#embed` (C++26) → re-emitted as a raw string literal

All are no-ops on GCC 15+ (`PORTABILITY.md:200`).

---

## srcapps — apps missing from archives

`installer/scripts/srcapps-install.sh` complements the native packages: where a
distro has no archive package, it builds the app from source (or, for starship,
runs the pinned upstream binary installer)
(`installer/scripts/srcapps-install.sh:1`):

| App | Build | Why |
| --- | --- | --- |
| **gtk4-layer-shell** | meson, `v1.3.0` | matuwall's `LD_PRELOAD`; missing on noble/Mint/bookworm |
| **swappy** | meson, `v1.8.0` | `grim.sh` screenshot editor; missing on noble/bookworm/Alpine |
| **nwg-look** | `go build`, `v1.1.1` | GTK settings tool; missing on Ubuntu/Debian/Alpine |
| **starship** | upstream installer, `v1.26.0` | shell prompt; missing on noble/bookworm/Fedora/Alpine |
| **cliphist** | `go` | clipboard history; missing on some releases |
| **eza** | `cargo` | `ls` replacement (Debian 12) |
| **ipp-usb** | `go` | driverless USB printing |
| **hyprpicker** | cmake | colour picker (Alpine) |
| **hyprsunset** | cmake | gamma/brightness (Void) |
| **wob** | meson, `0.15.1` | volume/brightness overlay (Void) |

Each step is guarded by a `have <cmd>` check and counted into `FAILED` so the
installer reports a truthful result (`installer/scripts/srcapps-install.sh:400`).
Build deps are defined per family (apt/dnf/zypper/xbps/apk)
(`installer/scripts/srcapps-install.sh:47`). For gtk4-layer-shell it also creates
`/usr/lib/libgtk4-layer-shell.so` pointing at the real library, because the
dotfiles' matuwall launch hard-codes that Arch path.

Verified with real builds in containers: **Linux Mint 22.3**, **Alpine** and
**Fedora** all install all four original apps (`PORTABILITY.md:443`).

---

## D-Bus session for non-systemd systems

systemd distros get a per-session bus from `pam_systemd`; Void/runit and Alpine/OpenRC
start none at all, which broke GSettings/dconf (hyprcursor's cursor-theme lookup
→ compositor deadlock), `xdg-desktop-portal` and notifications. The installer
ships `installer/scripts/hyprtk-session.sh` + a `/usr/local/bin/hyprtk-session`
launcher (wired into the Hyprland session `.desktop` by
`hypr/packages/sddmgrub.sh`). It runs the session under `dbus-run-session`
**only when `DBUS_SESSION_BUS_ADDRESS` is unset**, so it is a no-op on systemd,
and the wrap step is gated to the non-systemd families (`apk`/`xbps`).

---

## Verification (T3)

The source builds are validated by actually building them:

- `awww 0.12.1` builds on Ubuntu 24.04, Fedora and openSUSE Tumbleweed. **Debian
  12 cannot** — it ships libwayland 1.21 and awww needs ≥ 1.22; the script
  detects this and fails fast with a clear message (`PORTABILITY.md:450`).
- Void: Hyprland 0.56.2 + `hyprctl` build and run (`CHANGELOG` v1.0.0).

---

## See also

- **[Supported Distributions](Supported-Distributions)** — the availability matrix
- **[Package-Manager Abstraction](Package-Manager-Abstraction)** — the native-package path
- **[Troubleshooting](Troubleshooting)** — the verification harnesses
