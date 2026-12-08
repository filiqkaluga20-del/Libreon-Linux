# Libreon

![Base](https://img.shields.io/badge/Base-Debian%2013-A81D33?style=flat-square&logo=debian&logoColor=white)
![Version](https://img.shields.io/badge/Version-1.1-52E0A1?style=flat-square)
![Arch](https://img.shields.io/badge/Arch-amd64-blue?style=flat-square)

**Libreon** is a clean, minimalist Linux distribution based on **Debian 13 (Trixie)**, featuring a customized **Calamares** installer, an out-of-the-box multi-desktop selector, and lightweight post-install tooling.

## Key Features
- **Multi-DE Installer & Extras:** Choose your preferred Desktop Environment, Window Manager, or **Minimal / No DE (TTY only)** during installation, plus optional checkboxes for **Flatpak + Flathub**, **Gaming & Vulkan Tools**, **Source Build Tools**, and **UFW Firewall**.
- **Clean Aesthetic:** Persistent Libreon branding across updates, custom GRUB and Plymouth boot themes, customized `fastfetch`, and distraction-free login screens (LightDM / SDDM).
- **Minimalist & Snappy:** Preconfigured **ZRAM** (`zstd`) by default, `libreon-setup` post-install TUI, and automatic purging of unused live-session packages (like GNOME/GDM) when installing lighter environments.
- **VM-Ready:** Includes `spice-vdagent` out of the box for KVM/QEMU clipboard sharing and display auto-resizing.

## Supported Environments
- **Desktop Environments:** GNOME, KDE Plasma, XFCE, Cinnamon, MATE, Budgie, LXQt, and more!
- **Window Managers:** i3, Sway, and more!
- **Bare-bones:** Minimal / No DE (TTY only).

## Download
Grab the latest ISO image (`libreon-1.1.iso`) and `SHA256SUMS.txt` from the **[Releases](https://github.com/filiqkaluga20-del/Libreon-Linux/releases)** page.

Verify the checksum before flashing:
```bash
sha256sum -c SHA256SUMS.txt
```
