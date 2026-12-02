<h1 align="center"><img alt="niri" src="https://github.com/user-attachments/assets/07d05cd0-d5dc-4a28-9a35-51bae8f119a0"></h1>
<p align="center">A scrollable-tiling Wayland compositor adapted for <strong>Void Linux</strong> and <strong>runit</strong>.</p>
<p align="center">
    <a href="https://matrix.to/#/#niri:matrix.org"><img alt="Matrix" src="https://img.shields.io/badge/matrix-%23niri-blue?logo=matrix"></a>
    <a href="https://github.com/niri-wm/niri/blob/main/LICENSE"><img alt="GitHub License" src="https://img.shields.io/github/license/niri-wm/niri"></a>
    <a href="https://github.com/niri-wm/niri/releases"><img alt="GitHub Release" src="https://img.shields.io/github/v/release/niri-wm/niri?logo=github"></a>
</p>

<p align="center">
    <a href="#void-linux-installation">Void Installation</a> | <a href="https://niri-wm.github.io/niri/Getting-Started.html">Getting Started</a> | <a href="https://niri-wm.github.io/niri/Configuration%3A-Introduction.html">Configuration</a> | <a href="https://github.com/niri-wm/niri/discussions/325">Setup&nbsp;Showcase</a>
</p>

## What's Different in `niri-void`

This fork of [niri-wm/niri](https://github.com) (`v26.04`) removes `systemd` dependencies and adds native integration for **Void Linux** and **runit**:
- **No `systemd` by default:** The `systemd` feature is disabled, relying instead on `dbus`, `runit`, and `xdp-gnome-screencast`.
- **Native `runit` environment export:** Exports session variables (`WAYLAND_DISPLAY`, `DISPLAY`, `NIRI_SOCKET`, etc.) into `$XDG_RUNTIME_DIR/niri-env/` for user services via `chpst -e`.
- **Runit-aware `niri-session`:** Manages user-level `runsvdir` trees, D-Bus activation environments, and service cleanup on exit.
- **XBPS template:** Includes a ready-to-use template in `void/template`.

## Core Features & Architecture

- **Scrollable Tiling:** Windows arrange in columns on an infinite rightward strip without resizing existing windows; monitors maintain independent window strips and dynamic vertical workspaces.
- **Key Capabilities:** Dynamic GNOME-style workspaces, an overview zoom-out mode, built-in screenshot UI, `xdg-desktop-portal-gnome` screencasting with privacy blockouts, touchpad/mouse gestures, tabbed window grouping, custom gradient borders, background blur, animations, live-reloading config, and screen reader support.
- **Media & Talks:** Documentation includes upstream developer talks, interviews, and LWN deep-dives available via the original repository links.
- **Status & Compatibility:** Stable for daily use with multi-monitor support, fractional scaling, NVIDIA compatibility, floating windows (since 25.01), input device mapping, and Xwayland integration via `xwayland-satellite`.

For full upstream documentation, media links, contribution guidelines, and community channels (Matrix/Discord), please refer to the complete README structure in the referenced repository.

## Installation

### 1. Install Dependencies & Enable Services

Install build dependencies, portals, PipeWire, and basic Wayland utilities:

```bash
sudo xbps-install -S \
  git pkg-config clang rust cargo \
  wayland-devel libxkbcommon-devel libinput-devel mesa-devel \
  libseat-devel pango-devel cairo-devel pipewire-devel \
  libdisplay-info-devel glib-devel eudev-libudev-devel \
  dbus seatd xdg-desktop-portal xdg-desktop-portal-gtk \
  xdg-desktop-portal-gnome at-spi2-core pipewire wireplumber \
  xwayland-satellite waybar fuzzel alacritty
```

Enable `dbus` and `seatd` services via `runit`, and add your user to the `_seatd` group:

```bash
sudo ln -s /etc/sv/dbus /var/service/
sudo ln -s /etc/sv/seatd /var/service/
sudo usermod -aG _seatd "\$USER"
```

> **NVIDIA Users:** Install the proprietary `nvidia` driver and enable DRM KMS by adding `nvidia_drm.modeset=1 nvidia_drm.fbdev=1` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`, then run `sudo update-grub` and reboot.

### 2. Build and Install

#### Direct Build with Cargo

```bash
git clone https://github.com/dyagyatis/niri-void
cd niri-void

cargo build --release --no-default-features --features dbus,runit,xdp-gnome-screencast

sudo install -Dm755 target/release/niri /usr/local/bin/niri
sudo install -Dm755 resources/niri-session /usr/local/bin/niri-session
sudo install -Dm644 resources/niri.desktop /usr/local/share/wayland-sessions/niri.desktop
sudo install -Dm644 resources/niri-portals.conf /usr/local/share/xdg-desktop-portal/niri-portals.conf
```

#### Build an `.xbps` Package via `xbps-src`

```bash
git clone https://github.com
cd void-packages
./xbps-src binary-bootstrap

mkdir -p srcpkgs/niri-void
cp /path/to/niri-void/void/template srcpkgs/niri-void/

./xbps-src pkg niri-void
sudo xbps-install --repository=hostdir/binpkgs niri-void
```

### 3. User `runit` Services & Launch

To manage background utilities (such as `waybar` or `mako`) with user-level `runit`, create a service directory in `~/.local/service/` and load the session variables exported by `niri` using `chpst -e`:

```bash
mkdir -p ~/.local/service/waybar
cat << 'EOF' > ~/.local/service/waybar/run
#!/bin/sh
exec chpst -e "\$XDG_RUNTIME_DIR/niri-env" waybar 2>&1
EOF
chmod +x ~/.local/service/waybar/run
```

Log out (or reboot if you just joined `_seatd`), then start the session from a TTY or display manager:

```bash
niri-session
```
