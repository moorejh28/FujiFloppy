# FujiFloppy v1.0

**Copy. Power on. Select. Play.**

FujiFloppy turns a compatible FujiNet into a dedicated, offline ATR disk-image launcher for Atari 8-bit computers. Copy your legally obtained ATR files onto a microSD card, power on the Atari, select a title with the joystick or keyboard, and play. No Wi-Fi setup, traditional CONFIG menu, or manual disk mounting is needed.

FujiFloppy is an independent derivative of [FujiNet](https://github.com/FujiNetWIFI/fujinet-firmware), based on firmware v1.6.1 (`d7a5b2faac61a7889874849bf5db6f82718e42c1`). Its native 6502 menu is embedded in the ESP32 flash filesystem. **Thanks FujiNet Team!** The [A8PicoCart](https://github.com/robinhedwards/A8PicoCart) inspired the simple menu experience.

This was vibe coded with GPT 6.2 Sol. As such, I make no claims about the quality or usefulness of the source code. Turn back now!

## Features

- Automatic startup into FujiFloppy, without an intermediate mount-and-boot screen.
- Local SD card ATR and folder browsing, alphabetical ordering, folders first, and 16 entries per page.
- Joystick and keyboard navigation; automatic read-only mounting and booting from D1:.
- SD card initialization recovery and refresh with the R key.
- A complete Atari and FujiNet power cycle returns to the menu, not the last game.

## Download

Open [Releases](../../releases) and select FujiFloppy v1.0:

- `FujiFloppy-v1.0-firmware.zip`: flashable firmware. Keep it zipped.
- `FujiFloppy-v1.0-source.zip`: modified firmware source, launcher assembly, build tools, documentation and tests. Use this named source asset rather than GitHub's automatically generated archives, especially if the repository is an upstream fork or documentation-only repository.

## Hardware compatibility

The initial binary targets `fujinet-atari-v1` (ESP32 WROVER, 16 MB flash, 8 MB PSRAM and Atari v1 pinmap). It has been tested successfully on the developer's Atari/FujiNet setup. Compatibility with every hardware revision is not established. Confirm your board matches the target before flashing. Do not use this binary on other flash sizes or ESP32-S3 variants. Other boards need a matching build and hardware validation.

## Installation

1. Back up your SD card and existing `fnconfig.ini`, and keep the official firmware for your hardware available for recovery.
2. Download the [official FujiNet Flasher](https://github.com/FujiNetWIFI/fujinet-flasher/releases) and the FujiFloppy firmware ZIP from Releases.
3. Turn off the Atari, disconnect FujiNet from SIO, and connect it to your computer with a USB data cable.
4. Open the flasher, select the serial port and Atari 8-bit platform, and choose the FujiFloppy ZIP under **Custom Firmware File**. Click **Flash FujiNet Firmware** and wait for completion. Do not disconnect during flashing.
5. Quit the flasher and disconnect USB. Insert a compatible FAT32 microSD card containing your ATR files and folders. No launcher ATR or `fnconfig.ini` is required on a clean card. FujiNet may create a configuration file during use.
6. Reconnect FujiNet to the powered-off Atari and power on. FujiFloppy should appear automatically.

## Menu controls

| Control | Action |
|---|---|
| Joystick up/down or keyboard arrows | Select file or folder |
| Joystick left/right or keyboard arrows | Change page |
| FIRE or RETURN | Open folder or boot ATR |
| ESC | Return to parent folder |
| R | Refresh directory and retry SD initialization |

To return to FujiFloppy after playing, completely power off both devices, including independent USB power, then power on again. Atari RESET alone is not guaranteed to return to the menu.

## Limitations and recovery

This version is intentionally a single-disk, read-only launcher. Write-dependent software, multidisk workflows and non-ATR images are outside its tested scope. Some XL/XE software may require holding OPTION during the boot countdown to disable BASIC. System-generated folders such as `System Volume Information` may appear. Automatic network connections are bypassed, but the underlying firmware still contains other peripheral and networking code.

If the menu is empty or reports a directory error, ensure the SD card is fully inserted, then press R. For firmware recovery, use FujiNet Flasher to restore the official firmware appropriate for your hardware. Restore your backed-up SD configuration if needed.

## Building from source

Download and extract the named source ZIP from Releases. See `fujifloppy/docs/BUILD.md` inside it for toolchain setup, build instructions and dependency information. The modified firmware uses upstream v1.6.1 and PlatformIO's `fujinet-atari-v1` environment. The launcher can be rebuilt with the included Python assembler, and the archive contains regression tests and the original upstream license notices.

## License and acknowledgments

FujiFloppy is distributed under the GNU General Public License version 3; see [LICENSE](LICENSE). The corresponding source and build scripts are available in the named source release asset. Original FujiNet and third-party copyright and license notices apply. FujiFloppy modifications include direct offline startup, a dedicated SD browser, SD recovery and the native Atari menu. This project is independent of, and not an official release or endorsement by, the FujiNet team. No warranty is provided.
