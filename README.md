# LineageOS for Moto Edge 70 / Moto X70 Air

Unofficial LineageOS releases for the Motorola Moto Edge 70 / Moto X70 Air
(codename: `roadstr`).

This project is not affiliated with Motorola or the LineageOS project.

## Releases

Download release notes and checksums from the repository's
[Releases](../../releases) page. The complete fastboot installer is hosted as a
single ZIP in the [SourceForge LineageOS download
folder](https://sourceforge.net/projects/roadstr-custom-os/files/LineageOS/).

## Build Info

| Field | Value |
| --- | --- |
| Version | LineageOS 23.2 UNOFFICIAL |
| Device | Moto Edge 70 / Moto X70 Air (`roadstr`) |
| Android version | 16 |
| Stock firmware base | Releases through 2026-08-15: `XT2601-2_ROADSTR_RETEU_16_W1WRS36.39-25-2-1`<br>Releases from 2026-09-06: `XT2601-2_ROADSTR_RETEU_16_W1WRS36.39-115-2` |

The fastboot bundle includes the required base-firmware payloads and flashes
them in the required order. There is no need to separately flash the matching
stock Motorola firmware before installing a release.

## Installation

1. Back up all important data and sign out of Google accounts before flashing.
2. Unlock the bootloader. This project does not provide bootloader unlocking
   instructions or tools.
3. Download the fastboot ZIP and verify its published SHA-256 checksum.
4. Extract the fastboot installer and run `flash-all.sh` on Linux/macOS or
   `flash-all.bat` on Windows.
5. Follow the installer prompts. It targets slot `a` and never wipes user data
   unless explicitly confirmed.

Flashing custom software can erase data, make the device unbootable, and may
affect warranty or support. You assume all responsibility for using these
releases.

## Google Apps

LineageOS does not include Google applications. Any optional Google Apps
package is distributed separately and must be flashed from recovery after the
base system is installed. Only use packages whose licence permits your use and
redistribution.

## Source and Issues

Report reproducible issues with the release version, whether the installation
was clean or dirty, and relevant logs. Do not include personal data, account
details, or device serial numbers in public reports.
