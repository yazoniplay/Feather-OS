# Feather OS — Design

A lightweight, Mac-styled Linux distribution for the 2013 Surface Pro 1.

## Intent
Yazoni wants the 2013 Surface Pro 1 to feel fast for everything, not just Minecraft, and to be able to run Windows .exe files. Minecraft should reach 100fps. He wants it to feel like his own OS, with a macOS-style look.

## Hardware (fixed)
Core i5-3317U (2 cores / 4 threads, 17W), 4GB RAM shared with the GPU, Intel HD 4000, 64 or 128GB SSD, 1080p touchscreen, UEFI 64-bit, Marvell Wi-Fi.

## Goals
- Boots quickly to a usable desktop with low idle RAM (target under 800MB).
- Runs Windows programs through Wine.
- Minecraft Java with Fabric + Sodium reaches 100fps at 720p with low render distance. 1080p is a stretch target, not a promise.
- Touch screen, Wi-Fi, sound and sleep work.
- The whole system is rebuilt from scripts in this repo, so it is reproducible and his own.
- Mac-style look with the Feather OS name and logo.

## Look
The open-source WhiteSur theme and icons, the Plank dock, a slim top bar, the Inter font, and a custom wallpaper, boot screen and login screen. No Apple trademarks or assets (no Apple logo, SF font or Apple wallpapers).

Top bar: a status area with Wi-Fi, Bluetooth and battery that opens a quick-settings panel (Wi-Fi, Bluetooth, airplane mode, night light, battery saver, glass effects, brightness and volume), plus the clock. An App Library (a searchable grid of all apps) opens from the dock and the Feather menu.

"Liquid glass" (translucent, blurred panels) is wanted. Because blur costs real GPU time on the HD 4000, it is a switch, not a fixed part of the look: on by default, off with battery saver, and off while a game runs. Everything else stays flat with no heavy animations. A web preview (`web/index.html`) shows the intended look.

## Non-goals
- Writing a kernel or GPU driver from scratch.
- Bedrock Edition (no official Linux version).
- Guaranteeing every .exe runs.

## Anti-goals
- A heavy desktop that eats the RAM we are trying to save.
- Glass effects left on while gaming, where they would cost frames.
- Settings tuned for benchmark numbers at the cost of the tablet overheating or becoming unstable.

## Constraints
- 4GB RAM and a thermally limited 17W chip.
- Ivy Bridge GPU: OpenGL 4.2 via Mesa, but Vulkan is incomplete, so DXVK is not usable. Windows games fall back to Wine's OpenGL translation (WineD3D) and will be slower.
- Newer Sodium versions require OpenGL 4.6 and will refuse this GPU. Sodium 0.5.x on an older Minecraft version (for example 1.20.1) is the target.
- Wi-Fi chip may need non-free firmware; touch and pen may need manual setup.
- Secure Boot must be off.

## Approaches considered
1. **Custom minimal Linux + Wine** (chosen).
2. Debloated Windows 10 (Tiny10 / LTSC): best .exe compatibility, heavier on RAM, nothing of his own. Optional dual-boot fallback.
3. From-scratch OS: a learning project only, runs no .exe or Minecraft.

## Decisions (builder's calls, not yet confirmed by Yazoni)
- Base: current Debian stable, built with Debian's `live-build` (which uses debootstrap underneath) to produce a bootable ISO with the Calamares installer. This replaces the earlier "plain debootstrap" idea because it produces a bootable, installable image with far less custom work. Wine and Mesa work best on glibc, so not Alpine.
- Desktop: X11 + XFCE themed to look like macOS.
- Memory and storage: zram instead of disk swap, noatime, unneeded services disabled.
- Thermals and CPU: thermald and intel_pstate tuned to avoid throttling.
- Glass: a lightweight compositor (picom with a blur setting) toggled by a script from the quick-settings panel and from battery saver; the game launcher switches it off while Minecraft or a Wine program runs.
- Wine: wine-staging with WineD3D.
- Minecraft: Java with Fabric, Sodium 0.5.x and Lithium on an older Minecraft version, set up by a helper script.
- Kernel: Debian's kernel first; a trimmed custom kernel only if measurements justify it.
- Testing: static checks with bats, plus a CI job that builds the ISO and boots it in QEMU. Real-tablet results come from Yazoni running a benchmark script.

## Phases
1. Measure: boot a stock Linux live USB on the tablet and record fps, idle RAM, temperatures and what hardware works.
2. Build the live image with a repeatable script.
3. Branding and the macOS-style look.
4. Wine and Minecraft setup.
5. Installer and flash script.

## Left to the builder
Exact package list, launcher choice and boot-time tuning details.

## Open question
Which .exe files matter most (games vs. programs)? Programs run far better under Wine on this GPU than games do.
