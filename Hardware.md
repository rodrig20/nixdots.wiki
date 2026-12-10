# Hardware

_Generated from `modules/system/hardware/` and `hosts/*/hardware.nix`. Do not edit manually._

## Host profiles

| Host | Profile | CPU | GPU |
|---|---|---|---|
| `nixyo` | `hardware.nix` | intel | igpu_intel |

## Modules

### `modules/system/hardware/cpu/intel.nix`

Intel CPU: thermald.

**Enables:** `services.thermald`

### `modules/system/hardware/default.nix`

Hardware abstraction with vendor-specific CPU/GPU config.

| Option | Description |
|---|---|
| `hardware.pc` | Hardware vendor knobs for this PC |
| `systemSettings.hardware.enable` | hardware configuration |

**Enables:** `services.fstrim`, `services.fwupd`, `services.power-profiles-daemon`, `services.smartd`, `services.udisks2`, `services.upower`

**Packages:** `libGL`, `libx11`, `libxcursor`, `libxi`, `libxinerama`, `libxrandr`, `libxxf86vm`

### `modules/system/hardware/gpu/igpu_intel.nix`

Intel integrated GPU: VA-API, OpenCL, kernel driver.

**Packages:** `intel-compute-runtime`, `intel-media-driver`, `vpl-gpu-rt`

### `modules/system/hardware/lenovo-conservation-mode.nix`

Lenovo battery conservation mode: stops charging below 100%, with unprivileged control for the Noctalia IdeaPad Conservation Mode plugin.

| Option | Description |
|---|---|
| `systemSettings.hardware.conservation-mode.enable` | Lenovo battery conservation mode |


---

[← Home](Home)

_Generated automatically by `scripts/generate-wiki.sh`; do not edit manually._
