<h1 align="center"><img alt="niri" src="https://github.com/user-attachments/assets/07d05cd0-d5dc-4a28-9a35-51bae8f119a0"></h1>
<p align="center"><strong>niri-void</strong> — A scrollable-tiling Wayland compositor adapted for <strong>Void Linux</strong> and <strong>runit</strong>.</p>
<p align="center">
    <a href="https://matrix.to/#/#niri:matrix.org"><img alt="Matrix" src="https://img.shields.io/badge/matrix-%23niri-blue?logo=matrix"></a>
    <a href="https://github.com/niri-wm/niri/blob/main/LICENSE"><img alt="GitHub License" src="https://img.shields.io/github/license/niri-wm/niri"></a>
    <a href="https://github.com/niri-wm/niri/releases"><img alt="GitHub Release" src="https://img.shields.io/github/v/release/niri-wm/niri?logo=github"></a>
</p>

<p align="center">
    <a href="#void-linux-installation">Void Installation</a> | <a href="https://github.io">Getting Started</a> | <a href="https://github.io">Configuration</a> | <a href="https://github.com">Setup&nbsp;Showcase</a>
</p>

## What's Different in `niri-void`

This fork of [niri-wm/niri](https://github.com) (`v26.04`) removes `systemd` dependencies and adds native integration for **Void Linux** and **runit**:
- **No `systemd` by default:** The `systemd` feature is disabled, relying instead on `dbus`, `runit`, and `xdp-gnome-screencast`.
- **Native `runit` environment export:** Exports session variables (`WAYLAND_DISPLAY`, `DISPLAY`, `NIRI_SOCKET`, etc.) into `$XDG_RUNTIME_DIR/niri-env/` for user services via `chpst -e`.
- **Runit-aware `niri-session`:** Manages user-level `runsvdir` trees, D-Bus activation environments, and service cleanup on exit.
- **XBPS template:** Includes a ready-to-use template in `void/template`.

## Void Linux Installation

1. **System Prerequisites:** Install and enable `dbus` and a seat manager (`seatd` or `elogind`). Enable NVIDIA DRM KMS if necessary.
2. **Building the `.xbps` Package:** Clone `void-packages`, copy `void/template`, build with `xbps-src`, and install.
3. **Background Utilities via User `runit`:** Place user services in `~/.local/service/` and load environment variables using `chpst -e "$XDG_RUNTIME_DIR/niri-env"`.

## Core Features & Architecture

- **Scrollable Tiling:** Windows arrange in columns on an infinite rightward strip without resizing existing windows; monitors maintain independent window strips and dynamic vertical workspaces.
- **Key Capabilities:** Dynamic GNOME-style workspaces, an overview zoom-out mode, built-in screenshot UI, `xdg-desktop-portal-gnome` screencasting with privacy blockouts, touchpad/mouse gestures, tabbed window grouping, custom gradient borders, background blur, animations, live-reloading config, and screen reader support.
- **Media & Talks:** Documentation includes upstream developer talks, interviews, and LWN deep-dives available via the original repository links.
- **Status & Compatibility:** Stable for daily use with multi-monitor support, fractional scaling, NVIDIA compatibility, floating windows (since 25.01), input device mapping, and Xwayland integration via `xwayland-satellite`.

For full upstream documentation, media links, contribution guidelines, and community channels (Matrix/Discord), please refer to the complete README structure in the referenced repository.
