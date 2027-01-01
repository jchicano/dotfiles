# macOS

Notes and prefs for this machine. Third-party apps are linked, not vendored.

## Screensaver

- **[Fliqlo](https://fliqlo.com/screensaver/)** — Flip-clock screensaver for macOS (and Windows).

### Install (macOS)

1. Download from [fliqlo.com/screensaver](https://fliqlo.com/screensaver/).
2. Open the `.saver` (or follow the site’s installer).
3. System Settings → Screen Saver → choose **Fliqlo**.

## Browsers

- **[Search](https://github.com/driceroland/Search)** — Small, fast WebKit browser for macOS (Office Commun).
- **[Helium](https://github.com/imputnet/helium)** — Private, fast, and honest web browser.

### Browser extensions

- **[Google Unlocked (Magerko)](https://github.com/Magerko/google-unlocked)** — MIT browser extension for Firefox, Chrome and Edge, on any desktop OS; a separate rewrite based on [Ibit-to/google-unlocked](https://github.com/Ibit-to/google-unlocked), not a GitHub fork. Shows domains removed from Google results because of DMCA complaints, read from Lumen notices, and caches the results for 30 days. Optional automatic captcha solving works only on Windows. Main README is in Russian; [English README](https://github.com/Magerko/google-unlocked/blob/main/README.en.md). Manual install from [releases](https://github.com/Magerko/google-unlocked/releases/latest): Mozilla-signed `.xpi` for Firefox 128+, unpacked zip for Chrome and Edge, or a reduced Tampermonkey/Violentmonkey userscript.
- **[New Google Unlocked](https://github.com/momenbasel/new-google-unlocked)** — Cross-platform browser extension that restores links removed from Google results because of DMCA complaints; a fork of [Ibit-to/google-unlocked](https://github.com/Ibit-to/google-unlocked), which has been unmaintained since 2023 and no longer installs on current Chrome. Ports it to Manifest V3, fixes an XSS bug, adds Wayback Machine and archive.ph links, and adds a "Web only" pill (`udm=14`) for plain web results. When enabled, it also changes search URLs to disable result clustering, personalization and automatic query rewriting. Starts paused. **No license specified.** Works in Chrome, Edge and other Chromium browsers; Firefox supports it only as a temporary extension. Manual install from [releases](https://github.com/momenbasel/new-google-unlocked/releases/latest): extract the zip and load the folder as an unpacked extension.

## Multi-device desk

- **[TwinDesk](https://github.com/InukaAsith/TwinDesk)** — Share screens, apps, files, clipboard, mouse/keyboard, calls, texts, and notifications across Mac, Windows, Linux, and Android. Free, open source, no account/cloud; works over Wi‑Fi, USB, Bluetooth, or Wi‑Fi Direct. Site: [twin-desk.vercel.app](https://twin-desk.vercel.app). macOS 13+ (Apple Silicon / Intel DMG).
- **[Beamer](https://github.com/kalkman-code/beamer)** — GPL-3.0 software KVM: share one keyboard, mouse/trackpad, and clipboard across Macs (13+, Apple Silicon/Intel), Windows 10/11, and Linux (experimental Flatpak) over your local network, in either direction; no account or cloud. Site: [kalkmancode.co.uk/beamer](https://kalkmancode.co.uk/beamer). Download from [releases](https://github.com/kalkman-code/beamer/releases/latest) (note: `brew install --cask beamer` is a different Softorino casting app).
- **[LocalSend](https://localsend.org)** — Free, open-source (Apache-2.0) AirDrop alternative: share files and messages with nearby devices (Windows, macOS, Linux, Android, iOS) over your local network, encrypted over HTTPS, with no internet, account, or third-party servers. Repo: [localsend/localsend](https://github.com/localsend/localsend). Homebrew: `brew install --cask localsend`. Also see Windows notes.
- **[scrcpy](https://github.com/Genymobile/scrcpy)** — Free, open-source (Apache-2.0) tool by Genymobile that mirrors Android devices (video and audio) over USB or TCP/IP and lets you control them with the computer's keyboard and mouse. Also records the screen, supports virtual displays and bidirectional copy-paste. macOS, Windows, and Linux; Android 5.0+ with USB debugging enabled (audio forwarding needs Android 11+). No root, no app left on the device, no account, no internet required. Homebrew: `brew install scrcpy` (needs `adb`: `brew install --cask android-platform-tools`). Also see Windows notes.
- **[OldPhoneDeck](https://github.com/GLAUCOMA82/OldPhoneDeck)** — Free, open-source (MIT) app that turns an old iPhone or iPad into a Stream Deck-style control panel for a Mac: app keys, now playing, widgets and system stats, running in Safari with no jailbreak or App Store app (supports devices as old as an iPhone 4S). macOS 14+ with Xcode Command Line Tools; built from source. **Permissions:** Local Network, Accessibility, Automation and Calendars, plus optional access to WhatsApp's local data, Full Disk Access and screen recording. Install: `git clone https://github.com/GLAUCOMA82/OldPhoneDeck.git && cd OldPhoneDeck && ./make-app.sh && open PhoneDeck.app`.

## Menu bar utilities

- **[Maccy](https://github.com/p0deje/Maccy)** — Lightweight clipboard manager for macOS (history search, paste previous copies). Free, open source. Site: [maccy.app](https://maccy.app). Homebrew: `brew install --cask maccy`.
- **[Thaw](https://github.com/thaw-app/Thaw)** — Open-source menu bar manager (visible/hidden sections, layout editor, search), actively maintained fork of Ice. Site: [getthaw.app](https://www.getthaw.app). macOS 14+. Homebrew: `brew install thaw@beta` on macOS 27 (Thaw 3), `brew install thaw` on macOS 26 (Thaw 2); macOS 14/15 builds are on [releases](https://github.com/thaw-app/Thaw/releases). Needs Accessibility, plus Menu Bar Layout Access on macOS 27.
- **[Ice](https://github.com/jordanbaird/Ice)** — Powerful menu bar manager for macOS (hide/show items, notch-friendly layouts). Free, open source. Site: [icemenubar.app](https://icemenubar.app). macOS 14+. Homebrew: `brew install --cask jordanbaird-ice`. **Broken on macOS 27**: the last releases (0.11.12, Oct 2024; 0.11.13-dev.2, Sep 2025) predate macOS 27, so menu bar items stop responding, Settings switches do nothing, and Menu Bar Layout stays blank ([#996](https://github.com/jordanbaird/Ice/issues/996)). This is a compatibility bug, not a permissions problem — use **Thaw**, or the unnotarized [community build](https://github.com/RabenkoYevhenii/Ice/releases/latest) if you stay on Ice.
- **[Vorssaint](https://github.com/vorssaint/vorssaint-utils)** — Free open-source macOS menu bar toolkit (volume mixer, system monitor, app switcher, window layout, clipboard history, snippets, uninstaller, and more). Install only the features you use; no account, no telemetry. Site: [vorssaint.com](https://vorssaint.com). Requires macOS 14+ Apple Silicon.

## Notch & Dynamic Island

- **[Sapphire](https://github.com/cshariq/Sapphire)** — All-in-one free open-source notch app for MacBooks (Now Playing, calendar, weather, file shelf, Nearby Share from Android, window snapping, lock-screen widgets, and more). Site: [sapphire-app.tech](https://sapphire-app.tech). Download: [releases](https://github.com/cshariq/Sapphire/releases/latest).
- **[Droppy](https://getdroppy.app/)** — Supercharged Dynamic Island for Mac (works with or without a notch): Live Activities, file tray, clipboard, Now Playing, 41 free Droplets (agents, meetings, cleaner, etc.). Paid one-time license; 3-day free trial. macOS 14+. Site: [getdroppy.app](https://getdroppy.app/). Homebrew: `brew install --cask droppy`.
- **[Coucou](https://github.com/louis-cfm/coucou)** — Tiny open-source companion in the Mac notch (and Windows/Linux top bar) that watches AI coding agents (Claude Code, Codex, Cursor, Gemini CLI, Antigravity, and more): approve permissions, live diffs, chat, plus Flow dictation and call notetaker. Also on iPhone/Android. Free, MIT. macOS 15+. Site: [louis-cfm.github.io/coucou](https://louis-cfm.github.io/coucou/). Download: [releases](https://github.com/louis-cfm/coucou/releases/latest).
- **[Alcove](https://tryalcove.com/)** — Dynamic Island for Mac in the notch area (interactive Live Activities–style widgets). macOS 15+. Homebrew: `brew install --cask alcove`.
- **[Glance](https://www.joinglance.app/)** — Notch app for Mac with a light/glow effect: shows feedback for shortcuts, volume and brightness, a file dropzone, music controls, weather, calendar and reminders, notifications, and a teleprompter. Can also follow AI coding agents (e.g. Claude) from the notch: auto-approve routine steps, flag sensitive ones for manual approval, and reply by voice. Paid: $12 one-time (2 Macs) after a 3-day free trial.

## Mouse & scrolling

- **[Mos](https://github.com/Caldis/Mos)** — Smooth mouse scrolling on macOS and set scroll direction independently (trackpad-like wheel). Free, open source. Site: [mos.caldis.me](http://mos.caldis.me). Homebrew: `brew install --cask mos`.

## Desk gestures

- **[Holo](https://github.com/JustinGamer191/Holo)** — Tap your desk; your Mac responds. Experimental native utility that turns the area around a MacBook into four assignable tap zones (mic-based, local). Actions: Shortcut, app, URL, shell, screenshot, etc. macOS 14+. Landing: [justingamer191.github.io/Holo](https://justingamer191.github.io/Holo/). Releases: [github.com/JustinGamer191/Holo/releases](https://github.com/JustinGamer191/Holo/releases).
- **[Brink](https://zerowing.in/brink/)** — Free, open-source (GPL-3.0) menu bar app that turns trackpad edges into controls: slide the right edge for volume, the left for brightness (including external monitors over DDC/CI), and the top for keyboard backlight; use the bottom edge for media (scrub, previous/play/next); double-tap a corner for one of eleven actions. Haptic ticks, quarter-step Fine Control, Magic Mouse support. macOS 13+, Apple silicon and Intel; needs Accessibility access. Repo: [MuhammadaliMS/brink](https://github.com/MuhammadaliMS/brink). Homebrew: `brew install --cask muhammadalims/tap/brink`.
- **[SlideSense](https://github.com/shashvat1965/slidesense)** — Free, open-source (MIT) menu bar app that turns the edges of a MacBook trackpad into sliders: left edge for brightness, right edge for volume, and a media strip along the bottom edge, with haptic feedback and an on-screen display. macOS 13+ with a built-in Force Touch trackpad; Accessibility permission is needed for the media strip and key-event fallbacks. **Caution:** builds are ad-hoc signed and not notarized. Download from [releases](https://github.com/shashvat1965/slidesense/releases/latest).

## Displays

- **[BetterDisplay](https://github.com/waydabber/BetterDisplay)** — Unlock Mac displays: flexible HiDPI scaling, XDR/HDR brightness, virtual screens, DDC control, image adjustments, PIP/streaming, EDID override. Site/guide: [betterdisplay.pro](https://betterdisplay.pro).
- **[MonitorControl](https://github.com/MonitorControl/MonitorControl)** — Control external display brightness & volume from the Mac (keyboard shortcuts, native OSDs) as if it were an Apple Display. Free, open source. Site: [monitorcontrol.app](https://monitorcontrol.app). Homebrew: `brew install --cask monitorcontrol`.

## AirPlay

- **[UxPlay](https://github.com/FDH2/UxPlay)** — GPLv3 AirPlay Mirror / Audio (ALAC) server for macOS, Linux, and Unix (also builds on Windows): use an iPhone, iPad, or Mac as the client and this machine as the receiver (including as a second display). YouTube HLS from the iOS app is supported; AirPlay 2 multi-room audio is not. Current development is at [FDH2/UxPlay](https://github.com/FDH2/UxPlay) (originally [antimof/UxPlay](https://github.com/antimof/UxPlay)). No Homebrew formula. Build from source (CMake + GStreamer + libplist + OpenSSL); see the README’s macOS section. Then run `uxplay` (tip on macOS: `uxplay -vsync no`).

## Dock

- **[docktor](https://docktorapp.com/)** — Free notarized macOS utility: live Dock window previews on hover, optional Cmd+Tab with thumbnails, plus glass widgets beside the Dock (Music, Calendar, Weather, System Stats, Device Batteries). No account. Site: [docktorapp.com](https://docktorapp.com/).
- **Faster Dock auto-hide** — Make the automatically hidden Dock appear with no delay and speed up its show/hide animation. Apply: `defaults write com.apple.dock autohide-delay -float 0; defaults write com.apple.dock autohide-time-modifier -float 0.4; killall Dock`. Revert: `defaults delete com.apple.dock autohide-delay; defaults delete com.apple.dock autohide-time-modifier; killall Dock`.
- **[CubbyPad](https://cubbypad.com/)** — Launchpad replacement for macOS 26 Tahoe and later: full-screen app grid with swipeable pages, folders and instant search (also opens apps or settings, does quick calculations). Open it with a trackpad pinch, F4, a hot corner or a shortcut. **Paid:** one-time purchase (Solo $11.99 for 1 Mac, on sale for $7.99 at the time of writing); needs a license key to open. Download from the site.
- **[ExtraDock](https://extradock.app/)** — Create multiple extra docks on your Mac, on any screen, with widgets; style each dock with its own colors, size, background (solid, transparent or Liquid Glass) and custom icons. By AppitStudio; built for macOS Tahoe and Golden Gate. **Paid:** one-year license €14.99, lifetime €39.99, Forever Edition €99.99 (sale prices at the time of writing). Download from the site.

## Legacy Macs

- **[OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher)** — Run modern macOS (Big Sur through Sequoia/Tahoe) on Macs Apple no longer supports, via OpenCore + Lilu. Also unlocks features (e.g. Sidecar, AirPlay to Mac) on some native Macs. Guide: [dortania.github.io/OpenCore-Legacy-Patcher](https://dortania.github.io/OpenCore-Legacy-Patcher/).

## Audio

- **[BetterAudio](https://github.com/rokartur/BetterAudio)** — Master your Mac’s audio (menu bar / system audio control). Free core + optional support license. macOS 14.6+. Site: [betteraudio.pro](https://betteraudio.pro). Homebrew: `brew install --cask betteraudio`.
- **[FineTune](https://github.com/ronitsingh10/FineTune)** — Free, open-source (GPL-3.0) menu bar app for per-app volume control (boost quiet apps up to 4x), multi-device output, audio routing and a 10-band EQ, with AutoEQ headphone correction; alternative to SoundSource. macOS 15+. Homebrew: `brew install --cask finetune`.
- **[Refrain](https://github.com/frncg/Refrain)** — Free, open-source (MIT) now-playing screen for the macOS lock screen, with synced lyrics (from LRCLIB), a menu bar player and a full player window. It doesn't play music itself; it shows and controls Apple Music, Spotify, TIDAL and other music apps, or music sites in Safari and Chromium browsers. Also has karaoke (vocal removal) and a waveform and background that react to the music. macOS 26+. Needs System Audio Recording (audio is analysed live and, according to the README, never recorded) and Automation access for browsers; opens at login by default. Uses private macOS APIs (MediaRemote and SkyLight) to read playback and draw over the lock screen, so a macOS update could break it. There are no release builds: build from source with Xcode 26 (signed ad hoc by default): `git clone https://github.com/frncg/Refrain.git && cd Refrain && xcodebuild -project Refrain.xcodeproj -scheme Refrain -destination 'platform=macOS' -configuration Release build`.

## Battery

- **[AlDente](https://github.com/AppHouseKitchen/AlDente-Battery_Care_and_Monitoring)** — Menu bar charge limiter to prolong MacBook battery life (set max charge %, discharge while plugged in). Free + Pro. macOS 12+. Site: [apphousekitchen.com](https://apphousekitchen.com/). Homebrew: `brew install --cask aldente`.

## Remote desktop

Cross-platform remote access / screen sharing (links, not vendored).

- **[TeamViewer](https://www.teamviewer.com/)** — Remote control and support across desktop and mobile. Homebrew: `brew install --cask teamviewer`.
- **[AnyDesk](https://anydesk.com/)** — Lightweight remote desktop. Homebrew: `brew install --cask anydesk`.
- **[NoMachine](https://www.nomachine.com/)** — NX-based remote desktop (also [ES](https://www.nomachine.com/es/)). Homebrew: `brew install --cask nomachine`.
- **[Parsec](https://parsec.app/)** — Low-latency remote desktop / game streaming. Homebrew: `brew install --cask parsec`.
- **[Jump Desktop](https://jumpdesktop.com/)** — RDP/VNC client (Mac/iOS). Homebrew: `brew install --cask jump-desktop` (host: `jump-desktop-connect`).
- **[Screens 5](https://apps.apple.com/es/app/screens-5-vnc-escritorio/id1663047912)** — VNC remote desktop for Mac (Edovia). App Store.
- **[TailRemote](https://tailremote.com/)** — Open-source (AGPL-3.0) remote desktop with a ~0.5 MB native host for macOS, Windows and Linux (Wayland): install the host on the machine to control, then view it from any browser or scan a QR code, peer-to-peer at up to 120 fps over Tailscale or the LAN (LAN/VPN mode also works with Headscale, NetBird or ZeroTier). No account. Repo: [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote). Download (macOS 14+, Apple silicon): [TailRemote-arm64.dmg](https://github.com/LewisOrton/tailremote/releases/latest/download/TailRemote-arm64.dmg); grant Screen Recording and Accessibility. Also see Windows notes.

## Terminals

- **[Warp](https://github.com/warpdotdev/warp)** — Agentic development environment born out of the terminal (Rust). Site: [warp.dev/terminal](https://www.warp.dev/terminal). Homebrew: `brew install --cask warp`.
- **[Ghostty](https://github.com/ghostty-org/ghostty)** — Fast, feature-rich cross-platform terminal with native UI and GPU acceleration. Site: [ghostty.org](https://ghostty.org/). Homebrew: `brew install --cask ghostty`.
- **[Alacritty](https://github.com/alacritty/alacritty)** — Cross-platform, GPU-accelerated OpenGL terminal emulator. Homebrew: `brew install --cask alacritty`.
- **[WezTerm](https://github.com/wezterm/wezterm)** — GPU-accelerated cross-platform terminal emulator and multiplexer (Rust). Site: [wezterm.org](https://wezterm.org/). Homebrew: `brew install --cask wezterm`.
- **[Kitty](https://github.com/kovidgoyal/kitty)** — Fast, feature-rich, GPU-based cross-platform terminal emulator. Site: [sw.kovidgoyal.net/kitty](https://sw.kovidgoyal.net/kitty/). Homebrew: `brew install --cask kitty`.
- **[cmux](https://github.com/manaflow-ai/cmux)** — Ghostty-based macOS terminal with vertical tabs and notifications for AI coding agents. Site: [cmux.dev](https://www.cmux.dev/). Homebrew: `brew install --cask cmux`.
- **[Rex](https://www.superlogical.com/rex)** — Free terminal and multiplexer from the team behind Ghostty, built on libghostty: sessions run on a Rex Server (local or remote) and persist across disconnects, and the Mac, iPhone and iPad apps pick them up over SSH or Tailscale. Scriptable from the `rex` CLI and Lua (`rex run`, `wait`, `capture`, `send`, `events`), with a built-in skill so agents like Claude Code or Codex can drive panes. Native apps for macOS 15+ and iOS 26+; Rex Server for Linux, FreeBSD and Windows (Windows client in alpha, Linux client coming). No account, no telemetry. Homebrew: `brew install --cask rex-app`.
- **[Muxy](https://muxy.app)** — Lightweight, memory-efficient terminal multiplexer app (Apache 2.0, Rust + GPUI + libghostty): background and remote sessions, split panes, git worktrees, extensions, AI coding agent integrations, a TUI, 41 themes, and iOS/Android companion apps. macOS 14+, Windows 11 and experimental Linux; standalone `muxy` CLI/server for macOS and Linux (`brew install muxy-app/tap/muxy-cli`). Repo: [muxy-app/muxy](https://github.com/muxy-app/muxy). Homebrew: `brew install --cask muxy-app/tap/muxy`.
- **[Doriterm](https://terminal.dori.bot/)** — Terminal by Sisyphus Labs (makers of Dori and OmO) that links every machine you own into one end-to-end encrypted mesh (signed Ed25519 membership records, Noise-sealed sessions, a relay that only sees ciphertext, no SSH or open ports). Shows the shells and coding agents on all your machines in a desktop app (macOS, Windows, Linux), any modern browser and a phone (installable web app); terminals rendered by libghostty (WebAssembly). Other members appear as herdr machines with their spaces, agents and split panes, plus a browser pane an agent can drive, read-only file viewers, and one MCP tool with a Doriterm skill so agents can use it. Pair a phone by QR code, link or 8-character code. AGPL-3.0. Repo: [sisyphuslabs/doriterm](https://github.com/sisyphuslabs/doriterm).
- **[iTerm2](https://iterm2.com/)** — Free, open-source (GPL-2.0) replacement for the macOS Terminal by George Nachman: split panes, search, autocomplete, paste history, instant replay, hotkey window, tmux integration, shell integration and Python scripting. macOS 13+ (current release). Repo: [gnachman/iTerm2](https://github.com/gnachman/iTerm2). Homebrew: `brew install --cask iterm2`.
- **[tmux](https://github.com/tmux/tmux)** — Terminal multiplexer (sessions, windows, panes, status bar). Config tracked below. Homebrew: `brew install tmux`.

### Terminal color themes

- **[Lovelace](https://github.com/mbadolato/iTerm2-Color-Schemes/blob/master/screenshots/lovelace.png)** — Dark terminal color scheme (background `#1d1f28`) created by [nalanbar](https://github.com/nalanbar) based on [elenapan/dotfiles](https://github.com/elenapan/dotfiles); listed as GPL-2.0-only in the [iTerm2-Color-Schemes](https://github.com/mbadolato/iTerm2-Color-Schemes) collection. Ghostty ships it as a built-in theme: set `theme = Lovelace` in your Ghostty config and reload. iTerm2: download [Lovelace.itermcolors](https://raw.githubusercontent.com/mbadolato/iTerm2-Color-Schemes/master/schemes/Lovelace.itermcolors), then press ⌘+I → Colors → Color Presets → Import, and choose Lovelace from Color Presets. The collection also has versions for [Kitty](https://github.com/mbadolato/iTerm2-Color-Schemes/blob/master/kitty/Lovelace.conf) and [Alacritty](https://github.com/mbadolato/iTerm2-Color-Schemes/blob/master/alacritty/Lovelace.toml).

### Ghostty configuration

Tracked in [`ghostty/`](ghostty/):

- [`ghostty/config.ghostty`](ghostty/config.ghostty) — main config: `FiraCode Nerd Font Mono` at 19 px, Catppuccin Mocha theme, 0.7 background opacity with 20 px blur, transparent titlebar, 10 px window padding, hide mouse while typing, Option as Alt, login zsh shell, and the `space.glsl` shader.
- [`ghostty/shaders/space.glsl`](ghostty/shaders/space.glsl) — animated parallax starfield shader (3 layers) that blends stars behind the terminal text. Source: [seifscape/macos-dot-files](https://github.com/seifscape/macos-dot-files).

Install on macOS:

```sh
mkdir -p ~/.config/ghostty/shaders
ln -sf "$PWD/macos/ghostty/config.ghostty" "$HOME/Library/Application Support/com.mitchellh.ghostty/config.ghostty"
ln -sf "$PWD/macos/ghostty/shaders/space.glsl" ~/.config/ghostty/shaders/space.glsl
```

Ghostty reads the main config from `~/Library/Application Support/com.mitchellh.ghostty/config.ghostty`, while `custom-shader` resolves `~/.config/ghostty/shaders/space.glsl`. Reload with `Cmd+Shift+,` (or restart Ghostty).

### tmux configuration

Tracked in [`tmux/`](tmux/):

- [`tmux/tmux.conf`](tmux/tmux.conf) — prefix `C-a`, `h/j/k/l` (and `Alt-h/j/k/l`) for panes, `|` and `-` to split in the current directory, repeatable `H/J/K/L` resize, 100k history, mouse and clipboard integration, zsh shell and `tmux-256color`.
- **Top status bar** (`status-position top`, refresh every 2 s), Catppuccin Mocha theme: session on the left; on the right, current folder, git branch (`gitmux`), CPU, RAM and time. CPU/RAM come from the `tmux-cpu` plugin.

The config loads plugins from `~/.config/tmux/plugins/`: [catppuccin/tmux](https://github.com/catppuccin/tmux), [tmux-plugins/tmux-cpu](https://github.com/tmux-plugins/tmux-cpu), and `gitmux` on the `PATH` (`brew install gitmux`). `tmux-battery` is installed but not loaded.

Install on macOS:

```sh
ln -sf "$PWD/macos/tmux/tmux.conf" ~/.config/tmux/tmux.conf
```

Reload with prefix + `r` (or restart tmux).

## Terminal file managers

- **[Yazi](https://yazi-rs.github.io/)** — Blazing-fast terminal file manager written in Rust, based on non-blocking async I/O: image previews, tabs, code highlighting, bulk rename, archive extraction, and a Lua plugin and theme system with its own package manager. Repo: [sxyazi/yazi](https://github.com/sxyazi/yazi). Homebrew: `brew install yazi`.
- **[superfile](https://superfile.dev/)** — Pretty, modern terminal file manager written in Go (MIT) for Linux, macOS, and Windows, with multiple panels, file previews, themes, and plugins. Repo: [yorukot/superfile](https://github.com/yorukot/superfile). Homebrew: `brew install superfile`.

## Shell utilities

- **[zoxide](https://github.com/ajeetdsouza/zoxide)** — A smarter `cd` command (Rust), inspired by z and autojump: it remembers the directories you visit most, so you can jump to them with a few keystrokes (`z foo`). Works with all major shells. Homebrew: `brew install zoxide`. Then add `eval "$(zoxide init zsh)"` to `~/.zshrc` (after `compinit`).
- **[fzf](https://junegunn.github.io/fzf/)** — General-purpose command-line fuzzy finder and interactive terminal toolkit (Go): filter any list (files, command history, processes, git commits, and more) by typing partial patterns, with previews and custom menus. Includes key bindings and fuzzy completion for Bash, Zsh, Fish, and Nushell, plus Vim/Neovim integration. Repo: [junegunn/fzf](https://github.com/junegunn/fzf). Homebrew: `brew install fzf`. Then add `source <(fzf --zsh)` to `~/.zshrc` for shell integration.
- **[Powerlevel10k](https://github.com/romkatv/powerlevel10k)** — MIT theme for Zsh focused on speed: flexible prompt segments, a configuration wizard (`p10k configure`), and an instant prompt that shows the prompt before the shell finishes loading. **Status:** the README says the project has very limited support, no new features are planned, and most bugs will go unfixed. Homebrew: `brew install powerlevel10k`, then add `source $(brew --prefix)/share/powerlevel10k/powerlevel10k.zsh-theme` to `~/.zshrc`.
- **[lsd](https://github.com/lsd-rs/lsd)** — Apache-2.0 rewrite of `ls` in Rust with colors, file icons, tree view and more formatting options. Icons need a patched font such as a Nerd Font. Homebrew: `brew install lsd`.
- **[Atuin](https://atuin.sh/)** — Open-source (MIT) searchable history for the shell and for coding agent sessions (Claude Code, Codex, OpenCode and others): filter past commands by directory, host or exit code, and resume or search agent conversations, also through an MCP server. Works offline with no account; optional sync is end-to-end encrypted. Repo: [atuinsh/atuin](https://github.com/atuinsh/atuin). Homebrew: `brew install atuin`, then run `atuin setup`.
- **[tldr-pages](https://tldr.sh/)** — Community-maintained collection of simplified help pages (CC BY 4.0) for command-line tools, built around practical examples and meant as a complement to man pages. Web client: [tldr.inbrowser.app](https://tldr.inbrowser.app). Repo: [tldr-pages/tldr](https://github.com/tldr-pages/tldr). Homebrew (official Rust client): `brew install tlrc`.
- **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** — Feature-rich command-line audio and video downloader (The Unlicense) with support for thousands of sites; originally based on youtube-dl. Also used by Parabolic. Homebrew: `brew install yt-dlp`.

## Reference collections

- **[The Book of Secret Knowledge](https://github.com/trimstray/the-book-of-secret-knowledge)** — Free MIT-licensed curated reference by trimstray for system and network administrators, DevOps, pentesters and security researchers: command-line, desktop and web tools, privacy and security resources, tutorials, cheat sheets, shell one-liners, and penetration testing labs and CTFs. No installation needed. Last commit in November 2024 (the repository is not archived), so some links and commands may be outdated; review copied commands before running them, and use security tools only on systems you are authorized to test. Linked third-party tools have their own licenses.

## Image editors

- **[PhotoCraft](https://github.com/storytold/photocraft)** — Open-source (MIT/Apache-2.0) native image editor written in Rust: layers, masks, adjustment layers, type, brushes, and real PSD files, plus a CLI and MCP server for agents. macOS, Windows, Linux, FreeBSD, and web. Early alpha — not a Photoshop replacement for daily pro work yet. Site: [getartcraft.com/apps/photocraft](https://getartcraft.com/apps/photocraft). Homebrew: `brew install --cask photocraft`. Also on [releases](https://github.com/storytold/photocraft/releases/latest) (signed/notarized universal DMG).

## File converters

- **[Tangerine](https://tangerineformac.com/)** — Zero-click offline file converter for Mac (drag + Shift to convert images, video, audio, documents, archives locally; no uploads). **Paid** (Mac App Store); Filee below does the same for free.
- **[Filee](https://github.com/KnifeLemon/Filee)** — **Free open-source alternative to Tangerine.** Offline converter for 263 formats (images, PDF, Office, HWP, video, audio, e-books, archives) via drag-and-drop; no upload, no Office required. macOS 13+ (preview), Windows, Linux. Site: [filee.sh](https://filee.sh). Download: [releases](https://github.com/KnifeLemon/Filee/releases/latest).
- **[flipfile](https://flipfile.satria.cloud/)** — Free, open-source (MIT) offline file converter that lives on the desktop as a single glass circle: drag a file onto it, a ring of formats opens around it, and you drop on the one you want. Converts, compresses, upscales and transcribes photos, PDFs, Office files, video, audio and archives locally, with no uploads or accounts. macOS (Apple silicon and Intel), Windows 10/11 and Linux. Repo: [wcksnrdn/flipfile](https://github.com/wcksnrdn/flipfile). Homebrew: `brew install wcksnrdn/tap/flipfile`. Also see Windows notes.
- **[OpenShelf](https://openshelf.space/)** — Free, open-source (MIT) macOS menu bar app: start dragging a file and tap a key to open a wheel that converts, edits, shares or shelves it; files are processed locally. macOS 14+, Apple silicon and Intel; signed and notarized, and basic use needs no Accessibility permission. Some formats require extra tools such as FFmpeg or LibreOffice. Repo: [Manan-Santoki/OpenShelf](https://github.com/Manan-Santoki/OpenShelf). Homebrew: `brew install --cask manan-santoki/tap/openshelf`.
- **[Gifski](https://sindresorhus.com/gifski)** — Free Mac app by Sindre Sorhus (MIT) that converts videos to high-quality animated GIFs using the [gifski encoder](https://github.com/ImageOptim/gifski) (AGPL-3.0 or later): settings for dimensions, speed, frame rate, quality, cropping and looping. Requires macOS 26 or later; older versions are available for older macOS. Free on the [Mac App Store](https://apps.apple.com/app/id1351639930). Repo: [sindresorhus/Gifski](https://github.com/sindresorhus/Gifski).

## PDF tools

- **[Stirling PDF](https://github.com/Stirling-Tools/Stirling-PDF)** — Open-core, self-hostable PDF toolbox (~96k★): edit, merge, split, convert, OCR, sign, compress, redact, and 50+ more operations, processed locally. Desktop app for macOS/Windows/Linux or Docker/web server. Site: [stirling.com](https://stirling.com/). Homebrew: `brew install --cask stirling-pdf`.

## Email

- **[Hyperbox](https://hyperbox.email)** — Free, open-source (GPL-3.0-or-later) native email client written in Rust (Qt, not Electron): one unified inbox for Gmail, Outlook/Microsoft 365, Fastmail, iCloud, Proton and any IMAP or JMAP server, plus Google, Microsoft 365 and CalDAV calendars and booking links. HTML mail is drawn without a browser engine, and mail stays on your computer and works offline. Includes a built-in MCP server so Claude Code, Codex or Cursor can work with your mail, with per-account access and Undo. macOS (Apple silicon and Intel), Linux and Windows (Windows builds are not code-signed yet, so SmartScreen warns once). Repo: [daedlock/hyperbox](https://github.com/daedlock/hyperbox). Homebrew: `brew install --cask daedlock/tap/hyperbox`. Linux/macOS script: `curl -fsSL https://hyperbox.email/install.sh | sh`. Windows: `irm https://hyperbox.email/install.ps1 | iex`.

## Obsidian & notes

- **[kepano-obsidian](https://github.com/kepano/kepano-obsidian)** — MIT personal Obsidian vault template by Steph Ango (Obsidian CEO): a bottom-up approach to note-taking that organizes Markdown notes with internal links, properties, categories and Obsidian Bases rather than deep folder hierarchies. Includes 53 note templates and sample notes; plain files that work in Obsidian on any platform. Explained in [How I use Obsidian](https://stephango.com/vault). Setup: [download the vault](https://github.com/kepano/kepano-obsidian/archive/refs/heads/main.zip), unzip it and open the folder as a vault in Obsidian.

## Utilities

- **[AppCleaner](https://freemacsoft.net/appcleaner/)** — Thorough Mac app uninstaller (removes leftovers). Free. Homebrew: `brew install --cask appcleaner`.
- **[Mole](https://github.com/tw93/mole)** — Free open-source Mac cleaner / optimizer (deep clean, smart uninstall, disk analyzer, live status). CLI (`mo`) plus native Mac and Windows apps. Site: [mole.fit](https://mole.fit). Homebrew (CLI): `brew install mole`.
- **[Mac Sai](https://github.com/iliyami/MacSai)** — Free open-source Mac cleaner, optimizer, and malware scanner (Apple-notarized CleanMyMac alternative; Swift 6 / SwiftUI). Site/repo: [github.com/iliyami/MacSai](https://github.com/iliyami/MacSai). Homebrew: `brew install --cask mac-sai`.
- **[neofetch](https://github.com/dylanaraps/neofetch)** — CLI system-info banner (bash). Repo archived; no longer in Homebrew core. Maintained alternative: **[fastfetch](https://github.com/fastfetch-cli/fastfetch)** — `brew install fastfetch`.
- **[OpenHaystack](https://github.com/seemoo-lab/openhaystack)** — Experimental Mac app (TU Darmstadt / SEEMOO) to build your own Bluetooth tracking tags and locate *your* accessories via Apple’s Find My network (e.g. a micro:bit). macOS 11+. Not affiliated with Apple. Download from [releases](https://github.com/seemoo-lab/openhaystack/releases); the app installs a Mail plugin to fetch your own encrypted location reports — follow the repo’s Installation steps carefully (they temporarily adjust Gatekeeper). Site: [owlink.org](https://owlink.org).
- **[Zero Breach Toolkit](https://github.com/interplains/Zero-Breach-Toolkit)** — Free open-source, read-only check for traces of known mercenary spyware (Pegasus, Predator, Graphite, Candiru, and others) on this computer, Android phones, or iPhone backups. No network requests during a scan; a clean result is not a guarantee of safety. macOS, Windows, and Linux apps (27 languages). Download: [releases](https://github.com/interplains/Zero-Breach-Toolkit/releases/latest) (`zero-breach-toolkit-macos-apple-silicon.dmg` or `…-macos-intel.dmg`). Also see Windows notes.
- **[Parabolic](https://nickvision.org/parabolic.html)** — Free, open-source (MIT) desktop frontend for yt-dlp by Nickvision: download video and audio from YouTube and hundreds of other sites as mp4, webm, mp3, opus, flac or wav, with metadata, subtitles and concurrent downloads. Linux (Flatpak), Windows and macOS. Repo: [NickvisionApps/Parabolic](https://github.com/NickvisionApps/Parabolic). Download: [releases](https://github.com/NickvisionApps/Parabolic/releases/latest) (`Parabolic-macOS-arm64.zip` or `Parabolic-macOS-x64.zip`). Also see Windows notes.
- **[Rectangle](https://rectangleapp.com/)** — Free, open-source (MIT) window manager for macOS based on Spectacle: move and resize windows with keyboard shortcuts or by dragging them to screen edges and corners (snap areas). macOS 14+ (older macOS versions have older releases). Repo: [rxhanson/Rectangle](https://github.com/rxhanson/Rectangle). Homebrew: `brew install --cask rectangle`.
- **[Swivora](https://swivora.app/)** — Switcher and dashboard that lives at the screen edges: slide to the left edge for every open app, window and browser tab, and to the right edge for your day (AI usage, activity, calendar, music), plus a Library window for workspaces, pinned items and recents, and an ⌥+Tab quick switch. macOS 13+ (Apple silicon and Intel) and Windows 10/11. **Paid:** $12.99 one-time (one Mac + one PC). Download from the site.
- **[Open Mission Control](https://github.com/nohackjustnoobb/OpenMissionControl)** — Free, open-source (GPL-3.0) alternative to Mission Control Plus: adds controls to each window in macOS Mission Control to close, minimize or zoom it, with keyboard shortcuts and configurable right- and middle-click actions. macOS 12+; the v1.2.2 update feed lists Apple silicon (arm64) as a requirement. Needs Accessibility permission (Device Control and Data Access or System & App Protection Override on newer macOS). Ad hoc signed and not notarized: the Homebrew cask removes the download quarantine flag, and a manual install may require you to remove it yourself. Install from the author's tap: `brew install --cask nohackjustnoobb/tap/openmissioncontrol`.
- **[rustyfiles](https://rustyfiles.com/)** — Free, open-source (MIT) file manager written in Rust that never waits on the disk: tabs, dual panes, archives that open like folders, and a preview on Space; a File Explorer and Finder alternative. Windows, plus a macOS 26 beta (Apple silicon and Intel). Repo: [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles). Download (macOS beta): [rustyfiles-mac.dmg](https://github.com/gelenmedya/rustyfiles/releases/latest/download/rustyfiles-mac.dmg). Also see Windows notes.
- **[OpenBar](https://margbug01.github.io/OpenBar/)** (formerly Candle) — Free, open-source (MIT) native desktop charting app and TradingView alternative, written in Go: crypto, futures, forex and stocks from public data, with no login or API key for public charts. Includes Pine Script v5/v6 indicators and backtesting, multi-chart layouts, price alerts, bar replay with paper trading, and an optional local API for AI agents. Independent of TradingView. Repo: [margbug01/OpenBar](https://github.com/margbug01/OpenBar). macOS 13+ (Apple silicon and Intel). Download from [releases](https://github.com/margbug01/OpenBar/releases/latest) (the macOS `-arm64.dmg` or `-amd64.dmg`). The app is not code-signed: on first launch, allow it under System Settings → Privacy & Security → Open Anyway. Also see Windows notes.
- **[HyprMac](https://hyprmac.app/)** — Free, open-source (MIT) keyboard-driven tiling window manager for macOS, inspired by Hyprland: automatic dwindle layout and ten workspaces, using Caps Lock by default; System Integrity Protection stays on. macOS 13+, Apple silicon and Intel; requires Accessibility permission. Repo: [zacharytgray/HyprMac](https://github.com/zacharytgray/HyprMac). Homebrew: `brew install --cask hyprmac`.

## Networking

- **[net-merge](https://github.com/net-merge/net-merge)** — Use Wi-Fi, Ethernet, and phone hotspots at the same time (per-connection load balancing; no account, no VPN). macOS, Windows, Linux, and Android. Site: [net-merge.org](https://net-merge.org). Install (macOS/Linux): `curl -fsSL https://raw.githubusercontent.com/net-merge/net-merge/main/install.sh | sh`. Or Homebrew tap: `brew install net-merge/tap/net-merge && sudo "$(brew --prefix)/bin/net-merge" install && net-merge tray`. Also see Windows notes.

## Live TV

- **[iptv-org/iptv](https://github.com/iptv-org/iptv)** — Free, public-domain (Unlicense) collection of publicly available free-to-air IPTV channels from around the world. Open the playlist `https://iptv-org.github.io/iptv/index.m3u` as a network stream in VLC; [playlists by country or category](https://github.com/iptv-org/iptv/blob/master/docs/en/playlists.md) are also available. Works with live-streaming players on macOS, Windows, Linux, mobile devices and TVs. The project does not host video; it only links to streams that are already public, and channel availability varies. Site: [iptv-org.github.io](https://iptv-org.github.io).

## Smart TV

- **[CleanYourTV](https://github.com/Gathin23/cleanyourtv)** — Debloat Android / Google / Fire TV over Wi‑Fi (ADB) and get an Apple TV–style home; no root, reversible. Site: [cleanyour.tv](https://cleanyour.tv).
- **[SmartTube](https://smarttubeapp.github.io)** — Free, open-source, ad-free media client for Android TV, Google TV, and older Fire TV devices (not LG webOS or Samsung Tizen), with SponsorBlock; no Google Services required. Download the APK only from the official GitHub releases or the official site; copies from app stores, APK sites, or blogs may contain malware or ads. On the TV, the Downloader app can fetch it with code `28544` (stable) or `79015` (beta). Repo: [github.com/yuliskov/SmartTube](https://github.com/yuliskov/SmartTube).
- **[youtube-webos](https://github.com/webosbrew/youtube-webos)** — YouTube app for LG webOS TVs with ad blocking and SponsorBlock. Uninstall the official YouTube app first. Install it from the webOS Homebrew Channel (listed in the official webOS Brew repository) or with webOS Dev Manager using a pre-built `.ipk` from Releases (Dev Manager works with a Developer Mode–enabled or rooted TV).

