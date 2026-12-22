# User Modules

_Generated from `modules/user/`. Do not edit this page by hand._

Enable options are declared per module; set them under `systemSettings.<name>.enable` or `userSettings.<name>.enable` in the host configuration.

## Contents

- [ai](#ai): 2 modules
- [browser](#browser): 1 module
- [cli](#cli): 4 modules
- [communication](#communication): 1 module
- [desktop](#desktop): 10 modules
- [desktop/noctalia](#desktopnoctalia): 2 modules
- [dev](#dev): 1 module
- [editors](#editors): 3 modules
- [files](#files): 3 modules
- [files/rclone](#filesrclone): 3 modules
- [media](#media): 3 modules
- [office](#office): 1 module
- [shell](#shell): 2 modules
- [terminal](#terminal): 2 modules
- [theme](#theme): 3 modules

## ai

### `modules/user/ai/antigravity-cli.nix`

Google Antigravity CLI coding agent.

| Option | Description |
|---|---|
| `userSettings.programs.antigravity-cli.commands` | Extra custom commands (/commit, /commit-pt, etc.). |
| `userSettings.programs.antigravity-cli.commands.description` | One-line description for the command. |
| `userSettings.programs.antigravity-cli.commands.prompt` | Prompt executed when the command is run. |
| `userSettings.programs.antigravity-cli.context` | Global context for Antigravity CLI (~/.gemini/AGENTS.md / GEMINI.md). |
| `userSettings.programs.antigravity-cli.defaultModel` | Default model for Antigravity CLI (exported as GEMINI_MODEL). |
| `userSettings.programs.antigravity-cli.enable` | Google Antigravity CLI |
| `userSettings.programs.antigravity-cli.extraPackages` | Additional packages appended to the default CLI deps exposed to Antigravity CLI. |
| `userSettings.programs.antigravity-cli.mcpServers` | MCP servers configuration written to ~/.gemini/config/mcp_config.json. |
| `userSettings.programs.antigravity-cli.mutableSettings` | Whether to merge settings and MCP servers into writable files at activation. |
| `userSettings.programs.antigravity-cli.package` | Package to use for Antigravity CLI. Defaults to inputs.antigravity-nix or pkgs.antigravity-cli. |
| `userSettings.programs.antigravity-cli.permissions` | Extra permissions merged with the defaults. |
| `userSettings.programs.antigravity-cli.permissions.allow` | Extra permissions to allow without prompting. |
| `userSettings.programs.antigravity-cli.permissions.ask` | Extra permissions to ask before executing. |
| `userSettings.programs.antigravity-cli.permissions.deny` | Extra permissions to deny. |
| `userSettings.programs.antigravity-cli.settings` | Extra settings merged over the recommended antigravity-cli defaults (settings.json). |
| `userSettings.programs.antigravity-cli.skills` | Extra skills merged over the defaults (i-have-adhd, frontend-design). |

**Packages:** `antigravity-cli`, `git`

### `modules/user/ai/opencode.nix`

OpenCode AI coding agent.

| Option | Description |
|---|---|
| `userSettings.programs.opencode.agents` | Extra agents merged over the defaults (YOLOOO: build without permission prompts). Accepts inline Markdown agent content or a path to an agent file/directory. |
| `userSettings.programs.opencode.cli` | CLI-specific config (OpenCode 2 cli.json): terminal client settings (theme, keybinds, attention). |
| `userSettings.programs.opencode.commands` | Extra commands merged over the defaults (/commit, /commit-pt, /i-have-adhd). Accepts inline content or a path to a command file. |
| `userSettings.programs.opencode.context` | Global context for OpenCode (AGENTS.md). Empty by default. |
| `userSettings.programs.opencode.enable` | OpenCode AI coding agent. |
| `userSettings.programs.opencode.extraPackages` | Additional packages appended to the default CLI deps exposed to OpenCode. |
| `userSettings.programs.opencode.geminiApiKeyFile` | Absolute path to a file containing the Google Gemini API key. OpenCode reads this file at runtime via `{file:...}` substitution. Defaults to the symlink created by agenix for `secrets/gemini-api-key.age`. |
| `userSettings.programs.opencode.iHaveAdhdAlwaysOn` | Inject the i-have-adhd ruleset on every turn via ~/.config/opencode/.i-have-adhd-always (requires the upstream plugin). Per-session opt-out still works with "stop adhd mode" / "normal mode". Set to false and rebuild to disable permanently. |
| `userSettings.programs.opencode.openrouterApiKeyFile` | Absolute path to a file containing the OpenRouter API key. OpenCode reads this file at runtime via `{file:...}` substitution, so the key itself is never written to the Home Manager config (and never ends up in the Nix store / published cache). Defaults to the stable symlink created by agenix for `secrets/openrouter-api-key.age`. |
| `userSettings.programs.opencode.settings` | Extra settings merged over the recommended opencode defaults (opencode.json). |
| `userSettings.programs.opencode.skills` | Extra skills merged over the defaults (i-have-adhd, frontend-design). Accepts inline SKILL.md content or a path to a skill file/directory. |
| `userSettings.programs.opencode.useOllama` | Ollama (local) provider for OpenCode |

**Packages:** `git`

## browser

### `modules/user/browser/zen-browser.nix`

Zen Browser (Twilight channel).

| Option | Description |
|---|---|
| `userSettings.programs.zen-browser.enable` | Zen Browser |
| `userSettings.programs.zen-browser.uiScale` | Zen UI + web content scale via layout.css.devPixelsPerPx. |

## cli

### `modules/user/cli/btop.nix`

btop enabled via user settings (binary installed system-wide).

| Option | Description |
|---|---|
| `userSettings.programs.btop.enable` | btop (system package + Stylix theme) |

**Enables:** `programs.btop`

### `modules/user/cli/fastfetch.nix`

System info display, themed with the Stylix palette.

| Option | Description |
|---|---|
| `userSettings.programs.fastfetch.enable` | fastfetch: System info display, themed with the Stylix palette. |

### `modules/user/cli/ffmpeg.nix`

ffmpeg, multimedia processing CLI.

| Option | Description |
|---|---|
| `userSettings.programs.ffmpeg.enable` | ffmpeg multimedia CLI |

**Packages:** `ffmpeg`

### `modules/user/cli/tesseract.nix`

tesseract, OCR engine CLI.

| Option | Description |
|---|---|
| `userSettings.programs.tesseract.enable` | tesseract OCR engine |

**Packages:** `tesseract`

## communication

### `modules/user/communication/vesktop.nix`

Vesktop, Discord client for Wayland (Vencord based).

| Option | Description |
|---|---|
| `userSettings.programs.vesktop.enable` | Vesktop (Discord) |

**Enables:** `programs.vesktop`

## desktop

### `modules/user/desktop/clipboard.nix`

Clipboard: cliphist + wl-clip-persist + wl-clipboard.

| Option | Description |
|---|---|
| `userSettings.programs.clipboard.enable` | clipboard (cliphist + wl-clip-persist + wl-clipboard) |

**Packages:** `cliphist`, `wl-clip-persist`, `wl-clipboard`

### `modules/user/desktop/grim.nix`

grim, screenshot utility for Wayland.

| Option | Description |
|---|---|
| `userSettings.programs.grim.enable` | grim (Wayland screenshot utility) |

**Packages:** `grim`

### `modules/user/desktop/hydra.nix`

Hydra Launcher: game launcher with an embedded BitTorrent client (native + Proton games).

| Option | Description |
|---|---|
| `userSettings.programs.hydra.enable` | Hydra Launcher |

**Packages:** `hydralauncher`

### `modules/user/desktop/hyprland.nix`

Hyprland compositor dotfiles.

| Option | Description |
|---|---|
| `userSettings.programs.hyprland.enable` | hyprland dotfiles |

**Packages:** `hyprland`, `xhost`

### `modules/user/desktop/hyprpicker.nix`

hyprpicker, screen colour picker.

| Option | Description |
|---|---|
| `userSettings.programs.hyprpicker.enable` | hyprpicker (screen colour picker) |

**Packages:** `hyprpicker`

### `modules/user/desktop/keyring.nix`

Keyring (gnome-keyring) + libnotify.

| Option | Description |
|---|---|
| `userSettings.programs.keyring.enable` | keyring (gnome-keyring) + libnotify |

**Packages:** `gnome-keyring`, `libnotify`

### `modules/user/desktop/nwg-displays.nix`

nwg-displays, GUI output management (monitor layout).

| Option | Description |
|---|---|
| `userSettings.programs.nwg-displays.enable` | nwg-displays (monitor layout GUI) |

**Packages:** `nwg-displays`

### `modules/user/desktop/slurp.nix`

slurp, region selector for Wayland.

| Option | Description |
|---|---|
| `userSettings.programs.slurp.enable` | slurp (Wayland region selector) |

**Packages:** `slurp`

### `modules/user/desktop/wl-screenrec.nix`

wl-screenrec, high-performance Wayland screen recorder (screencopy, rootless).

| Option | Description |
|---|---|
| `userSettings.programs.wl-screenrec.enable` | wl-screenrec (Wayland screen recorder) |

**Packages:** `wl-screenrec`

### `modules/user/desktop/xdg.nix`

Default applications by MIME type and XDG user directories.

| Option | Description |
|---|---|
| `userSettings.xdg.enable` | xdg default applications and user dirs |

## desktop/noctalia

### `modules/user/desktop/noctalia/noctalia.nix`

Noctalia v5 desktop shell.

| Option | Description |
|---|---|
| `userSettings.programs.noctalia.enable` | Noctalia v5 desktop shell |
| `userSettings.programs.noctalia.plugins.caffeinatePlus.enable` | Caffeinate Plus plugin (timed caffeine sessions with a bar countdown). |
| `userSettings.programs.noctalia.plugins.caffeinatePlus.scrollStepMinutes` | Minutes added/removed per scroll step on the Caffeinate Plus bar widget. |
| `userSettings.programs.noctalia.plugins.colorPicker.enable` | Color picker plugin. |
| `userSettings.programs.noctalia.plugins.ideapadConservation.enable` | IdeaPad Conservation Mode plugin (control Lenovo battery conservation mode from the Control Center). |
| `userSettings.programs.noctalia.plugins.ocr.enable` | OCR plugin (grab text from the screen). |
| `userSettings.programs.noctalia.plugins.protonVpn.enable` | NoctaProton VPN plugin (controls Proton VPN from the bar). |
| `userSettings.programs.noctalia.plugins.regionRecorder.enable` | Region screen recorder plugin. |

### `modules/user/desktop/noctalia/session.nix`

Session panel: the default actions plus Hibernate.

## dev

### `modules/user/dev/git.nix`

Git, Delta and SSH configuration.

| Option | Description |
|---|---|
| `userSettings.programs.git.email` | Git author email |
| `userSettings.programs.git.enable` | git config |
| `userSettings.programs.git.name` | Git author name |

## editors

### `modules/user/editors/micro.nix`

Micro terminal text editor.

| Option | Description |
|---|---|
| `userSettings.programs.micro.enable` | micro editor |

**Packages:** `micro`

### `modules/user/editors/neovim.nix`

Neovim: telescope + treesitter + LSP (nil, lua), neo-tree, nvim-cmp, Stylix themed.

| Option | Description |
|---|---|
| `userSettings.programs.neovim.enable` | neovim editor |

**Packages:** `alejandra`, `bash-language-server`, `cmp-buffer`, `cmp-nvim-lsp`, `cmp-path`, `cmp_luasnip`, `fd`, `lua-language-server`, `luasnip`, `neo-tree-nvim`, `nil`, `nvim-cmp` … (+9)

### `modules/user/editors/vscode.nix`

VSCode (FHS build) GUI editor.

| Option | Description |
|---|---|
| `userSettings.programs.vscode.enable` | VSCode GUI editor |

**Packages:** `vscode-fhs`

## files

### `modules/user/files/baobab.nix`

Baobab (GNOME) disk usage analyzer.

| Option | Description |
|---|---|
| `userSettings.programs.baobab.enable` | Baobab disk usage analyzer |

**Packages:** `baobab`

### `modules/user/files/nautilus.nix`

GNOME Nautilus file manager.

| Option | Description |
|---|---|
| `userSettings.programs.nautilus.enable` | Nautilus file manager |

**Packages:** `nautilus`

### `modules/user/files/yazi.nix`

Yazi terminal file manager.

| Option | Description |
|---|---|
| `userSettings.programs.yazi.enable` | yazi terminal file manager |

## files/rclone

### `modules/user/files/rclone/catalog.nix`

Catalogue of known remotes: type, client_id and .age files per remote. Defined in config (priority 100) so it merges equal-to-equal with remotes.* from configuration.nix (enable / mountPoint on top). New remote: add the block here + a line in agenix-rules.nix (repo root).

### `modules/user/files/rclone/options.nix`

Options for userSettings.programs.rclone. enable/mountPoint are set in the host configuration.nix, config/secrets live in catalog.nix, default.nix consumes both.

| Option | Description |
|---|---|
| `userSettings.programs.rclone.enable` | rclone (cloud remotes + auto-mount) |
| `userSettings.programs.rclone.remotes` | Declarative rclone remotes. Known remotes ship pre-configured in the catalogue (catalog.nix); configuration.nix only enables each remote and picks its mountPoint. |
| `userSettings.programs.rclone.remotes.config` | Non-secret remote config (type, scope, host, ...). Keys follow rclone naming: hyphens → underscores, lowercase. |
| `userSettings.programs.rclone.remotes.enable` | this remote (disabled by default) |
| `userSettings.programs.rclone.remotes.hardening.enable` | Apply conservative systemd hardening to rclone mount user services. Keeps FUSE mount/network/home access working while reducing kernel, privilege-escalation and writable filesystem surface. |
| `userSettings.programs.rclone.remotes.mountOptions` | Extra rclone mount flags (Home Manager applies cache defaults). Set in configuration.nix only if the defaults are not enough. |
| `userSettings.programs.rclone.remotes.mountPoint` | If set (and enable = true), auto-mount the root of this remote to this path via a systemd user service on login. null = remote only appears in rclone.conf (no auto-mount). |
| `userSettings.programs.rclone.remotes.secrets` | Mapping of rclone config key → path to the encrypted .age file. Registered as agenix secret \<basename\> (see default.nix) and resolved to ${XDG_RUNTIME_DIR}/agenix/\<basename\>. |
| `userSettings.programs.rclone.remotes.service.restartSec` | Seconds to wait before restarting a failed rclone mount user service (RestartSec). |
| `userSettings.programs.rclone.remotes.service.timeoutStopSec` | Seconds before systemd force-stops a hanging rclone mount user service (TimeoutStopSec). |

### `modules/user/files/rclone/rclone.nix`

Rclone: declarative remotes + auto-mounts with agenix-managed credentials.

**Packages:** `rclone`

## media

### `modules/user/media/loupe.nix`

Loupe (GNOME) image viewer.

| Option | Description |
|---|---|
| `userSettings.programs.loupe.enable` | Loupe image viewer |

**Packages:** `loupe`

### `modules/user/media/mpv.nix`

mpv video/audio player (Wayland + VA-API, uosc UI, MPRIS for Noctalia bar).

| Option | Description |
|---|---|
| `userSettings.programs.mpv.enable` | mpv media player |

**Packages:** `mpris`, `playerctl`, `thumbfast`, `uosc`, `yt-dlp`

### `modules/user/media/pavucontrol.nix`

Pavucontrol PulseAudio volume control.

| Option | Description |
|---|---|
| `userSettings.programs.pavucontrol.enable` | pavucontrol volume mixer |

**Packages:** `pavucontrol`

## office

### `modules/user/office/onlyoffice.nix`

OnlyOffice editors (Onlyoffice Desktopeditors).

| Option | Description |
|---|---|
| `userSettings.programs.onlyoffice.enable` | OnlyOffice editors |

**Packages:** `onlyoffice-desktopeditors`

## shell

### `modules/user/shell/direnv.nix`

Direnv: loads per-project environments (e.g. nix develop) into the current shell.

| Option | Description |
|---|---|
| `userSettings.programs.direnv.enable` | Direnv: loads per-project environments (e.g. nix develop) into the current shell. |

### `modules/user/shell/shell.nix`

Shell configuration: zsh + starship + eza + ripgrep + fzf.

| Option | Description |
|---|---|
| `userSettings.shell.enable` | zsh shell config |

**Enables:** `programs.ripgrep`

## terminal

### `modules/user/terminal/ghostty.nix`

Ghostty terminal emulator.

| Option | Description |
|---|---|
| `userSettings.programs.ghostty.enable` | Ghostty terminal |

### `modules/user/terminal/tmux.nix`

Tmux: persistent terminal sessions (survive window close and SSH drops).

| Option | Description |
|---|---|
| `userSettings.programs.tmux.enable` | tmux (persistent terminal multiplexer) |

**Packages:** `continuum`, `prefix-highlight`, `resurrect`, `sensible`, `tmux-which-key`, `yank`

## theme

### `modules/user/theme/settings.nix`

Core user-module options shared across home-manager modules.

| Option | Description |
|---|---|
| `userSettings.name` | Home-manager username |

### `modules/user/theme/stylix.nix`

Stylix user theming from a fixed base16 scheme (shared, see lib/nix/stylix-theme.nix).

| Option | Description |
|---|---|
| `userSettings.stylix.enable` | Stylix theming (fixed palette) |

**Packages:** `bibata-cursors`

### `modules/user/theme/wallpapers.nix`

Deploy repo-managed wallpapers into ~/Pictures/Wallpapers.

| Option | Description |
|---|---|
| `userSettings.wallpapers.enable` | deploy wallpapers from nixdots to ~/Pictures/Wallpapers |


---

[← Home](Home)

_Generated automatically by `scripts/generate-wiki.sh`; do not edit manually._
