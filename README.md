# Dotfiles

A collection of configuration files for a modern, aesthetic, and productive **Arch Linux** desktop running **Hyprland** (Wayland) with **Waybar**. All configs are symlinked into `~/.config` via GNU Stow.

## 🚀 Stack

| Layer             | Application                                                                                                                                   |
| :---------------- | :-------------------------------------------------------------------------------------------------------------------------------------------- |
| **Compositor**    | [Hyprland](https://hyprland.org/) (Wayland, dwindle layout)                                                                                   |
| **Bar**           | [Waybar](https://github.com/Alexays/Waybar) (modular, Nerd Font icons)                                                                        |
| **Terminal**      | [Kitty](https://sw.kovidgoyal.net/kitty/) (Catppuccin Mocha)                                                                                  |
| **Shell**         | [Zsh](https://www.zsh.org/) + [Starship](https://starship.rs/) prompt                                                                         |
| **Multiplexer**   | [Tmux](https://github.com/tmux/tmux) + [TPM](https://github.com/tmux-plugins/tpm) · [Herdr](https://herdr.dev) (modern workspace/multiplexer) |
| **Launcher**      | [Walker](https://github.com/abenz1267/walker) + [Elephant](https://github.com/abenz1267/elephant) (data provider service)                     |
| **File Manager**  | [Yazi](https://yazi-rs.github.io/) (terminal) + Nautilus (GUI)                                                                                |
| **Git / Docker**  | [Lazygit](https://github.com/jesseduffield/lazygit) + [Lazydocker](https://github.com/jesseduffield/lazydocker) (TUI, Catppuccin-themed)       |
| **Notifications** | [SwayNC](https://github.com/ErikReider/SwayNotificationCenter) + [SwayOSD](https://github.com/ErikReider/SwayOSD) (volume/brightness OSD)   |
| **Screen Lock**   | [Hyprlock](https://github.com/hyprwm/hyprlock) (blurred current wallpaper, profile pic, clock/date)                                           |
| **Idle Daemon**   | [Hypridle](https://github.com/hyprwm/hypridle)                                                                                                |
| **Power Menu**    | [Wlogout](https://github.com/ArtsyMacaw/wlogout) (lock/hibernate/logout/shutdown/suspend/reboot)                                              |
| **Calendar**      | [Calcure](https://github.com/anufrievroman/calcure) (terminal calendar/journal, bound to `$mod+C`)                                            |
| **Wallpaper**     | [Hyprpaper](https://github.com/hyprwm/hyprpaper) + [Waypaper](https://github.com/anufrievroman/waypaper) (GUI picker)                         |
| **Audio / EQ**    | PipeWire/WirePlumber/PulseAudio + [EasyEffects](https://github.com/wwmm/easyeffects)                                                          |
| **System Info**   | [Fastfetch](https://github.com/fastfetch-cli/fastfetch)                                                                                       |

## 📦 Tracked Configurations

Everything below lives in this repo and is applied via `stow .`:

- **`.config/hypr/`** — `hyprland.lua` (real entrypoint) + `hyprland.conf` (legacy fallback), `monitors.lua`/`workspaces.lua` split config, `hypridle.conf`, `hyprlock.conf`, `hyprpaper.conf`
- **`.config/hyprlock/`** — `colors.conf` (Catppuccin palette) + `layout.conf` (wallpaper/clock/profile-pic layout)
- **`.config/waybar/`** — `config.jsonc` + auto-loading `modules/*.jsonc`, styling split into `tokens/*.css`
- **`.config/kitty/`** — `kitty.conf` + `current-theme.conf` (Catppuccin Mocha) + `dark-theme.auto.conf`
- **`.config/walker/`** — app launcher `config.toml` (theme `06_raycasttheme`) + 22 CSS themes under `themes/`
- **`.config/yazi/`** — Catppuccin-mocha `theme.toml`
- **`.config/calcure/`** — `config.ini` + CSV data files (`events.csv`, `tasks.csv`)
- **`.config/wlogout/`** — power menu `layout` + `style.css`
- **`.config/easyeffects/`** — EQ/limiter/etc presets under `db/`
- **`.config/fastfetch/`** — `config.jsonc`
- **`.config/herdr/`** — `config.toml` (prefix `ctrl+s`, tmux-style bindings)
- **`.config/waypaper/`** — `config.ini` (hyprpaper backend, `update-wallpaper` post-hook)
- **`.config/lazygit/`** — `config.yml` (Catppuccin Mocha borders/selection)
- **`.config/lazydocker/`** — `config.yml`
- **`.local/scripts/`** — `screenshot`, `screen-recorder-toggle`, `battery-notify`, `tmux-sessionizer`, `herdr-sessionizer`, `update-wallpaper` (on `$PATH`)
- **dotfiles** — `.zshrc`, `.bashrc`, `.tmux.conf`, `.gitignore` (ignores `AGENTS.md`, logs, `current_wallpaper`)

## 📁 Structure

```text
.
├── .config/
│   ├── calcure/        # Terminal calendar & journal (config + data)
│   ├── easyeffects/    # Audio presets (EQ, limiter, etc.)
│   ├── fastfetch/      # System info
│   ├── herdr/          # Modern multiplexer / agent workspaces
│   ├── hypr/           # Hyprland config (lua entrypoint + monitors/workspaces)
│   ├── hyprlock/       # Lock layout + colors
│   ├── kitty/          # Terminal config & Catppuccin theme
│   ├── lazydocker/     # Docker TUI config
│   ├── lazygit/        # Git TUI config
│   ├── walker/         # Application launcher (config + 22 themes)
│   ├── waybar/         # Modular status bar (modules/ + tokens/)
│   ├── waypaper/       # Wallpaper GUI config
│   ├── wlogout/        # Power menu (layout + style)
│   └── yazi/           # Terminal file manager theme
├── .local/scripts/     # Custom utility scripts
├── .tmux.conf          # Tmux config (TPM, Catppuccin)
├── .zshrc              # Zsh shell configuration
└── .bashrc             # Bash fallback configuration
```

## 🧩 Dependencies

### Core packages (config-tracked apps)

| Package               | Purpose                                               |
| :-------------------- | :---------------------------------------------------- |
| `hyprland`            | Wayland compositor                                    |
| `waybar`              | Status bar                                            |
| `kitty`               | Terminal emulator                                     |
| `brave`               | Default browser (`$mod+Shift+Return`)                 |
| `walker` + `elephant` | Application launcher + shared data provider           |
| `yazi`                | Terminal file manager                                 |
| `hyprlock`            | Screen locker                                         |
| `hypridle`            | Idle / auto-lock daemon                               |
| `hyprpaper`           | Wallpaper daemon                                      |
| `waypaper`            | Wallpaper GUI picker                                  |
| `wlogout`             | Power menu (logout/shutdown/suspend/reboot/hibernate) |
| `calcure`             | Terminal calendar & journal                           |
| `swayosd`             | Volume / brightness on-screen display                 |
| `cliphist`            | Clipboard history (`$mod+V`)                          |
| `lazygit`             | Git TUI                                               |
| `lazydocker`          | Docker TUI (`$mod+Shift+D`)                           |
| `nwg-displays`        | Display/portrait config GUI (`$mod+ALT+D`)            |
| `obsidian`            | Markdown notes                                        |
| `easyeffects`         | Audio equalizer / effects                             |
| `fastfetch`           | System info fetching                                  |
| `herdr`               | Workspace / agent terminal multiplexer                |
| `zsh` + `starship`    | Shell + prompt                                        |
| `tmux` + `tpm`        | Terminal multiplexer + plugin manager                 |
| `nautilus`            | GUI file manager                                      |

### Runtime tools referenced by the configs

Many configs and scripts call out to these binaries on the live machine:

| Package                                   | Used by                                                        |
| :---------------------------------------- | :------------------------------------------------------------- |
| `swaync` / `swaync-client`                | Notifications (Waybar tray + notifications)                    |
| `nm-applet` / `nmcli`                     | Network applet (autostart, Waybar network)                     |
| `blueman` / `rfkill`                      | Bluetooth manager (Waybar)                                     |
| `pipewire` / `wireplumber` / `pulseaudio` | Audio (Waybar `pulseaudio`, SwayOSD, media keys)               |
| `pavucontrol`                             | Audio mixer (Waybar audio on-click)                            |
| `playerctl`                               | Media controls                                                 |
| `brightnessctl`                           | Backlight fallback + Waybar slider                             |
| `cliphist` + `wl-paste`                   | Clipboard history (`$mod+V`) and clipboard watching            |
| `hyprshot`                                | Screenshots                                                    |
| `grim` + `slurp` + `wl-copy`              | Screenshot/recording script capture/copy                       |
| `satty`                                   | Screenshot annotation (region/output)                          |
| `wf-recorder` + `pw-loopback` + `pactl`   | Screen/audio recording toggle                                  |
| `hyprpicker`                              | Color picker (`$mod+P`)                                        |
| `hyprshutdown`                            | Graceful session exit (used by wlogout logout/shutdown/reboot) |
| `hyprpolkitagent`                         | Polkit auth agent (autostart)                                  |
| `power-profiles-daemon`                   | Power profiler (Waybar)                                        |
| `zoxide`                                  | Smart `cd` (`.zshrc`)                                          |
| `fzf`                                     | Fuzzy finding (sessionizer scripts)                            |
| `xclip`                                   | Clipboard in tmux copy mode                                    |
| `jq`                                      | JSON parsing (sessionizer scripts)                             |

### Fonts & icons

- **JetBrainsMono Nerd Font** — required across Waybar, Kitty, Walker, Hyprlock
- **SF Pro Display** — used by the Hyprlock date label
- **Tela-circle-dark** / **Tela-circle** — icon theme SVGs referenced by the Waybar tray

### Zsh plugins (sourced from `~/.zsh/`)

- `zsh-autosuggestions`
- `fast-syntax-highlighting`
- `zsh-autocomplete`

### Tmux plugins (via TPM, `~/.tmux/plugins/`)

- `tpm`
- `tmux-sensible`
- `catppuccin/tmux` (flavor `mocha`)
- `tmux-cpu`
- `tmux-battery`

## 🛠️ Installation

Designed for **Arch Linux**. Install the core packages listed above, then:

```bash
# Clone to your home directory
git clone https://github.com/AhmadAbdelrazik/dotfiles ~/.dotfiles
cd ~/.dotfiles

# Symlink everything into place with GNU Stow
stow .
```

On the live machine, edits made here apply through the symlinks — restart Waybar (`killall waybar; waybar`) or Hyprland to verify.

## ✨ Features

- **Modular Waybar** — module definitions auto-load per-file from `modules/*.jsonc`; add a module by creating a file and referencing its id in `config.jsonc`. Styling lives in `tokens/`.
- **Hyprland Lua config** — `hyprland.lua` is the live entrypoint (Hyprland 0.55+); `hyprland.conf` is kept as a legacy fallback, and monitors/workspaces are split into `monitors.lua` / `workspaces.lua`.
- **Lock screen** — single Hyprlock layout (`hyprlock.conf` → `colors.conf` + `layout.conf`) showing a blurred version of the current wallpaper, profile photo, clock/date, and keyboard layout.
- **Walker launcher** — powered by the Elephant data-provider service; prefixes for quickly scoping searches (`;` providers, `>` runner, `/` files, `.` symbols, `!` todo, `%` bookmarks, `=` calc, `@` web search, `:` clipboard, `$` windows). Ships with 22 selectable themes (current: `06_raycasttheme`).
- **Herdr + tmux-sessionizer** — rapid project switching into either a Herdr workspace (`herdr-sessionizer`, bound to `Ctrl+F` in zsh) or a tmux session (`tmux-sessionizer`, bound to `prefix + f`).
- **Docker TUI** — Lazydocker in Kitty, bound to `$mod+Shift+D`.
- **Screen recording** — `screen-recorder-toggle` (bound to `$mod+Print`) records with `wf-recorder`, letting you choose PC/mic/no audio.
- **Clipboard history** — `cliphist` captures text and images; `$mod+V` opens Walker scoped to the clipboard provider.
- **Wallpaper pipeline** — Waypaper picks a wallpaper for Hyprpaper and rewrites `~/.config/hypr/current_wallpaper`, which Hyprlock uses as its blurred background.
- **Theming** — Catppuccin Mocha throughout (Waybar, Kitty, Walker, Yazi, Tmux, Hyprlock, Calcure, Lazygit).
- **Battery notifications** — `battery-notify` monitors charge and warns at 25% / 10%.

## ⌨️ Keybindings

`$mod` = `SUPER` (Windows key)

### General

- `$mod + Return` — Terminal (Kitty)
- `$mod + Shift + Return` — Browser (Brave)
- `$mod + Ctrl + Return` — Browser incognito (Brave)
- `$mod + Q` / `Shift + Q` — Close active window
- `$mod + Space` — Application launcher (Walker)
- `$mod + Shift + F` — File manager (Nautilus)
- `$mod + C` — Calendar (Calcure in Kitty)
- `$mod + ALT + D` — Display / monitor settings (nwg-displays)
- `$mod + O` — Obsidian (Markdown notes)
- `$mod + Shift + D` — Docker TUI (Lazydocker in Kitty)
- `$mod + T` — Toggle floating
- `$mod + R` — Resize mode (arrow keys)
- `$mod + F` — Toggle fullscreen
- `$mod + Escape` — Toggle power menu (wlogout)
- `$mod + P` — Color picker (`-f hex`); `$mod + Shift + P` → `-f hsl`
- `$mod + V` — Clipboard history (cliphist → Walker)
- `$mod + CTRL + L` — Lock screen (Hyprlock)

### Window management

- `$mod + H/L/K/J` (or arrows) — Move focus (left/right/up/down)
- `$mod + Shift + H/L/K/J` (or arrows) — Move window
- `$mod + 1-0` — Switch to workspace 1-10
- `$mod + Shift + 1-0` — Move window to workspace
- `$mod + CTRL + 1-0` — Move window to workspace without switching
- `$mod + S` — Toggle special (scratchpad) workspace
- `$mod + Shift + S` — Move active window to special (scratchpad) workspace
- `$mod + mouse_down` / `mouse_up` — Scroll through workspaces
- `$mod + left-click` / `right-click` — Drag / resize window

### Media & system

- `Print` — Screenshot region; `Shift + Print` — output (via `hyprshot` → `satty`)
- `$mod + Print` — Screen recording toggle
- `$mod + N` — Toggle notifications; `$mod + Shift + N` — clear; `$mod + Ctrl + N` — toggle DND
- `XF86AudioRaiseVolume` / `Lower` / `Mute` — Volume (via `swayosd-client`)
- `XF86MicMute` — Microphone mute toggle
- `XF86MonBrightnessUp` / `Down` — Brightness (via `swayosd-client`)
- `XF86AudioNext` / `Play` / `Pause` / `Prev` — Media (via `playerctl`)

### Productivity (shell)

- `Ctrl + F` — `herdr-sessionizer` (opens a Herdr workspace for a project)
- `prefix + f` — `tmux-sessionizer` inside tmux (prefix is `Ctrl + S`)
- `Ctrl + Space` — accept zsh autosuggestion
- `Ctrl + Left/Right` — word jump in Kitty/Zsh

---

_Maintained by abdelrazik._
