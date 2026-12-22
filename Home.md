# NixOS multi-machine configuration

_This wiki is generated from the repository by `scripts/generate-wiki.sh`. Do not edit these pages by hand. Edit the Nix files and `docs/install.md` instead._

## Pages

- [Install and configuration](Install): fresh install, storage/LUKS/TPM2, agenix, module options
- [System modules](System-Modules): options, enabled services and packages per module
- [User modules](User-Modules): Home Manager modules and their options
- [Hardware](Hardware): per-host hardware profiles and reusable hardware modules
- [Development](Development): templates, cache/proxy tooling, workflows

The repository `README.md` is only a quickstart. The long-form guide is maintained in `docs/install.md` and published here as the Install page.

## Hosts

| Host | Files | Enabled settings | Hardware profile |
|---|---|---:|---|
| `nixyo` | 3 | 73 | `hosts/nixyo/hardware.nix` |

## Flake inputs

| Input | URL | Follows |
|---|---|---|
| `agenix` | github:ryantm/agenix | nixpkgs |
| `anthropics-skills` | github:anthropics/skills | none |
| `antigravity-nix` | github:jacopone/antigravity-nix/v2.42.0-6194469217894400 | nixpkgs |
| `disko` | github:nix-community/disko | nixpkgs |
| `gaze` | github:GunduLabs/gaze/v0.6.2 | nixpkgs |
| `home-manager` | github:nix-community/home-manager | nixpkgs |
| `i-have-adhd` | github:ayghri/i-have-adhd/v0.5.0 | none |
| `impermanence` | github:nix-community/impermanence | nixpkgs |
| `lanzaboote` | github:nix-community/lanzaboote/v1.2.0 | nixpkgs |
| `nix-cachyos-kernel` | github:xddxdd/nix-cachyos-kernel/release | nixpkgs |
| `nix-index-database` | github:nix-community/nix-index-database | nixpkgs |
| `nixcache-oci` | github:cmspam/nixcache-oci/838bed6046ff2f0428b49485ebd07269cd0fc399 | nixpkgs |
| `nixpkgs` | github:NixOS/nixpkgs/nixos-unstable | none |
| `stylix` | github:nix-community/stylix | nixpkgs |
| `tinted-schemes` | github:tinted-theming/schemes | none |
| `zen-browser` | github:0xc000022070/zen-browser-flake | nixpkgs |

## Secrets

Encrypted with [agenix](https://github.com/ryantm/agenix). Only the file names are listed here; contents are never copied into the wiki.

- `gemini-api-key.age`
- `nixyo-rodri-password.age`
- `nixyo-root-password.age`
- `openrouter-api-key.age`
- `rclone-gcrypt-password.age`
- `rclone-gdrive-client-secret.age`
- `rclone-gdrive-token.age`

## Deploy

```bash
sudo nixos-rebuild switch --flake .#<host>
# pick <host> from the Hosts table above (or: nix flake show)
# or, with systemSettings.nh enabled and flake set in the host config:
sudo nh os switch
```

_Generated automatically by `scripts/generate-wiki.sh`; do not edit manually._
