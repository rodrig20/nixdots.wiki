# System Modules

_Generated from `modules/system/`. Do not edit this page by hand._

Enable options are declared per module; set them under `systemSettings.<name>.enable` or `userSettings.<name>.enable` in the host configuration.

## Contents

- [audio](#audio): 1 module
- [base](#base): 2 modules
- [boot](#boot): 2 modules
- [cli](#cli): 10 modules
- [desktop](#desktop): 2 modules
- [filesystem](#filesystem): 2 modules
- [fonts](#fonts): 1 module
- [locale](#locale): 1 module
- [networking](#networking): 3 modules
- [nix](#nix): 3 modules
- [security](#security): 2 modules
- [services](#services): 2 modules
- [storage](#storage): 2 modules
- [stylix](#stylix): 2 modules
- [users](#users): 2 modules
- [virtualisation](#virtualisation): 2 modules

## audio

### `modules/system/audio/audio.nix`

PipeWire audio stack.

| Option | Description |
|---|---|
| `systemSettings.audio.enable` | audio (PipeWire) |

**Enables:** `security.rtkit`

## base

### `modules/system/base/configuration.nix`

Shared base configuration for all hosts.

### `modules/system/base/install.nix`

Optional install helper exposed as a runnable app/script in the flake. It does NOT auto-run, it packages the repo's manual install flow into a single command with the required tools in PATH.

| Option | Description |
|---|---|
| `systemSettings.installTools.enable` | install helper tools (disko, sbctl, cryptsetup) in system PATH |

**Packages:** `cryptsetup`, `disko`, `gawk`, `jq`, `sbctl`

## boot

### `modules/system/boot/boot.nix`

Boot loader (systemd-boot unless Lanzaboote/Secure Boot replaces it), the kernel is chosen per host.

| Option | Description |
|---|---|
| `systemSettings.boot.enable` | silent boot (systemd-boot unless Secure Boot replaces it) |
| `systemSettings.boot.kernelPackages` | Kernel package set (`boot.kernelPackages`) used by this host. Leave as null to use the default NixOS kernel. |

**Enables:** `boot.loader.systemd-boot`

### `modules/system/boot/secureboot.nix`

UEFI Secure Boot via Lanzaboote (requires systemSettings.boot.enable).

One-time setup (keys are NOT created by Nix, they must exist before switch):

1. BIOS -> Secure Boot -> Clear keys / Setup Mode
2. sudo sbctl create-keys
3. sudo nixos-rebuild switch --flake /home/rodri/nixdots#\<host\>
4. sudo sbctl enroll-keys --microsoft
5. sbctl verify
6. BIOS -> Secure Boot -> Enabled (User mode)

Backup /var/lib/sbctl somewhere safe. Recovery if it breaks: BIOS -> Secure Boot -> Disabled.

Measured boot (optional, requires TPM2 + LUKS): enable `systemSettings.boot.secureboot.measuredBoot.enable`. After the first boot with Secure Boot active, enroll the TPM2 LUKS key against the pcrlock policy:

`sudo systemd-cryptenroll --wipe-slot=tpm2 --tpm2-device=auto \`

(add --tpm2-with-pin=true on attended machines.)

| Option | Description |
|---|---|
| `systemSettings.boot.secureboot.enable` | UEFI Secure Boot via Lanzaboote |
| `systemSettings.boot.secureboot.measuredBoot.enable` | measured boot via Lanzaboote + systemd-pcrlock (requires TPM2/LUKS and Secure Boot) |
| `systemSettings.boot.secureboot.measuredBoot.pcrs` | PCRs to lock via systemd-pcrlock (see Lanzaboote measured-boot docs). |

**Packages:** `sbctl`

## cli

### `modules/system/cli/btop.nix`

btop: interactive system/process monitor.

| Option | Description |
|---|---|
| `systemSettings.btop.enable` | btop (system monitor) |

**Packages:** `btop`

### `modules/system/cli/comma.nix`

comma: run nixpkgs binaries without installing them (`, <cmd>`).

| Option | Description |
|---|---|
| `systemSettings.comma.enable` | comma (run nixpkgs binaries without installing) |

**Enables:** `programs.nix-index-database.comma`

### `modules/system/cli/curl.nix`

Curl HTTP client.

| Option | Description |
|---|---|
| `systemSettings.curl.enable` | Curl HTTP client. |

**Packages:** `curl`

### `modules/system/cli/git.nix`

Git available system-wide (recovery TTY, admin).

| Option | Description |
|---|---|
| `systemSettings.git.enable` | git (system-wide) |

**Packages:** `git`

### `modules/system/cli/jq.nix`

jq: JSON parsing/transformation command-line tool.

| Option | Description |
|---|---|
| `systemSettings.jq.enable` | jq (JSON parsing) |

**Packages:** `jq`

### `modules/system/cli/pciutils.nix`

Hardware diagnosis tools: lspci, lsusb.

| Option | Description |
|---|---|
| `systemSettings.pciutils.enable` | pciutils + usbutils (lspci/lsusb) |

**Packages:** `pciutils`, `usbutils`

### `modules/system/cli/tldr.nix`

tldr: simplified, community-driven man pages.

| Option | Description |
|---|---|
| `systemSettings.tldr.enable` | tldr (simplified man pages) |

**Packages:** `tldr`

### `modules/system/cli/unzip.nix`

Archive extraction and creation: unzip, zip.

| Option | Description |
|---|---|
| `systemSettings.unzip.enable` | unzip + zip |

**Packages:** `unzip`, `zip`

### `modules/system/cli/vim.nix`

Vim system editor.

| Option | Description |
|---|---|
| `systemSettings.vim.enable` | Vim system editor. |

**Packages:** `vim`

### `modules/system/cli/wget.nix`

Wget download utility.

| Option | Description |
|---|---|
| `systemSettings.wget.enable` | Wget download utility. |

**Packages:** `wget`

## desktop

### `modules/system/desktop/desktop.nix`

Desktop environment: Hyprland (Wayland compositor) + GDM + portals.

| Option | Description |
|---|---|
| `systemSettings.desktop.enable` | desktop (Hyprland + GDM + portals) |

**Enables:** `security.polkit`, `services.gvfs`

**Packages:** `xdg-desktop-portal-gtk`

### `modules/system/desktop/gparted.nix`

| Option | Description |
|---|---|
| `systemSettings.gparted.enable` | GParted (Polkit-based launcher) |

**Packages:** `gparted`

## filesystem

### `modules/system/filesystem/btrfs.nix`

Btrfs mount options: compression and atime behaviour.

| Option | Description |
|---|---|
| `systemSettings.btrfs.enable` | btrfs mount options |

### `modules/system/filesystem/fuse.nix`

Allows --allow-other on FUSE mounts (writes user_allow_other to /etc/fuse.conf), without it fusermount rejects the flag.

| Option | Description |
|---|---|
| `systemSettings.fuse.allowOther` | user_allow_other in /etc/fuse.conf (--allow-other on FUSE mounts) |

## fonts

### `modules/system/fonts/fonts.nix`

Fonts: packages only, default font families are owned by Stylix (user module).

| Option | Description |
|---|---|
| `systemSettings.fonts.enable` | system font packages |

## locale

### `modules/system/locale/locale.nix`

English default locale with Portuguese regional settings and a Portuguese keyboard layout.

| Option | Description |
|---|---|
| `systemSettings.locale.enable` | PT/EN locale |

## networking

### `modules/system/networking/networking.nix`

Networking.

| Option | Description |
|---|---|
| `systemSettings.networking.enable` | networking (NetworkManager) |
| `systemSettings.networking.hostName` | Network hostname for this machine |

### `modules/system/networking/proton-vpn.nix`

Proton VPN CLI: official `protonvpn` client used by the NoctaProton VPN plugin.

| Option | Description |
|---|---|
| `systemSettings.networking.protonVpn.enable` | Proton VPN CLI (protonvpn) |

**Packages:** `proton-vpn-cli`

### `modules/system/networking/ssh.nix`

OpenSSH/SSH: optional client and/or server roles with hardened defaults.

| Option | Description |
|---|---|
| `systemSettings.ssh.client.enable` | SSH client (outbound SSH access to other hosts) |
| `systemSettings.ssh.client.startAgent` | Start ssh-agent for the user session. |
| `systemSettings.ssh.server.allowUsers` | Users allowed to log in via SSH. Empty list disables the AllowUsers restriction. |
| `systemSettings.ssh.server.enable` | OpenSSH server (inbound SSH access to this host) |
| `systemSettings.ssh.server.extraSettings` | Extra settings merged into services.openssh.settings. |
| `systemSettings.ssh.server.fail2ban.enable` | fail2ban protection for the SSH server |
| `systemSettings.ssh.server.openFirewall` | Open the SSH port in the firewall. |
| `systemSettings.ssh.server.passwordAuthentication` | Allow password authentication (prefer SSH keys). |
| `systemSettings.ssh.server.permitRootLogin` | Whether root can log in over SSH. |
| `systemSettings.ssh.server.port` | TCP port for the SSH server. |

## nix

### `modules/system/nix/nh.nix`

nh: Nix helper with pre-activation diffs and generation management.

| Option | Description |
|---|---|
| `systemSettings.nh.clean.enable` | periodic nh clean (replaces nix.gc.automatic) |
| `systemSettings.nh.enable` | nh (Nix helper) |
| `systemSettings.nh.flake` | Flake directory for NH_FLAKE (enables bare `nh os switch`). |

### `modules/system/nix/nix.nix`

Nix package manager settings: flakes, GC, store optimization.

| Option | Description |
|---|---|
| `systemSettings.nix.enable` | nix settings (flakes, GC, store) |

### `modules/system/nix/nixcache.nix`

Self-hosted binary cache: serves the NARs published to GHCR as a substituter. Publishing happens in CI (publish-cache.yml), this module only runs the local proxy on localhost:37515, so rebuilds substitute our own paths instead of recompiling them. Signing: private half in the NIX_SIGNING_KEY secret, public half in flake.nix nixConfig (trusted by modules/system/nix, not repeated here).

| Option | Description |
|---|---|
| `systemSettings.nixcache.enable` | nixcache-proxy (local substituter for the GHCR binary cache) |

## security

### `modules/system/security/agenix.nix`

Agenix settings: SSH identity used to decrypt .age secrets via Home Manager, plus the per-host password hashes consumed by sysusers.

| Option | Description |
|---|---|
| `systemSettings.agenix.enable` | agenix (decrypt .age secrets via HM at login) |
| `systemSettings.agenix.identityPath` | SSH private key used to decrypt .age files. The matching public key must be a recipient in agenix-rules.nix (repo root). |
| `systemSettings.agenix.rootPasswordSecretName` | Name (without the `.age` suffix) of the secret holding the root password hash. Defaults to `<host>-root-password`; the file is read from `secrets/<name>.age`. |
| `systemSettings.agenix.userPasswordSecretName` | Name (without the `.age` suffix) of the secret holding the user's password hash. Defaults to `<host>-<user>-password`. |

### `modules/system/security/keyring.nix`

System-level gnome-keyring: D-Bus activation + PAM unlock on login.

| Option | Description |
|---|---|
| `systemSettings.keyring.enable` | gnome-keyring (system) |

**Enables:** `services.gnome.gnome-keyring`

## services

### `modules/system/services/gaze.nix`

Gaze facial authentication: sudo + GDM face login, TPM keyring unlock.

Cameras are set in configuration.nix (systemSettings.gaze.camera.*). gaze accepts "primary", /dev/videoN or usb:VID:PID. It refuses /dev/v4l symlinks for privileged capture. Here both cameras share one USB device:

`usb:174f:11b3 -> rgb: /dev/video0 (color), ir: /dev/video2 (mono 8-bit)`

Set either to "" to use the other alone.

One-time setup (faces/keyring are not created by Nix):

1. sudo nixos-rebuild switch --flake /home/rodri/nixdots#\<host\>
2. gaze enroll
3. sudo gaze keyring

Until enrolled, sudo and GDM fall back to the password.

| Option | Description |
|---|---|
| `systemSettings.gaze.camera.ir` | IR camera (primary, /dev/videoN or usb:VID:PID); "" disables it. |
| `systemSettings.gaze.camera.parallelCapture` | Parallel RGB + IR capture. |
| `systemSettings.gaze.camera.rgb` | RGB camera (primary, /dev/videoN or usb:VID:PID); "" disables it. |
| `systemSettings.gaze.enable` | Gaze face authentication (sudo + GDM login, TPM keyring unlock) |
| `systemSettings.gaze.liveness.enabled` | Anti-spoofing checks. |
| `systemSettings.gaze.security.level` | Security level; maximum requires both cameras to match. |

### `modules/system/services/ollama.nix`

Ollama local LLM server.

| Option | Description |
|---|---|
| `systemSettings.ollama.enable` | Ollama local LLM server |

**Packages:** `ollama`, `ollama-vulkan`

## storage

### `modules/system/storage/disko.nix`

Gate for hosts whose disk layout is declared by disko. Shared modules use it to avoid re-declaring options (e.g. btrfs mount options) that disko owns.

LUKS and TPM2 are per-host choices. Each host sets them in its own configuration.nix, the manual install reads the same options and forwards them to disko as --argstr luks / --argstr tpm2 (plus --argstr passwordFile).

| Option | Description |
|---|---|
| `systemSettings.disko.enable` | disko-managed disk layout (fileSystems/swapDevices from the host's disko.nix) |
| `systemSettings.disko.luks.enable` | LUKS encryption of the btrfs partition that holds root/persistent/home/nix |
| `systemSettings.disko.luks.tpm2` | TPM2 auto-unlock of the LUKS volume (requires luks.enable) |

### `modules/system/storage/impermanence.nix`

Impermanence with native btrfs roots: hosts/\<name\>/disko.nix declares the persistent subvolumes, and this module recreates the `root` subvolume on every boot. Everything not linked from /persistent is therefore ephemeral.

Persistence is distributed: every module owns its own state and declares it only when both it and impermanence are enabled, i.e.

`environment.persistence.${config.systemSettings.impermanence.persistentStoragePath}`

`= lib.mkIf config.systemSettings.impermanence.enable { ... };`

This module provides those options, the initrd wipe service and the base system state every host needs regardless of which service modules are active.

| Option | Description |
|---|---|
| `systemSettings.impermanence.enable` | impermanence (ephemeral btrfs root, persistent data) |
| `systemSettings.impermanence.persistentStoragePath` | Persistent storage mount point impermanence modules link their state into |

**Packages:** `btrfs-progs`, `coreutils`, `findutils`, `util-linux`

## stylix

### `modules/system/stylix/root.nix`

Minimal Stylix profile for root (GTK/Qt) so sudo/polkit GUI apps match the user theme.

### `modules/system/stylix/stylix.nix`

Stylix system theming: GDM greeter + package overlays + root GUI apps.

| Option | Description |
|---|---|
| `systemSettings.stylix.enable` | Stylix system theming (GDM + overlays + root apps) |

**Enables:** `programs.dconf`

## users

### `modules/system/users/home-manager.nix`

Wires Home Manager to the system user.

### `modules/system/users/users.nix`

User account setup.

| Option | Description |
|---|---|
| `systemSettings.users.description` | Full name for the primary user |
| `systemSettings.users.enable` | user account setup |
| `systemSettings.users.extraGroups` | Extra groups for the primary user |
| `systemSettings.users.name` | Primary user account username |

**Enables:** `programs.zsh`

**Packages:** `zsh`

## virtualisation

### `modules/system/virtualisation/libvirt.nix`

Libvirt + QEMU/KVM with virt-manager GUI (imperative VMs in /var/lib/libvirt).

| Option | Description |
|---|---|
| `systemSettings.virtualisation.libvirt.enable` | libvirt + QEMU/KVM + virt-manager (imperative VMs with GUI) |

**Enables:** `programs.virt-manager`

**Packages:** `qemu_kvm`, `virtiofsd`

### `modules/system/virtualisation/podman.nix`

Podman: rootless containers with Docker compatibility.

| Option | Description |
|---|---|
| `systemSettings.virtualisation.podman.enable` | podman rootless + docker compat |

**Packages:** `buildah`, `podman-compose`, `skopeo`


---

[← Home](Home)

_Generated automatically by `scripts/generate-wiki.sh`; do not edit manually._
