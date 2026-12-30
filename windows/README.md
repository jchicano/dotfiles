# Windows

Notes for Windows machines and cross-platform boot tools. Third-party apps are linked, not vendored.

## Boot media

- **[Ventoy](https://github.com/ventoy/Ventoy)** — Open-source bootable USB tool: copy ISO/WIM/IMG/VHD(x)/EFI files onto the stick and pick them from a boot menu (no reformatting per image). Supports Legacy BIOS and UEFI. Site: [ventoy.net](https://www.ventoy.net).

## Cleaners

- **[Mole for Windows](https://mole.fit/windows)** — Native Windows cleaner companion to the open-source Mole toolkit ([tw93/mole](https://github.com/tw93/mole)). Also see the macOS notes.

## Notch / agent companions

- **[Coucou](https://github.com/louis-cfm/coucou)** — Open-source agent companion (also Windows/Linux desktop builds). Primary notes in [`macos/`](../macos/). Site: [louis-cfm.github.io/coucou](https://louis-cfm.github.io/coucou/).

## File converters

- **[Filee](https://github.com/KnifeLemon/Filee)** — Free open-source offline converter (263 formats). Windows: `winget install KnifeLemon.Filee`. Site: [filee.sh](https://filee.sh). Also see macOS notes.
- **[flipfile](https://flipfile.satria.cloud/)** — Free, open-source (MIT) offline file converter that lives on the desktop as a single glass circle: drag a file onto it, a ring of formats opens around it, and you drop on the one you want. Converts, compresses, upscales and transcribes photos, PDFs, Office files, video, audio and archives locally, with no uploads or accounts. macOS (Apple silicon and Intel), Windows 10/11 and Linux. Repo: [wcksnrdn/flipfile](https://github.com/wcksnrdn/flipfile). Install: `winget install wcksnrdn.flipfile`. Also see macOS notes.

## PDF tools

- **[Stirling PDF](https://github.com/Stirling-Tools/Stirling-PDF)** — Open-core, self-hostable PDF toolbox (edit, merge, split, convert, OCR, sign, compress, redact). Windows: `winget install StirlingTools.StirlingPDF`. Site: [stirling.com](https://stirling.com/). Also see macOS notes.

## Multi-device desk

- **[Beamer](https://github.com/kalkman-code/beamer)** — GPL-3.0 software KVM: share one keyboard, mouse/trackpad, and clipboard between Windows 10/11, macOS, and Linux over your local network. Site: [kalkmancode.co.uk/beamer](https://kalkmancode.co.uk/beamer). Installer on [releases](https://github.com/kalkman-code/beamer/releases/latest). Also see macOS notes.
- **[LocalSend](https://localsend.org)** — Free, open-source (Apache-2.0) AirDrop alternative: share files and messages with nearby devices (Windows, macOS, Linux, Android, iOS) over your local network, encrypted over HTTPS, with no internet, account, or third-party servers. Repo: [localsend/localsend](https://github.com/localsend/localsend). Install: `winget install LocalSend.LocalSend`. Also see macOS notes.
- **[scrcpy](https://github.com/Genymobile/scrcpy)** — Free, open-source (Apache-2.0) tool by Genymobile that mirrors Android devices (video and audio) over USB or TCP/IP and lets you control them with the computer's keyboard and mouse. Also records the screen, supports virtual displays and bidirectional copy-paste. macOS, Windows, and Linux; Android 5.0+ with USB debugging enabled (audio forwarding needs Android 11+). No root, no app left on the device, no account, no internet required. Install: `winget install --exact Genymobile.scrcpy` (installs ADB and other dependencies alongside it). Also see macOS notes.
- **[NekoDrop](https://nekodrop.studiozhe.com/en/)** — GPL-2.0 app for native AirDrop on Windows using a compatible built-in Wi-Fi adapter, while Wi-Fi stays online: send files between the PC and an iPhone, iPad or Mac with no dongle and no app on the Apple device; also supports OPPO Share, Xiaomi Share, Quick Share, Huawei Share and LocalSend. Windows 10/11 x64. **Caution:** it replaces or takes over the Wi-Fi card driver, which can cause Wi-Fi or driver problems (a restore option is included). Download only from the official site or [releases](https://github.com/zheznanohana/nekodrop/releases/latest); the project warns that fake copies and poisoned commands in Issues have spread malware. Repo: [zheznanohana/nekodrop](https://github.com/zheznanohana/nekodrop).

## Utilities

- **[winutil](https://github.com/ChrisTitusTech/winutil)** — Chris Titus Tech’s Windows utility: install programs, debloat with tweaks, troubleshoot, and configure updates. Must run as Administrator. Site: [winutil.christitus.com](https://winutil.christitus.com/). In an admin PowerShell: `irm https://christitus.com/win | iex`.
- **[Zero Breach Toolkit](https://github.com/interplains/Zero-Breach-Toolkit)** — Free open-source, read-only check for traces of known mercenary spyware (Pegasus, Predator, Graphite, Candiru, and others) on this PC, Android phones, or iPhone backups. No network requests during a scan; a clean result is not a guarantee of safety. Download: [releases](https://github.com/interplains/Zero-Breach-Toolkit/releases/latest) (`zero-breach-toolkit-windows-x64.exe`). Also see macOS notes.
- **[Twinkle Tray](https://twinkletray.com/)** — Free open-source (MIT) system-tray app to set the brightness of all your monitors, including external ones over DDC/CI, with a Windows 11-style slider, per-monitor normalization, hotkeys, time-of-day schedules and dim-on-idle. Repo: [xanderfrangos/twinkle-tray](https://github.com/xanderfrangos/twinkle-tray). Install: `winget install xanderfrangos.twinkletray`.
- **[Parabolic](https://nickvision.org/parabolic.html)** — Free, open-source (MIT) desktop frontend for yt-dlp by Nickvision: download video and audio from YouTube and hundreds of other sites as mp4, webm, mp3, opus, flac or wav, with metadata, subtitles and concurrent downloads. Linux (Flatpak), Windows and macOS. Repo: [NickvisionApps/Parabolic](https://github.com/NickvisionApps/Parabolic). Install: `winget install Nickvision.Parabolic`. Also see macOS notes.
- **[WacOS](https://github.com/renzyxreal/WacOS)** — Source-available (WacOS Source-Available License) desktop shell written in native Rust that puts a macOS look on top of Windows 11: menu bar, Dock, Finder, Spotlight, Control Center, Notification Center, Mission Control, Launchpad, Liquid Glass, Mac title bars and built-in Mac-style apps, with themes from System 1 to macOS 27 Golden Gate. Your Windows apps keep working; no telemetry or account, installs per user without admin rights. Download `WacOS-build-*.zip` from [releases](https://github.com/renzyxreal/WacOS/releases/latest), extract it and run `WacOSSetup.exe`. Quit with `Ctrl+Alt+Shift+F12`.
- **[Flux Launcher](https://fluxlauncher.com/)** — Lightweight native Windows 11 launcher and file search written in Rust, a Flow Launcher alternative: opens with `Alt+Space`, finds apps and files (Everything search syntax), runs web and Obsidian vault searches, and supports legacy Flow plugins. Source-available under the PolyForm Noncommercial License 1.0.0. Repo: [m1nuzz/flux-launcher](https://github.com/m1nuzz/flux-launcher). Install: `winget install --id m1nuzz.FluxLauncher`.
- **[rustyfiles](https://rustyfiles.com/)** — Free, open-source (MIT) file manager written in Rust that never waits on the disk: tabs, dual panes, archives that open like folders, and a preview on Space; a File Explorer and Finder alternative. Windows, plus a macOS 26 beta. The README warns that Microsoft Defender and some antivirus programs flag the download as a trojan; it says this is a false positive from the installer launcher, and releases are not code-signed yet. Repo: [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles). Download: [rustyfiles-win-Setup.exe](https://github.com/gelenmedya/rustyfiles/releases/latest/download/rustyfiles-win-Setup.exe). Also see macOS notes.
- **[TailRemote](https://tailremote.com/)** — Open-source (AGPL-3.0) remote desktop with a ~0.5 MB native host for macOS, Windows and Linux (Wayland): install the host on the machine to control, then view it from any browser or scan a QR code, peer-to-peer at up to 120 fps over Tailscale or the LAN (LAN/VPN mode also works with Headscale, NetBird or ZeroTier). No account. Repo: [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote). Download (Windows 10/11 x64): [TailRemote-windows-x64-setup.exe](https://github.com/LewisOrton/tailremote/releases/latest/download/TailRemote-windows-x64-setup.exe). Also see macOS notes.
- **[OpenBar](https://margbug01.github.io/OpenBar/)** (formerly Candle) — Free, open-source (MIT) native desktop charting app and TradingView alternative, written in Go: crypto, futures, forex and stocks from public data, with no login or API key for public charts. Includes Pine Script v5/v6 indicators and backtesting, multi-chart layouts, price alerts, bar replay with paper trading, and an optional local API for AI agents. Independent of TradingView. Repo: [margbug01/OpenBar](https://github.com/margbug01/OpenBar). Windows 10/11 (x64). Download the Windows `-x64.zip` from [releases](https://github.com/margbug01/OpenBar/releases/latest), extract it to a user-writable folder and run `OpenBar.exe`. The app is not code-signed: if Windows warns, choose More info → Run anyway. Also see macOS notes.

## Image editors

- **[PhotoCraft](https://github.com/storytold/photocraft)** — Open-source (MIT/Apache-2.0) native image editor written in Rust: layers, masks, type, brushes, and real PSD files, plus a CLI and MCP server. Windows, macOS, and Linux. Early alpha. Site: [getartcraft.com/apps/photocraft](https://getartcraft.com/apps/photocraft). Windows: MSI or portable zip on [releases](https://github.com/storytold/photocraft/releases/latest) (code-signed; no winget package at the time of writing). Also see macOS notes.

## Networking

- **[net-merge](https://github.com/net-merge/net-merge)** — Use Wi-Fi, Ethernet, and phone hotspots at the same time (per-connection load balancing; no account, no VPN). Windows, macOS, Linux, and Android. Site: [net-merge.org](https://net-merge.org). In PowerShell: `irm https://raw.githubusercontent.com/net-merge/net-merge/main/install.ps1 | iex`. Or download [net-merge-setup.exe](https://github.com/net-merge/net-merge/releases/latest/download/net-merge-setup.exe). Also see macOS notes.

