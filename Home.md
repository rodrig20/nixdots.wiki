# NixOS multi-machine configuration

_This wiki is generated from the repository by `scripts/generate-wiki.sh`. Do not edit these pages by hand — edit the Nix files instead._

## Pages

- [Install and configuration](Install) — fresh install, storage/LUKS/TPM2, agenix, module options
- [System modules](System-Modules) — options, enabled services and packages per module
- [User modules](User-Modules) — Home Manager modules and their options
- [Hardware](Hardware) — per-host hardware profiles and reusable hardware modules
- [Development](Development) — templates, cache/proxy tooling, workflows

The repository `README.md` is only a quickstart. The long-form guide is maintained in `docs/install.md` and published here as the Install page.

## Hosts

| Host | Files | Enabled settings | Hardware profile |
|---|---|---:|---|
| `nixyo` | 5 | 70 | `hosts/nixyo/hardware/nixyo.nix` |

## Flake inputs

| Input | URL | Follows |
|---|---|---|
| `agenix` | github:ryantm/agenix | nixpkgs → nixpkgs |
| `anthropics-skills` | github:anthropics/skills |  |
| `antigravity-nix` | github:jacopone/antigravity-nix/v2.35.2-4585983447007232 | nixpkgs → nixpkgs |
| `disko` | github:nix-community/disko | nixpkgs → nixpkgs |
| `gaze` | github:GunduLabs/gaze/v0.5.3 | nixpkgs → nixpkgs |
| `home-manager` | github:nix-community/home-manager | nixpkgs → nixpkgs |
| `i-have-adhd` | github:ayghri/i-have-adhd/v0.4.1 |  |
| `impermanence` | github:nix-community/impermanence | nixpkgs → nixpkgs |
| `lanzaboote` | github:nix-community/lanzaboote/v1.2.0 | nixpkgs → nixpkgs |
| `nix-cachyos-kernel` | github:xddxdd/nix-cachyos-kernel/release |  |
| `nix-index-database` | github:nix-community/nix-index-database | nixpkgs → nixpkgs |
| `nixcache-oci` | github:cmspam/nixcache-oci/838bed6046ff2f0428b49485ebd07269cd0fc399 | nixpkgs → nixpkgs |
| `nixpkgs` | github:NixOS/nixpkgs/nixos-unstable |  |
| `stylix` | github:danth/stylix | nixpkgs → nixpkgs |
| `tinted-schemes` | github:tinted-theming/schemes |  |
| `zen-browser` | github:0xc000022070/zen-browser-flake | nixpkgs → nixpkgs |

## Secrets

Encrypted with [agenix](https://github.com/ryantm/agenix). Only the file names are listed here; contents are never copied into the wiki.

- `nixyo-rodri-password.age`
- `nixyo-root-password.age`
- `openrouter-api-key.age`
- `rclone-gcrypt-password.age`
- `rclone-gdrive-client-secret.age`
- `rclone-gdrive-token.age`

## Deploy

```bash
sudo nixos-rebuild switch --flake .#nixyo
# or, with systemSettings.nh enabled and flake set in the host config:
sudo nh os switch
```

_Generated automatically by `scripts/generate-wiki.sh`; do not edit manually._
