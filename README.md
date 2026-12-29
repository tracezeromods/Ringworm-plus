

<p align="center">
  <img src="res/ringworm_logo.png" alt="Ringworm logo" width="420">
</p>

<p align="center">

  <img src="https://github.com/tracezeromods/Ringworm-plus/blob/main/docs/flasher.png?raw=true" alt="Ringworm USB Flasher" width="480">
  </a>
  &nbsp;&nbsp;
  <img src="https://github.com/tracezeromods/Ringworm-plus/blob/main/docs/safemenu.jpeg?raw=true" alt="Ringworm Safe Menu" width="360">
</p>



https://github.com/user-attachments/assets/0d04333c-0675-4848-bcc2-76a18834be86




# Ringworm

**An Xbox 360 boot chain from HFS+ to the hypervisor.**

Ringworm starts from a raw USB image on 17559. An HFS+ root-thread name overwrite starts kernel ROP; the IPTV RSA overflow then supplies a hypervisor return address. A short stage applies the XeUnshackle freeboot patch set, hands control back to XAM, and lets the signed dashboard boot. The NAND and `extended.bin` stay untouched. No CPU key or HDD payload is required.

![The HFS+ stack overwrite leads to kernel ROP; the IPTV stack overwrite leads to hypervisor code, which returns the console to dashboard boot.](docs/chain.svg)

The 303-character copy reaches the kernel return address and stops four bytes before the caller frame XAM needs to finish booting.

> **Source code notice:** The source code and build inputs for this release are not public. They won't be released until the original Ringworm source code is made public. For now this project ships as prebuilt images and tools only.


## RingwormLoader

### Check out the [Wiki](https://github.com/tracezeromods/Ringworm-plus/wiki)

- Replaces the old tiny `xxxx.xex` stage with a full loader. It applies the freeboot/hypervisor/kernel patches through the BadUpdate backdoor, loads `launch.xex` (DashLaunch) before the dashboard starts, and keeps the normal signed-dashboard boot path working.
- Runs entirely from the exploit USB. Nothing else needs to be connected to boot.
- Loads plugins listed in `launch.ini` from attached storage on a normal boot (xbdm, JRPC2, stealth servers, etc.). If the storage is still settling after remounting, it retries the open instead of silently missing the plugin.
- **Boot without plugins** skips plugin loading completely, including DashLaunch's own plugin loader, so nothing from `launch.ini` gets loaded at all.
- The normal boot path is unchanged: boot video, audio, plugins and the dashboard all come up as usual.


[Download the latest](../../releases/latest) and write the regular `.img` as a **raw disk image** to a USB drive. Writing the image erases the drive; copying the `.img` file onto a formatted drive will not work. Insert the written USB drive before powering on an Xbox 360 running dashboard 17559. The console's NAND does not need to be changed.

- **Windows:** Use the included **Ringworm USB Flasher** (`RingwormUsbFlasher.exe`) or [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/). Select the image and the USB drive, then choose **Write**. The flasher also handles custom boot videos, verification and safe eject.
- **macOS:** Run `bash ringworm_flash_macos.command` (or double-click `ringworm_flash_macos.command` in Finder), which handles `diskutil unmountDisk`, writing to `/dev/rdiskN` and verifying the result. You can also use [balenaEtcher](https://etcher.balena.io/) if you prefer a GUI.
- **Linux:** Run `ringworm_flash_linux.sh` (add `--stock` or `--video clip.wmv` if you want to change the animation). Or use [`dd`](https://man7.org/linux/man-pages/man1/dd.1.html) manually: identify and unmount the USB drive's partitions, then write to the whole device (replace `/dev/sdX` with the correct device):

  ```sh
  sudo dd if=/path/to/downloaded.img of=/dev/sdX bs=4M status=progress conv=fsync
  ```

Check the image's SHA-256 against the value on the release page.

## Credits

Original Ringworm work: Máté and Pheeeeenom independently found the HFS+ bug. Máté Kukri and Lander Brandt independently found the [IPTV flaw](https://github.com/InvoxiPlayGames/x360-research/blob/master/exploits/iptv_session_key_overflow.md). [Xbox360FullChain](https://github.com/kmx360/Xbox360FullChain) by kmx360 documents Máté's USB-to-hypervisor path; Ringworm keeps XAM running to reach the dashboard.

Stuff added on top of the original chain came from these people and projects:

- **[XeUnshackle](https://github.com/Byrom90/XeUnshackle)** by **Byrom90** - the freeboot/hypervisor/kernel patch set, DashLaunch boot flow, and the video format/reference used by the boot animation player and video converter.
- **DashLaunch** by cOz and contributors - `launch.xex`, `launch.ini` plugin loading and the title redirect the loader builds on.
- **BadUpdate** and **FreeMyXe** - the BadUpdate syscall `0xD` backdoor, launch/RMCI helpers and the eject-boot command reference.
- **Garzol's Custom Boot Animations** - the sample boot animation clip bundled in the release image.
- **Google Sans** (Google Fonts, SIL Open Font License) - font used in the Safe Menu and the Windows flasher.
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
