# Feather OS Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a reproducible, Mac-styled, lightweight Debian-based live/installable image for the 2013 Surface Pro 1 that runs Wine and Minecraft well.

**Architecture:** A `live-build` configuration under `live/` produces a bootable hybrid ISO with the Calamares installer. Static checks run with bats and shellcheck. A CI job builds the ISO and boots it in QEMU. Real-tablet numbers come from a benchmark script Yazoni runs on the device.

**Tech Stack:** Debian stable, live-build, bash, bats-core, shellcheck, QEMU + OVMF, XFCE, Plank, WhiteSur, wine-staging, OpenJDK 17, GitHub Actions.

**Spec:** `docs/superpowers/specs/2026-12-21-feather-os-design.md`

## Global Constraints

- Base is current Debian stable built with `live-build`; X11 + XFCE desktop (no Wayland, no heavier desktop).
- Idle RAM target is under 800MB; no blur, transparency effects or heavy animations.
- No Apple trademarks or assets (no Apple logo, SF font or Apple wallpapers). Name and logo are Feather OS's own.
- Sodium must be 0.5.x on an older Minecraft version (default 1.20.1); newer Sodium needs OpenGL 4.6 and refuses the HD 4000.
- DXVK is not used; Wine runs with WineD3D.
- Secure Boot must be off on the tablet; docs say so.
- Repo workflow: push straight to `main`, one focused commit per task, no branches.

## Review Focus

- Secure Boot left on: the ISO will not boot. Docs must say how to turn it off (pinned by a docs test in Task 10).
- No Wi-Fi on first boot because the Marvell firmware is missing: the image must ship the firmware (test in Task 4).
- Tablet used with no keyboard: the login screen needs an on-screen keyboard (test in Task 4).
- 1080p on a 10.6" screen makes everything tiny: default scaling must be raised (test in Task 6).
- No network or the Minecraft version missing when running the Minecraft setup script: it must fail with a clear message, not a half-installed instance (test in Task 9).

---

## File Structure

- `build.sh`: runs live-build; the only entry point to build the ISO.
- `live/auto/config`: live-build options.
- `live/config/package-lists/*.list.chroot`: packages, split by purpose (`base`, `desktop`, `hardware`, `wine`, `minecraft`).
- `live/config/hooks/normal/*.hook.chroot`: build-time customization steps, one per concern.
- `live/config/includes.chroot/`: files copied into the image (`etc/`, `usr/local/bin/`, `usr/share/`).
- `tools/benchmark.sh`, `tools/flash-usb.sh`: run on a host or the tablet.
- `tests/*.bats`: static checks. `tests/boot-test.sh`: QEMU boot check.
- `.github/workflows/ci.yml`: lint, bats, ISO build and boot test.
- `docs/hardware-notes.md`: tablet setup and known issues.

### Task 1: Project skeleton, lint and test harness

**Files:**
- Create: `build.sh`, `tests/skeleton.bats`, `.github/workflows/ci.yml`, `.gitignore`
- Modify: `README.md`

**Interfaces:**
- Produces: `./build.sh` (exit 0 on success, root required, writes `out/feather-os-<date>.iso`); `make`-free workflow where tests run with `bats tests/`.

- [ ] **Step 1: Write failing test `build.sh is executable and passes shellcheck`** in `tests/skeleton.bats`: asserts `-x build.sh` and `shellcheck build.sh` exit 0.
- [ ] **Step 2: Run `bats tests/skeleton.bats`.** Expected: FAIL, file not found.
- [ ] **Step 3: Create `build.sh`** with `set -euo pipefail`, a root check that exits 1 with "run as root", and a placeholder `lb build` call in `live/`. Add `.gitignore` for `out/` and `live/{binary,chroot,cache,.build}`. Write a README with what Feather OS is and how to build.
- [ ] **Step 4: Run `bats tests/skeleton.bats`.** Expected: PASS.
- [ ] **Step 5: Add `ci.yml`** with a `lint` job that installs bats and shellcheck and runs `bats tests/`. Commit and push to `main`: "Add build entry point, test harness and CI".

### Task 2: Benchmark script for the tablet (spec phase 1)

**Files:**
- Create: `tools/benchmark.sh`, `tests/benchmark.bats`

**Interfaces:**
- Produces: `tools/benchmark.sh` prints `key=value` lines: `idle_ram_mb`, `gl_version`, `gl_renderer`, `cpu_max_mhz`, `cpu_temp_c`, `wifi_driver`, `touch_detected`. Missing data prints `unknown`, never fails.

- [ ] **Step 1: Write failing tests** in `tests/benchmark.bats`: output contains each key above; `idle_ram_mb` is an integer; exit code is 0 when `glxinfo` and `sensors` are not installed (use a PATH override).
- [ ] **Step 2: Run `bats tests/benchmark.bats`.** Expected: FAIL.
- [ ] **Step 3: Implement `tools/benchmark.sh`.** Read memory from `/proc/meminfo`, GL info from `glxinfo -B` if present, temperature from `sensors` or `/sys/class/thermal`, touch from `/proc/bus/input/devices`.
- [ ] **Step 4: Run `bats tests/benchmark.bats`.** Expected: PASS.
- [ ] **Step 5: Commit and push to `main`:** "Add tablet benchmark script". Then ask Yazoni to boot a stock Debian live USB on the tablet, run the script and share the output; results decide the tuning in Tasks 5 and 6.

### Task 3: Bootable base image

**Files:**
- Create: `live/auto/config`, `live/config/package-lists/base.list.chroot`, `tests/boot-test.sh`, `tests/image-config.bats`
- Modify: `build.sh`, `.github/workflows/ci.yml`

**Interfaces:**
- Consumes: `build.sh` from Task 1.
- Produces: an ISO at `out/feather-os-<date>.iso` booting in UEFI mode to a login prompt; `tests/boot-test.sh <iso>` exits 0 if the serial console shows `Feather OS` login within 300 seconds.

- [ ] **Step 1: Write failing test** `image-config.bats`: `live/auto/config` contains `--distribution` set to Debian stable, `--architectures amd64`, `--bootloaders grub-efi`, `--archive-areas "main contrib non-free non-free-firmware"`, `--binary-images iso-hybrid`.
- [ ] **Step 2: Run it.** Expected: FAIL.
- [ ] **Step 3: Write `live/auto/config`** with those options and the kernel flavour `amd64`. List `linux-image-amd64`, `live-boot`, `systemd-sysv` and a minimal set of tools in `base.list.chroot`. Update `build.sh` to call `lb clean`, `lb config`, `lb build` and move the ISO into `out/`.
- [ ] **Step 4: Run `bats tests/`.** Expected: PASS.
- [ ] **Step 5: Write `tests/boot-test.sh`** using `qemu-system-x86_64` with OVMF, `-m 2048`, `-nographic` and a serial log, matching the login prompt. Add a `build-iso` job to `ci.yml` (runs `sudo ./build.sh` then `tests/boot-test.sh`) that uploads the ISO as an artifact.
- [ ] **Step 6: Verify in CI:** the job passes and the ISO artifact exists. Commit and push to `main`: "Add live-build base image and QEMU boot test".

### Task 4: Surface Pro 1 hardware support

**Files:**
- Create: `live/config/package-lists/hardware.list.chroot`, `live/config/includes.chroot/etc/lightdm/lightdm-gtk-greeter.conf.d/50-onscreen-keyboard.conf`, `tests/hardware.bats`

**Interfaces:**
- Consumes: `live/config/package-lists/` layout from Task 3.

- [ ] **Step 1: Write failing tests** in `tests/hardware.bats`: `hardware.list.chroot` lists `firmware-misc-nonfree`, `firmware-linux-nonfree`, `xserver-xorg-input-libinput`, `onboard`, `iio-sensor-proxy`, `thermald`; the greeter config enables the on-screen keyboard (`keyboard=onboard`).
- [ ] **Step 2: Run `bats tests/hardware.bats`.** Expected: FAIL.
- [ ] **Step 3: Add the package list and greeter config.**
- [ ] **Step 4: Run `bats tests/`.** Expected: PASS.
- [ ] **Step 5: Document in `docs/hardware-notes.md`:** which hardware is expected to work, how to check Wi-Fi (`ip link`), and that touch and pen are untested until run on the real tablet. Commit and push to `main`: "Add Surface Pro 1 hardware packages and on-screen keyboard".

### Task 5: Performance tuning

**Files:**
- Create: `live/config/includes.chroot/etc/sysctl.d/99-feather.conf`, `live/config/includes.chroot/etc/systemd/zram-generator.conf`, `live/config/hooks/normal/0100-disable-services.hook.chroot`, `tests/tuning.bats`

**Interfaces:**
- Produces: zram swap at 50% of RAM, `vm.swappiness=100` (zram makes this correct), a masked-services list in the hook.

- [ ] **Step 1: Write failing tests** in `tests/tuning.bats`: the sysctl file sets `vm.swappiness = 100`; the zram config exists with `zram-size = ram / 2`; the hook masks `bluetooth.service`, `cups.service`, `avahi-daemon.service`, `ModemManager.service`.
- [ ] **Step 2: Run `bats tests/tuning.bats`.** Expected: FAIL.
- [ ] **Step 3: Add the files;** add `systemd-zram-generator` to `base.list.chroot`; use `noatime` in the installer's fstab template (Task 10 consumes this).
- [ ] **Step 4: Run `bats tests/`.** Expected: PASS.
- [ ] **Step 5: Commit and push to `main`:** "Add zram, sysctl tuning and service trimming". Once Task 2 results exist, adjust values only if the measurements show a problem.

### Task 6: Desktop and Mac-style look

**Files:**
- Create: `live/config/package-lists/desktop.list.chroot`, `live/config/hooks/normal/0200-theme.hook.chroot`, `live/config/includes.chroot/etc/skel/.config/xfce4/xfconf/xfce-perchannel-xml/xsettings.xml`, `tests/desktop.bats`

**Interfaces:**
- Produces: XFCE + LightDM session with WhiteSur GTK and icon themes, Plank autostarting, Inter as the UI font, 125% display scaling (`Xft/DPI` 120), compositor effects off.

- [ ] **Step 1: Write failing tests** in `tests/desktop.bats`: `desktop.list.chroot` lists `xfce4`, `lightdm`, `plank`, `fonts-inter`; `xsettings.xml` sets `Gtk/FontName` to `Inter 10`, `Xft/DPI` to `120`, theme name to `WhiteSur`; the compositor setting `use_compositing` is `false`; the theme hook pins a WhiteSur release tag (not `master`).
- [ ] **Step 2: Run `bats tests/desktop.bats`.** Expected: FAIL.
- [ ] **Step 3: Add the package list, the xsettings and xfwm4 config, a Plank autostart `.desktop` file, and the hook** that downloads the pinned WhiteSur GTK and icon releases at build time and installs them.
- [ ] **Step 4: Run `bats tests/`.** Expected: PASS.
- [ ] **Step 5: Build in CI and boot in QEMU with a screenshot** (`screendump` via QEMU monitor) saved as a CI artifact. Look at it and check the dock, top bar and theme are present. Commit and push to `main`: "Add XFCE with WhiteSur theme and Plank dock".

### Task 7: Feather OS branding

**Files:**
- Create: `live/config/includes.chroot/etc/os-release`, `live/config/includes.chroot/usr/share/plymouth/themes/feather/`, `live/config/includes.chroot/usr/share/backgrounds/feather/`, `assets/logo.svg`, `tests/branding.bats`

**Interfaces:**
- Produces: `NAME="Feather OS"`, `ID=feather`, `ID_LIKE=debian` in os-release; a Plymouth theme named `feather`; a default wallpaper under `usr/share/backgrounds/feather/`.

- [ ] **Step 1: Write failing tests** in `tests/branding.bats`: os-release has the values above; the Plymouth theme has a `.plymouth` file naming `feather`; no file in the repo contains the strings `Apple`, `San Francisco` or `SF Pro`.
- [ ] **Step 2: Run `bats tests/branding.bats`.** Expected: FAIL.
- [ ] **Step 3: Create an original logo and wallpaper** (SVG source in `assets/`, rendered to PNG at build time), the Plymouth theme, and a hook that sets it as the default and updates GRUB's distributor name.
- [ ] **Step 4: Run `bats tests/`.** Expected: PASS.
- [ ] **Step 5: Commit and push to `main`:** "Add Feather OS branding".

### Task 8: Wine

**Files:**
- Create: `live/config/package-lists/wine.list.chroot`, `live/config/hooks/normal/0300-wine.hook.chroot`, `tests/wine.bats`

**Interfaces:**
- Produces: `wine` on PATH, i386 multiarch enabled, `WINEDLLOVERRIDES` unset for DXVK (WineD3D is the default renderer).

- [ ] **Step 1: Write failing tests** in `tests/wine.bats`: the wine package list names `wine`, `wine32:i386`, `winetricks`; the hook enables `dpkg --add-architecture i386`; no package list contains `dxvk`.
- [ ] **Step 2: Run `bats tests/wine.bats`.** Expected: FAIL.
- [ ] **Step 3: Add the package list and hook.** If `wine32:i386` does not resolve on current Debian stable, switch the hook to the WineHQ apt repository and record that in `docs/hardware-notes.md`.
- [ ] **Step 4: Run `bats tests/`.** Expected: PASS.
- [ ] **Step 5: Add a CI step** that runs `wine --version` inside the built chroot and expects exit 0. Commit and push to `main`: "Add Wine".

### Task 9: Minecraft setup script

**Files:**
- Create: `live/config/includes.chroot/usr/local/bin/feather-minecraft-setup`, `live/config/package-lists/minecraft.list.chroot`, `tests/minecraft.bats`

**Interfaces:**
- Produces: `feather-minecraft-setup [--mc-version 1.20.1]` creates a Fabric Prism Launcher instance named `Feather Minecraft` with Sodium 0.5.x, Lithium and Fabric API for that version; exits 0 on success, 1 with a one-line message on any failure and leaves no partial instance.

- [ ] **Step 1: Write failing tests** in `tests/minecraft.bats` (with `curl` stubbed on PATH): with the Modrinth API returning no Sodium 0.5.x file for the version, the script exits 1, prints `No Sodium 0.5.x release for Minecraft <version>`, and creates no instance directory; with the API unreachable, it exits 1 and prints `No network`; the default `--mc-version` is `1.20.1`; the package list has `openjdk-17-jre`; the setup downloads a pinned Prism Launcher AppImage release and verifies its SHA-256 (the pinned version and checksum live in `live/config/includes.chroot/usr/local/share/feather/prism.version`).
- [ ] **Step 2: Run `bats tests/minecraft.bats`.** Expected: FAIL.
- [ ] **Step 3: Implement the script.** Query the Modrinth API for the newest Sodium file whose version starts with `0.5.` and is compatible with the requested Minecraft version and the Fabric loader; verify the file's SHA-512 against the API value; build the instance in a temporary directory and move it into place only at the end.
- [ ] **Step 4: Run `bats tests/`.** Expected: PASS.
- [ ] **Step 5: Add real-tablet instructions** to `docs/hardware-notes.md`: run the script, launch the instance, set render distance 6–8, 720p, record fps with the in-game F3 screen and share the numbers. Commit and push to `main`: "Add Minecraft setup script".

### Task 10: Installer, flash script and docs

**Files:**
- Create: `tools/flash-usb.sh`, `docs/install.md`, `tests/install.bats`
- Modify: `live/config/package-lists/base.list.chroot`

**Interfaces:**
- Produces: `tools/flash-usb.sh <iso> <device>` refuses non-block devices and any device that is mounted, asks for typing the device name to confirm, then writes with `dd`; Calamares is in the image and launches from the desktop.

- [ ] **Step 1: Write failing tests** in `tests/install.bats`: the script exits 1 with no arguments; exits 1 when the device is a regular file; exits 1 when the confirmation text is wrong (feed it via stdin); `docs/install.md` mentions turning off Secure Boot, the USB boot key for the Surface Pro 1 (hold volume-down while powering on), and that installing erases the disk; `base.list.chroot` lists `calamares`.
- [ ] **Step 2: Run `bats tests/install.bats`.** Expected: FAIL.
- [ ] **Step 3: Implement `tools/flash-usb.sh`, write `docs/install.md`, and add Calamares** with an `fstab` template using `noatime`.
- [ ] **Step 4: Run `bats tests/`.** Expected: PASS.
- [ ] **Step 5: Commit and push to `main`:** "Add installer, flash script and install guide". Then ask Yazoni to flash the ISO, boot the tablet and report what works.

### Task 11: Web preview of the desktop (added at Yazoni's request)

**Files:**
- Create: `web/index.html`

**Interfaces:**
- Produces: a single self-contained page showing the Feather OS look (menu bar, dock, draggable windows, sample Files, preview Terminal, About, Minecraft and Windows Programs windows). It is labelled a preview; nothing in it runs real programs.

- [x] **Step 1: Build the page** with the open-source look from the design (flat, no blur, Inter font, original feather logo and wallpaper, no Apple assets).
- [x] **Step 2: Verify in a headless browser:** opening Files → Games → `setup.exe` opens the Windows Programs window with the file named; the terminal `neofetch` command prints the CPU; closing a window removes it; no console errors; looked at at 390px width.
- [x] **Step 3: Commit and push to `main`:** "Add web preview of the Feather OS desktop".
