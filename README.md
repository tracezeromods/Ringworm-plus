<p align="center">
  <img src="res/ringworm_logo.png" alt="Ringworm logo" width="420">
</p>

# Ringworm

**An Xbox 360 boot chain from HFS+ to the hypervisor.**

Ringworm starts from a raw USB image on 17559. An HFS+ root-thread name overwrite starts kernel ROP; the IPTV RSA overflow then supplies a hypervisor return address. A short stage applies the XeUnshackle freeboot patch set, hands control back to XAM, and lets the signed dashboard boot. The NAND and `extended.bin` stay untouched. No CPU key or HDD payload is required.

![The HFS+ stack overwrite leads to kernel ROP; the IPTV stack overwrite leads to hypervisor code, which returns the console to dashboard boot.](docs/chain.svg)

The 303-character copy reaches the kernel return address and stops four bytes before the caller frame XAM needs to finish booting.

> **Source code notice:** The source code and build inputs for this release are not public. They won't be released until the original Ringworm source code is made public. For now this project ships as prebuilt images and tools only.

## What's in this release

The original chain is still here, but it now comes with a proper loader, a Safe Menu you can get to from the eject button, a native boot animation player, plugin loading, NAND dumping and flashing tools for Windows, Linux and macOS. There's no custom replacement dashboard embedded in the image: a normal boot goes straight to DashLaunch default. Everything runs from the exploit USB; the console's NAND is never written to.

### RingwormLoader

- Replaces the old tiny `xxxx.xex` stage with a full loader. It applies the freeboot/hypervisor/kernel patches through the BadUpdate backdoor, loads `launch.xex` (DashLaunch) before the dashboard starts, and keeps the normal signed-dashboard boot path working.
- Runs entirely from the exploit USB. Nothing else needs to be connected to boot.
- Loads plugins listed in `launch.ini` from attached storage on a normal boot (xbdm, JRPC2, stealth servers, etc.). If the storage is still settling after remounting, it retries the open instead of silently missing the plugin.
- **Boot without plugins** skips plugin loading completely, including DashLaunch's own plugin loader, so nothing from `launch.ini` gets loaded at all.
- The normal boot path is unchanged: boot video, audio, plugins and the dashboard all come up as usual.

### Safe Menu (eject boot)

Power the console on with the eject button, or hold eject during early boot, and the loader closes the tray and brings up **Ringworm Safe Menu** instead of going straight to the dashboard. A normal power-on never shows the menu.

- The UI is designed to match the WPF concept: Google Sans, the orb, icons, smooth pill/cursor animations, no window controls or status bar, and no idle timeout. Boot options don't have description text under them, and all option pills share the same height and spacing.
- On Slim/E consoles the center power button LED runs a red warning pattern while the menu is open: two quick red flashes, solid red for about half a second, a short pause, then it repeats. When you leave the menu, the LEDs go back to normal green.
- Navigation is controller only: up/down on the d-pad or left stick, **A** to select, **B** to go back. Hold to repeat.
- **Boot normally** - exit the menu and boot the console normally with plugins and your usual boot flow.
- **Boot without plugins** - normal boot with every plugin skipped.
- **Boot stock dashboard** - sets a one-shot flag and reboots. On the next boot it clears the flag, reverts the patches and hypervisor changes, and boots the stock boot animation plus the unpatched stock dashboard (no plugins, no Ringworm patches). The boot after that goes back to the normal Ringworm setup automatically. Nothing is written to NAND.
- **View keys** - shows the CPU key and DVD key. Both are masked with dots by default; press **A** to unmask them and **A** again to mask them. The footer changes between `A Unmask` and `A Mask` next to `B Back`.
- **View temperatures** - live readings from all available SMC sensors: CPU, GPU, EDRAM and motherboard, plus the fan percentage. It polls the SMC once a second while the pane is open.
- **Dump NAND** - read-only raw NAND backup. The destination picker slides into the right-hand pane instead of popping up a dialog: choose any available writable destination with up/down, press **A Dump** to start, or **B Back** to leave. Progress and percentage show in the same pane while it writes `nanddump.bin`. The exploit USB is never offered as a destination, and the NAND itself is only ever read.
- **Reboot** and **Power off** both ask for confirmation first (`Cancel` / `Reboot` or `Cancel` / `Power off`).

### Custom boot animation

- The image embeds a small native WMV player (`fvboot.xex`). It writes straight to the persisted framebuffer and plays a 1280x720 WMV9 video with 48 kHz stereo WMA audio early in boot, before XAM and the dashboard are up. It doesn't rely on the dashboard or any plugin.
- The release image ships with a sample clip embedded in it. The Windows flasher or the Linux/macOS scripts can disable it so the stock Xbox 360 boot animation plays, keep whatever is already in the image, or replace it (Windows can convert any video; Linux/macOS can embed an already-compatible WMV9/WMA file).
- Custom videos are converted to 1280x720 WMV9 + 48 kHz stereo WMA (the Windows flasher uses Windows' own media encoder, with ffmpeg as an optional input normaliser) and embedded directly into the image along with its header (`FVANIM01`).

### Plugins and storage

- Normal boot loads plugins listed in `launch.ini` from attached storage when present.
- Eject boot / Safe Menu uses the same loader. Choosing **Boot normally** from the menu loads the dashboard with plugins as usual; **Boot without plugins** disables both RingwormLoader's plugin loader and DashLaunch's own plugin loader for that boot.
- Plug the exploit USB in before power-on and leave it connected while booting. No specific port or extra drive setup is required.

### Ringworm USB Flasher (Windows)

`RingwormUsbFlasher.exe` is a standalone Windows WPF utility for writing Ringworm images to a USB drive. It's the easiest way to put an image on a USB stick on Windows and is also what converts/embeds custom boot videos.

- Runs elevated and talks to the raw physical disk, so it sees USB drives even when Windows calls them "Local Disk" or they have no drive letter (including already-flashed raw/HFS+ drives).
- The internal system disk is protected and can't be selected. It runs read-only drive checks, locks and dismounts volumes on the target before writing, writes with write-through, flushes, and shows progress and the exact physical drive being erased.
- Two confirmations before writing: the erase checkbox and a warning showing the drive number, capacity and image. Flashing wipes the entire USB drive.
- Boot animation options: **Use image default**, **Stock Xbox 360 anim** (disables the custom animation) or **Custom video** (converts and embeds your own video on flash).
- Optional **Verify after writing** (reads back the written image/animation/header) and **Eject when finished**.
- Ships as a single `.exe` with the release and debug images embedded; you can also browse for any other `.img`/`.bin`.
- If you'd rather flash manually, Win32 Disk Imager, balenaEtcher and `dd` all work with the regular image as before.

### Linux and macOS tools

There's no full GUI flasher for Linux or macOS yet, so the scripts cover the same job (kinda)...

Note on custom videos for Linux/macOS: converting arbitrary videos to WMV9/WMA needs Windows Media Foundation, which isn't available there. The scripts will embed a 1280x720 WMV9/VC-1 + WMA `.wmv` file, and the default release image already has a clip; for automatic conversion of mp4/mkv/etc. use the Windows flasher.

### Debug image

Alongside the normal release image there's a trace-enabled debug image for troubleshooting. It writes a 64 KB boot trace to the exploit USB while booting; everything else is the same build. Normal users should stick with the release image.

## Use

[Download the latest](../../releases/latest) and write the regular `.img` as a **raw disk image** to a USB drive. Writing the image erases the drive; copying the `.img` file onto a formatted drive will not work. Insert the written USB drive before powering on an Xbox 360 running dashboard 17559. The console's NAND does not need to be changed.

- **Windows:** Use the included **Ringworm USB Flasher** (`RingwormUsbFlasher.exe`) or [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/). Select the image and the USB drive, then choose **Write**. The flasher also handles custom boot videos, verification and safe eject.
- **macOS:** Run `bash ringworm_flash_macos.command` (or double-click `ringworm_flash_macos.command` in Finder), which handles `diskutil unmountDisk`, writing to `/dev/rdiskN` and verifying the result. You can also use [balenaEtcher](https://etcher.balena.io/) if you prefer a GUI.
- **Linux:** Run `ringworm_flash_linux.sh` (add `--stock` or `--video clip.wmv` if you want to change the animation). Or use [`dd`](https://man7.org/linux/man-pages/man1/dd.1.html) manually: identify and unmount the USB drive's partitions, then write to the whole device (replace `/dev/sdX` with the correct device):

  ```sh
  sudo dd if=/path/to/downloaded.img of=/dev/sdX bs=4M status=progress conv=fsync
  ```

Check the image's SHA-256 against the value on the release page.

For the full step-by-step guide, Safe Menu reference, plugin and boot animation docs and troubleshooting, see the [Wiki](../../wiki).

## Credits

Original Ringworm work: Máté and Pheeeeenom independently found the HFS+ bug. Máté Kukri and Lander Brandt independently found the [IPTV flaw](https://github.com/InvoxiPlayGames/x360-research/blob/master/exploits/iptv_session_key_overflow.md). [Xbox360FullChain](https://github.com/kmx360/Xbox360FullChain) by kmx360 documents Máté's USB-to-hypervisor path; Ringworm keeps XAM running to reach the dashboard.

Stuff added on top of the original chain came from these people and projects:

- **[XeUnshackle](https://github.com/Byrom90/XeUnshackle)** by **Byrom90** - the freeboot/hypervisor/kernel patch set, DashLaunch boot flow, and the video format/reference used by the boot animation player and video converter.
- **DashLaunch** by cOz and contributors - `launch.xex`, `launch.ini` plugin loading and the title redirect the loader builds on.
- **BadUpdate** and **FreeMyXe** - the BadUpdate syscall `0xD` backdoor, launch/RMCI helpers and the eject-boot command reference.
- **Garzol's Custom Boot Animations** - the sample boot animation clip bundled in the release image.
- **Google Sans** (Google Fonts, SIL Open Font License) - font used in the Safe Menu and the Windows flasher.
- **FFmpeg** - optional video normalisation in the flasher's custom video converter.
- **xorloser's XexTool** - XEX compression, signing and inspection used while building and checking images.
- SMC, LED and Ring of Light reference material: the **Free60 wiki**, **XenonLibrary**, **wurthless-elektroniks/smc360**, **Santroller**'s Xbox 360 RF module notes and **DrTrinity**'s front-panel write-up.

<!--
<p align="center">
  <img src="res/ringworm_logo.png" alt="Ringworm logo" width="480">
</p>

# Ringworm

**An Xbox 360 boot chain from HFS+ to the hypervisor.**

Ringworm starts from a raw USB image on 17559. An HFS+ root-thread name overwrite starts kernel ROP; the IPTV RSA overflow then supplies a hypervisor return address. A short stage loads FreeMyXe, hands control back to XAM, and lets the signed dashboard boot. The NAND and `extended.bin` stay untouched. No CPU key or HDD payload is required.

![The HFS+ stack overwrite leads to kernel ROP; the IPTV stack overwrite leads to hypervisor code, which returns the console to dashboard boot.](docs/chain.svg)

The 303-character copy reaches the kernel return address and stops four bytes before the caller frame XAM needs to finish booting.

The source and build inputs are private while hardware testing continues.

## Use

[Download the latest](https://github.com/Pheeeeenom/Ringworm/releases/latest) and write the regular `.img` as a **raw disk image** to a USB drive. Writing the image erases the drive; copying the `.img` file onto a formatted drive will not work. Insert the written USB drive before powering on an Xbox 360 running dashboard 17559. The console's NAND does not need to be changed.

- **Windows:** Use [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/). Select the image and the USB drive, then choose **Write**.
- **macOS:** Use [balenaEtcher](https://etcher.balena.io/). Choose **Flash from file**, select the USB drive, then flash.
- **Linux:** Use [`dd`](https://man7.org/linux/man-pages/man1/dd.1.html). Identify and unmount the USB drive's partitions, then write to the whole device (replace `/dev/sdX` with the correct device):

  ```sh
  sudo dd if=/path/to/downloaded.img of=/dev/sdX bs=4M status=progress conv=fsync
  ```

Check the image's SHA-256 against the value on the release page.

## Credits

Máté and I independently found the HFS+ bug. Máté Kukri and Lander Brandt independently found the [IPTV flaw](https://github.com/InvoxiPlayGames/x360-research/blob/master/exploits/iptv_session_key_overflow.md). [Xbox360FullChain](https://github.com/kmx360/Xbox360FullChain) documents Máté’s USB-to-hypervisor path; Ringworm keeps XAM running to reach the dashboard. The runtime patches come from [FreeMyXe](https://github.com/FreeMyXe/FreeMyXe).
-->
