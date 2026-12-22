# SwayFX for Arch Linux ARM (aarch64)

ARM64 packaging for [SwayFX](https://github.com/WillPower3309/swayfx), the enhanced Wayland compositor based on Sway, featuring visual effects such as blur, rounded corners, shadows, and transparency.

This repository provides an ARM64-compatible PKGBUILD for Arch Linux ARM users.

The package was successfully built and tested on **Apple M1 running Asahi Linux with Arch Linux ARM**.

## Screenshot

![SwayFX running on Arch Linux ARM with Asahi Linux](assets/1.png)

## Features

SwayFX extends the standard Sway compositor with additional visual effects:

- Window blur
- Rounded window corners
- Drop shadows
- Layer effects
- Window dimming
- Transparency and opacity effects
- Compatibility with standard Sway configuration syntax

## Compatibility

This package targets **64-bit ARM architecture (`aarch64`)**.

| Platform | Status |
|---|---|
| Apple Silicon (M1) + Asahi Linux | Build tested |
| Apple Silicon (M2/M3/M4) + Asahi Linux | Expected to work |
| Raspberry Pi 4/5 + Arch Linux ARM | Expected to work |
| Other ARM64 systems running Arch Linux ARM | Expected to work |
| 32-bit ARM (`armv7`) | Not supported |
| x86_64 | Not targeted by this repository |

Compatibility depends on the availability of the required system libraries and a working graphics stack.

**Important:** Only the Apple M1 / Asahi Linux configuration has been tested so far. Other ARM64 platforms are not independently verified.

## Dependencies

The package is built against the following components:

| Dependency | Required version |
|---|---|
| Architecture | aarch64 |
| SwayFX | 0.6.1 |
| wlroots | 0.20 |
| SceneFX | 0.5 |
| Meson | Build dependency |
| Ninja | Build dependency |
| Wayland | System dependency |

The PKGBUILD uses the system-provided wlroots and SceneFX libraries rather than building bundled copies.

## Installation

### 1. Install SceneFX

```bash
sudo pacman -S scenefx
```

### 2. Install build dependencies

```bash
sudo pacman -S --needed base-devel git meson ninja scdoc wayland-protocols
```

### 3. Clone this repository

```bash
git clone https://github.com/Rouzihiro/swayfx-arm.git
cd swayfx-arm
```

### 4. Build and install

```bash
makepkg -si
```

Review the package replacement prompt carefully.

**Note:** SwayFX installs its executable as `/usr/bin/sway` and conflicts with the standard `sway` package. Installing SwayFX will replace the standard Sway package.

### 5. Verify installation

```bash
pacman -Q swayfx
sway --version
```

Expected version information:

```text
swayfx 0.6.1-2
swayfx version 0.6.1 (based on sway 1.12.0)
```

## Configuration

SwayFX uses the standard Sway configuration directory:

```text
~/.config/sway/
```

Existing Sway configurations should generally remain compatible.

SwayFX introduces additional configuration options for visual effects.

Examples include:

```ini
# Rounded corners
corner_radius 10

# Window shadows
shadows enable

# Blur
blur enable
```

Check the SwayFX documentation for the exact syntax and available options for your version:

https://github.com/WillPower3309/swayfx

Configuration options may change between releases.

## Building manually

To build the package without installing it:

```bash
makepkg -s
```

The resulting package can be found in the repository directory.

Install it separately with:

```bash
sudo pacman -U ./swayfx-0.6.1-2-aarch64.pkg.tar.xz
```

## Updating

To update the package when this repository changes:

```bash
git pull
makepkg -si
```

If the upstream SwayFX version or dependency versions change, check the PKGBUILD before rebuilding.

## Troubleshooting

### Missing SceneFX dependency

Install SceneFX:

```bash
sudo pacman -S scenefx
```

Check dependency resolution:

```bash
pacman -T libscenefx-0.5.so wlroots0.20
```

No output means the requested dependencies are satisfied.

### Missing wlroots dependency

Check that the required package is installed:

```bash
pacman -Q wlroots0.20
```

### Package conflicts with Sway

SwayFX replaces the standard Sway package because both install the same executable:

```text
/usr/bin/sway
```

This is intentional.

### Build failures

Make sure your Arch Linux ARM system is fully updated:

```bash
sudo pacman -Syu
```

Then reinstall the required build dependencies and retry:

```bash
sudo pacman -S --needed base-devel meson ninja scdoc wayland-protocols
makepkg -s
```

## Build information

Initial successful build:

| Component | Version |
|---|---|
| SwayFX | 0.6.1 |
| Sway base | 1.12.0 |
| wlroots | 0.20.3 |
| SceneFX | 0.5.0 |
| Architecture | aarch64 |
| Operating system | Arch Linux ARM |
| Hardware | Apple M1 |
| Distribution environment | Asahi Linux |

The PKGBUILD was adapted from the upstream AUR packaging by changing the supported architecture to `aarch64`.

## Disclaimer

This is an unofficial community packaging project.

It is not affiliated with or endorsed by the SwayFX, Sway, Arch Linux ARM, or Asahi Linux projects.

Use at your own risk. Always review the PKGBUILD before building or installing packages.

## Credits

- [SwayFX](https://github.com/WillPower3309/swayfx)
- [Sway](https://github.com/swaywm/sway)
- [wlroots](https://gitlab.freedesktop.org/wlroots/wlroots)
- [SceneFX](https://github.com/wlrfx/scenefx)
- [Arch Linux ARM](https://archlinuxarm.org/)
- [Asahi Linux](https://asahilinux.org/)

