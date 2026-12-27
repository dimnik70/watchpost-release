# Watchpost

[Русский](README.ru.md) · [watchpost.app](https://watchpost.app/) · [Documentation](https://docs.watchpost.app/) · [Releases](https://github.com/dimnik70/watchpost-release/releases)

A dedicated workspace for professionals who install and maintain video surveillance systems: every CCTV site in one app - setup, monitoring, and configuration sharing.

![Watchpost on macOS: multi-brand 14-camera live grid](screenshots/en/grid-demo.webp)

> **This repository distributes Watchpost releases only** and contains no application source code.
> **Public beta / alpha:** features evolve quickly and you may encounter bugs. Public downloads on the site will open next; meanwhile early access is available on request.

## Screenshots

| Windows (WinUI 3) | Linux (GTK4 / libadwaita) |
| --- | --- |
| ![Watchpost on Windows](screenshots/en/windows-camera.webp) | ![Watchpost on Linux](screenshots/en/linux-camera.webp) |
| **Unified Archive Timeline** | **Watchpost Station Archive** |
| ![Archive timeline and MP4 export](screenshots/en/archive-demo.webp) | ![Local 24/7 recording from Station](screenshots/en/station-archive.webp) |

<p align="center">
  <img src="screenshots/en/ios-camera-ptz.webp" alt="Watchpost on iPhone with PTZ controls" width="240" />
  &nbsp;&nbsp;&nbsp;
  <img src="screenshots/en/android-camera.webp" alt="Watchpost on Android with camera sets" width="240" />
</p>

## Built for all 5 platforms

Native interfaces and hardware decoding on every device - no browser wrappers:

- **macOS** (SwiftUI, VideoToolbox)
- **Windows** (WinUI 3)
- **Linux** (GTK4 / libadwaita, Flatpak)
- **iPhone & iPad** (SwiftUI)
- **Android** (Jetpack Compose)

Plus two optional Linux server components: **Watchpost Station** and **Watchpost Hub**.

## Supported brands and protocols

| Brand / Protocol | Connection | Status |
| --- | --- | --- |
| **Hikvision** | `ISAPI` · `HiWatch` · `Hik-Connect` | Supported |
| **Dahua** | Live view & archive | Partial |
| **Xiongmai** | `DVRIP` · `Cloud ID` | Supported |
| **ONVIF** | `Profile S` | Supported |
| **Tuya** | `Smart Life` · `Cloud` | In development |

Feature sets vary by device, protocol, and platform. See the [compatibility matrix](https://docs.watchpost.app/devices/) in the docs.

## Installer tools & workspace

- **Unified registry & profiles:** cameras, NVR/DVR recorders, routers, switches, wireless bridges, and UPS units organized per client or site. Separate profiles are available even on Free.
- **Fast onboarding:** paste an IP plan from Excel, Numbers, or CSV; scan the local network (including remotely through a Station); add devices by IP, QR code, vendor cloud, or encrypted `.watchpost` file.
- **Maps & floor plans:** place cameras on geographic maps and floor plans and launch live video right from the pin.
- **Archive & settings:** unified day timeline with motion markers and MP4 export; native settings forms with before/after diff, automatic block backup, and configuration snapshots.
- **Site handoff:** generate a clean PDF site passport and share encrypted site configurations with teammates or clients via built-in exchange or `.watchpost` packages.

## Remote access without vendor cloud lock-in

Choose the architecture that fits the site:

- **Watchpost Station (Linux, Pro):** runs on an on-site mini-PC or headless server (Intel N100 or Raspberry Pi 5 with USB SSD). Combines an outbound E2EE gateway (works behind CGNAT/LTE with no public IP or port forwarding), media server, and 24/7 local recording to SSD. Pair via QR code or SSH with view/operator/admin roles.
- **Watchpost Hub (your own VPS):** personal WireGuard / ZeroTier relay installed directly from the app over SSH, with automated router setup for MikroTik (RouterOS 7), OpenWrt, and Keenetic.

## Editions

- **Free** - free forever, no sign-in required: live view (including remote view via shared access), accept configurations, PTZ, device settings, maps, and profiles.
- **Home** - unified archive timeline and MP4 export.
- **Pro** - installer tools (Excel/CSV import, PDF report, config exchange, snapshots), self-hosted Hub SSH install & router automation, and Watchpost Station (Linux). **30-day free trial available.**
- **Business** - for organizations and teams.

One-time purchase per edition with the first year of *Updates & Services* included; purchased features keep working forever. Pricing is being finalized during public beta - see [watchpost.app/#pricing](https://watchpost.app/#pricing).

## Download and install

Open [Releases](https://github.com/dimnik70/watchpost-release/releases) and select a release for your platform. Alpha/beta builds are marked as **pre-release**; open the release notes for files, checksums, and requirements.

| Platform | Minimum system version | Package / Distribution |
| --- | --- | --- |
| **macOS** | macOS 14 or later (Apple Silicon & Intel) | `.dmg` (direct download) |
| **Windows** | Windows 10 or later (x64) | `.exe` (direct download) |
| **Linux** | Flatpak (`x86_64` / `aarch64`, GTK4 / libadwaita) | [OSTree Flatpak repo](https://repo.watchpost.app/flatpak/watchpost.flatpakref) (auto-updates) |
| **iPhone & iPad** | iOS 17 or iPadOS 17 or later | TestFlight / App Store (on request during beta) |
| **Android** | Android 8 or later | `.apk` (direct download) |
| **Watchpost Station** | Linux `amd64` / `arm64` · `systemd` (4 GB+ RAM, USB SSD) | [APT repo](https://repo.watchpost.app/apt/) (`.deb`), `.tar.gz`, signed `manifest.wpsm`, or SSH |
| **Watchpost Hub** | Linux VPS `amd64` / `arm64` · `systemd` · public IP | Binary, signed `manifest.wphm`, or install via app SSH |

### Linux (Flatpak with automatic updates)

```sh
flatpak install --user https://repo.watchpost.app/flatpak/watchpost.flatpakref
```

Updates arrive through `flatpak update` (or GNOME Software / KDE Discover).

### Watchpost Station (Debian / Ubuntu APT repository)

```sh
sudo curl -fsSL https://repo.watchpost.app/apt/watchpost-release.gpg -o /etc/apt/keyrings/watchpost.gpg
echo "deb [signed-by=/etc/apt/keyrings/watchpost.gpg] https://repo.watchpost.app/apt stable main" | sudo tee /etc/apt/sources.list.d/watchpost.list
sudo apt update && sudo apt install watchpost-station
```

See the [download page](https://watchpost.app/download/) and [documentation](https://docs.watchpost.app/) for setup instructions.

## Verify a download

Download files only from this official repository, [repo.watchpost.app](https://repo.watchpost.app/flatpak/), or [watchpost.app](https://watchpost.app/). Verify SHA-256 checksums published with each release before installing. The Linux Flatpak and APT repositories are GPG-signed (`E624CF7B6089D214`, public key at [watchpost-release.gpg](https://repo.watchpost.app/flatpak/watchpost-release.gpg)). Both server manifests (`manifest.wpsm` and `manifest.wphm`) are cryptographically signed and verified together with SHA-256 prior to unpacking.

## Feedback and support

- **Telegram:** [@dimnik](https://t.me/dimnik) (fastest way to discuss a pilot, beta access, or bug)
- **Bug reports & feature requests:** [GitHub Issues](https://github.com/dimnik70/watchpost-release/issues)
- **Questions & ideas:** [GitHub Discussions](https://github.com/dimnik70/watchpost-release/discussions)
- **Support page:** [watchpost.app/support/](https://watchpost.app/support/)

When reporting an issue, include your platform, OS version, Watchpost version, device brand/model/protocol, and steps to reproduce. Remove camera passwords and private data from reports and logs.

## License and terms

Watchpost is proprietary software owned by Dmitrii Nikolaev. This repository does not contain the application source code. All rights are reserved. See also the [Offer & EULA](https://watchpost.app/offer/).

You may install and use Watchpost for personal and commercial purposes under the terms of your license. You may charge clients for installing, configuring, and supporting Watchpost. Organizations may keep an unmodified official installer in internal storage and deploy it to their own devices. Installers may also provide an unmodified official installer to a client for installation.

Without permission from the copyright holder, you may not redistribute Watchpost, publish its builds on public mirrors or third-party platforms, include it in another product, or distribute it under another brand. Sharing a link to an official release is welcome.

You may not modify Watchpost, reverse engineer, decompile, or disassemble it, attempt to obtain its source code, or bypass licensing or other protections, except where such restrictions are prohibited by applicable law or overridden by the licenses of included third-party components.

Good-faith security research is welcome within these limits. Please report vulnerabilities privately through [GitHub Security Advisories](https://github.com/dimnik70/watchpost-release/security/advisories), rather than in public issues, and allow time for investigation and a fix before disclosure. Private vulnerability reporting must be enabled for this repository before this channel is available.

Third-party components may be subject to their own licenses.
