<h1 align="center"><img alt="niri" src="https://github.com/user-attachments/assets/07d05cd0-d5dc-4a28-9a35-51bae8f119a0"></h1>
<p align="center"><strong>niri-void</strong> — A scrollable-tiling Wayland compositor adapted for <strong>Void Linux</strong> and <strong>runit</strong>.</p>
<p align="center">
    <a href="https://matrix.to/#/#niri:matrix.org"><img alt="Matrix" src="https://img.shields.io/badge/matrix-%23niri-blue?logo=matrix"></a>
    <a href="https://github.com"><img alt="GitHub License" src="https://shields.io"></a>
    <a href="https://github.com/niri-wm/niri/releases"><img alt="Upstream Release" src="https://shields.io"></a>
</p>

<p align="center">
    <a href="#void-linux-installation">Void Installation</a> | <a href="https://niri-wm.github.io/niri/Getting-Started.html">Getting Started</a> | <a href="https://niri-wm.github.io/niri/Configuration%3A-Introduction.html">Configuration</a> | <a href="https://github.com/niri-wm/niri/discussions/325">Setup&nbsp;Showcase</a>
</p>

<img width="1280" height="720" alt="niri with a few windows open" src="https://github.com/user-attachments/assets/dea5909e-1859-4aaa-9d88-d37f9663e00b" />

## What's Different in `niri-void`

This fork of [niri-wm/niri](https://github.com/niri-wm/niri) (based on `v26.04`) removes `systemd` dependencies and adds first-class integration for **Void Linux** and **runit**:

- **No `systemd` by default:** `systemd` feature is disabled in `Cargo.toml`. Default features are `dbus`, `runit`, and `xdp-gnome-screencast` (which includes `xdg-desktop-portal` and `a11y` screen reader support).
- **Native `runit` environment export (`runit` feature):** On `--session` startup, `niri` synchronously writes `WAYLAND_DISPLAY`, `DISPLAY`, `NIRI_SOCKET`, `XDG_CURRENT_DESKTOP`, and `XDG_SESSION_TYPE` into `$XDG_RUNTIME_DIR/niri-env/` so user services can consume them via `chpst -e`.
- **Runit-aware `niri-session`:** Automatically initializes `dbus-run-session` if needed, updates D-Bus activation environment, manages a user-level `runsvdir` tree (`~/.local/service` or `~/.local/share/niri/service`), and cleans up all user services on exit.
- **Ready-to-use `xbps-src` template:** Provided in `void/template`.

## Void Linux Installation

### 1. System Prerequisites
Make sure `dbus` and a seat manager (`seatd` or `elogind`) are installed and enabled:
```bash
sudo xbps-install -S dbus seatd
sudo ln -s /etc/sv/dbus /var/service/
sudo ln -s /etc/sv/seatd /var/service/
sudo usermod -aG _seatd \$USER
```
> **Note for NVIDIA users:** Enable DRM KMS by adding `nvidia_drm.modeset=1 nvidia_drm.fbdev=1` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub` and running `sudo update-grub`.

### 2. Building the `.xbps` Package
Clone `void-packages`, copy `void/template` from this repository, and build:
```bash
git clone https://github.com
cd void-packages
./xbps-src binary-bootstrap

mkdir -p srcpkgs/niri-void
cp /path/to/niri-void/void/template srcpkgs/niri-void/
./xbps-src pkg niri-void
sudo xbps-install --repository=hostdir/binpkgs niri-void
```

### 3. Managing Background Utilities with User `runit`
Place user services in `~/.local/service/` and use `chpst -e` to load Wayland environment variables exported by `niri`:
```bash
mkdir -p ~/.local/service/waybar
cat << 'EOF' > ~/.local/service/waybar/run
#!/bin/sh
exec chpst -e "\$XDG_RUNTIME_DIR/niri-env" waybar 2>&1
EOF
chmod +x ~/.local/service/waybar/run
```
