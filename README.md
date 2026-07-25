# LineageOS for Moto Edge 70 / Moto X79 Air

Unofficial LineageOS releases for the Motorola Moto Edge 70 / Moto X79 Air
(codename: `roadstr`).

This project is not affiliated with Motorola or the LineageOS project.

## Releases

Download release assets from the repository's
[Releases](../../releases) page. Each release includes a SHA-256 checksum and
notes describing changes, known issues, and any manual validation still
required.

The full fastboot installer is larger than GitHub's per-asset upload limit. A
release may therefore be published as multi-part `.7z` files. Download every
part into the same directory and extract only the `.7z.001` file with 7-Zip.

## Current Build

| Field | Value |
| --- | --- |
| Version | LineageOS 23.2 UNOFFICIAL |
| Release date | 2026-07-25 |
| Device | Moto Edge 70 / Moto X79 Air (`roadstr`) |
| Android version | 16 |
| Fastboot bundle SHA-256 | `ea8940068ab2c8cb3784d26926e844ffae1721a64595d00733d28af4110ea4fa` |

## Installation

1. Back up all important data and sign out of Google accounts before flashing.
2. Unlock the bootloader. This project does not provide bootloader unlocking
   instructions or tools.
3. Download and verify every release-asset checksum.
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
