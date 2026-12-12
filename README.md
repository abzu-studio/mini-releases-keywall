<div align="center">

# keywall

**Depth, or the live Hyprland keybinds.**<br>
The wallpaper of [Agent OS](https://github.com/abzu-studio/agent-os), on its own.

[![Release](https://img.shields.io/github/v/release/abzu-studio/mini-releases-keywall?label=release&color=3341c9&style=flat-square)](https://github.com/abzu-studio/mini-releases-keywall/releases/latest)
[![Signed](https://img.shields.io/badge/builds-signed-3341c9?style=flat-square)](https://github.com/abzu-studio/agent-os/blob/main/docs/supply-chain.md#tool-releases)
[![Rust](https://img.shields.io/badge/rust-LTO-0c1117?style=flat-square)](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/keywall)
[![License: MIT](https://img.shields.io/badge/license-MIT-0c1117?style=flat-square)](LICENSE)

[Install](#install) · [Releases](https://github.com/abzu-studio/mini-releases-keywall/releases) · [Agent OS](https://github.com/abzu-studio/agent-os) · [Issues](https://github.com/abzu-studio/agent-os/issues)

</div>

The Agent OS wallpaper, in two looks:

- **Depth** (the default): the theme's accent as two glows, bright from the
  top right and pooling deep at the bottom left, under the faint hairline grid
  of the Instrument design. Drawn
  from `colors.toml` at the output's exact size, so it fits any resolution and
  aspect, and every theme and light/dark mode gets its own.
- **Keybinds:** every Hyprland keybind, read live from `hyprctl binds`.

![Depth in the dark and light themes](https://github.com/abzu-studio/agent-os/raw/main/docs/media/wallpaper.jpg)

![The keybinds wallpaper](preview.png)

Switch with **Super+Shift+W** (`keywall toggle`), Settings (Theme) or the
companion app's Settings tab. The choice is one word, `depth` or `keys`, in
`~/.config/agent-os/wallpaper`; the running keywall watches that file
(inotify) and redraws when it changes.

- Wayland layer-shell surface on the background layer, software rendered
  into one shared-memory buffer. No GPU context, no image file, no
  wallpaper daemon package.
- Event driven: sleeps in poll(2) on the Wayland socket, Hyprland's event
  socket and an inotify watch on the choice file. On `configreloaded` it
  re-reads the binds and theme, and redraws only if they changed. Zero
  wakeups otherwise.
- Cost at 3440x1440: ~19 MB shared memory for the frame (the same as any
  wallpaper tool holding a full-size image), ~3 MB private, ~60 ms to draw (either look).
- Binds are grouped (Apps, Windows, Workspaces, Media keys) and condensed:
  digit runs become `1 … 0`, arrow sets become `← → ↑ ↓`, keys sharing a
  description share a row. Give every bind a `description` in
  `hyprland.lua` and it shows up here with no other change.
- Colours come from the active theme (`themes/`, Omarchy's colors.toml
  format) and redraw on `scripts/theme`. Layout
  scales with output height and wraps to two lines on narrow screens.
- Draws with the shared renderer in `aoskit::draw`, like every panel.

```sh
cargo build --release -p keywall
keywall --preview out.ppm [2560x1440]   # render the chosen look without Wayland
keywall toggle                           # switch between Depth and the keybinds
```

Started from `hyprland.lua` (`hyprland.start`), and Hyprland's own default
wallpaper and logo are turned off there since this covers them.

## Install

In [Agent OS](https://github.com/abzu-studio/agent-os) it is already there. On its own, on any x86-64 Linux with
a Wayland desktop: download the latest release, check its signature against
the Agent OS release key, and put it on your `PATH`.

```sh
u=https://github.com/abzu-studio/mini-releases-keywall/releases/latest/download
curl -fLO $u/keywall-x86_64.tar.gz -fLO $u/SHA256SUMS -fLO $u/SHA256SUMS.sig
curl -fLo release-signers https://raw.githubusercontent.com/abzu-studio/agent-os/main/.github/release-signers
ssh-keygen -Y verify -f release-signers -I release@agent-os -n file -s SHA256SUMS.sig < SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
tar xf keywall-x86_64.tar.gz && install -Dm755 -t ~/.local/bin keywall/keywall
```

## Source

This repository is a read-only mirror of
[`tools/crates/keywall`](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/keywall), updated on every change
to it. Issues, ideas and pull requests go to [Agent OS](https://github.com/abzu-studio/agent-os).
