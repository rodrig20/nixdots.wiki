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

### `modules/system/hardware/gpu/igpu_intel.nix`

Intel integrated GPU: VA-API, OpenCL, kernel driver.

**Packages:** `intel-compute-runtime`, `intel-media-driver`, `vpl-gpu-rt`

### `modules/system/hardware/hardware.nix`

Hardware abstraction with vendor-specific CPU/GPU config.

| Option | Description |
|---|---|
| `hardware.pc` | Hardware vendor knobs for this PC |
| `systemSettings.hardware.enable` | hardware configuration |
| `systemSettings.hardware.power.lidSwitch` | Logind action when the lid is closed on battery. |
| `systemSettings.hardware.power.lidSwitchDocked` | Logind action when the lid is closed while docked. |
| `systemSettings.hardware.power.lidSwitchExternalPower` | Logind action when the lid is closed on external power. |
| `systemSettings.hardware.power.powerProfilesDaemon.enable` | Enable power-profiles-daemon for power profile switching. |
| `systemSettings.hardware.power.suspendThenHibernateDelay` | Delay before hibernation when using suspend-then-hibernate. |
| `systemSettings.hardware.power.upower.enable` | Enable UPower for battery/power reporting. |
| `systemSettings.hardware.power.zram.enable` | Enable zram swap. |
| `systemSettings.hardware.power.zram.memoryPercent` | Maximum zram size as a percentage of RAM. |
| `systemSettings.hardware.power.zram.priority` | zram swap priority. |

**Enables:** `services.fstrim`, `services.fwupd`, `services.smartd`, `services.udisks2`

**Packages:** `libGL`, `libx11`, `libxcursor`, `libxi`, `libxinerama`, `libxrandr`, `libxxf86vm`

### `modules/system/hardware/lenovo-conservation-mode.nix`

Lenovo battery conservation mode: stops charging below 100%, with unprivileged control for the Noctalia IdeaPad Conservation Mode plugin.

| Option | Description |
|---|---|
| `systemSettings.hardware.conservation-mode.enable` | Lenovo battery conservation mode |


---

[← Home](Home)

_Generated automatically by `scripts/generate-wiki.sh`; do not edit manually._
