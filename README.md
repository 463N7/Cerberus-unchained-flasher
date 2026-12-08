# Cerberus Unchained web flasher

[Open the flasher](https://463n7.github.io/Cerberus-unchained-flasher/) ·
[December 8 rev154 integration release](https://github.com/463N7/Cerberus-unchained-flasher/releases/tag/v0.1.0-dev.rev154-pr11-20261208)

This repository contains only the built public installer, matched firmware
images, SD downloads, user guides and redistribution notices. Firmware source,
development history, pull requests, tests and board diagnostics are not included.

Use desktop Chrome or Edge with a production S3/C5 Cerberus and a USB data
cable. The installer checks all nine image hashes before any device write.
The selected pair remains rev154 / C5 78, protocol 2. This is the December 8
PR #11 integration package (release ID `rev154-pr11-20261208`), rebuilt from
merged source with all nine image hashes verified. It is a local-testing build:
the upstream host-fixture gate is currently red; see the release notes for its
validation status and service limits.

## December 8 PR #11 integration refresh

This immutable package was rebuilt from merged PR #11 (`b8126c9`) as a matched
S3, C5 and bridge set. The firmware version label remains rev154, so this
release ID distinguishes the December 8 integration package from the earlier
December 5 maintenance package. Build and package integrity checks passed;
this exact package has not yet been installed on physical hardware.

## Existing rev154 maintenance behavior

This update makes Recon Live Watch identify scan/capture errors, muted alerts,
disabled categories and limited coverage instead of showing a generic waiting
state. Optional activity buffers now prefer PSRAM, and a timed-out C5 Wi-Fi
bank can request one fresh scan generation without treating partial or stale
results as current.

## SD card and manual uploads

The flasher's SD section provides the asset ZIP, checksum and copy instructions.
The rev149 SD pack is byte-for-byte current with the rev154 resource builder, including sample TXT/EPUB books and AVI video. Existing users do not need to recopy it; new users can merge it with existing assets. The upload-profile
example is empty, with every service disabled. Keep completed profiles private.
See [the setup guide](https://463n7.github.io/Cerberus-unchained-flasher/guides/wardrive-uploads.html).

## Extra C5 modules

[Flash WROOM expansion modules over USB-to-UART](https://463n7.github.io/Cerberus-unchained-flasher/#expansion-flasher)
using the new separate installer. It programs one ESP32-C5-WROOM-1 / WROOM-1U
at a time with a three-file expansion image, then verifies the written bytes.
The page includes TX/RX wiring, regulated 3.3 V power, BOOT/RESET steps,
runtime SPI assignments, a binary download and a local report for each module.
This profile requires at least 4 MB flash and differs from the onboard C5 image.
Build and mocked installer checks pass; physical expansion-board acceptance
remains pending. The separate expansion image is rev154 / protocol 3, capability revision 1. Its runtime implementation is unchanged from rev149 and is compatible with the rev154 main firmware.

## Add GPS

[GPS wiring and receiver profiles](https://463n7.github.io/Cerberus-unchained-flasher/#gps-pinout)
are on the flasher page, below the SD section. Rev154 receives NMEA on S3 GPIO1
from the GPS module's TX output. The full pinout also shows GPS RX to S3 GPIO2
and GPS PPS to GPIO46. Use 3V3 or 5V for power according to your GPS board's
requirements; UART/PPS signals must still match the S3's logic levels. RX and
PPS connections are optional in rev154. It receives NMEA without sending commands, and can use configured PPS edges for timing; select NOT WIRED for omitted TX/PPS connections. Physical PPS timing acceptance remains unverified. LC29H reception/fix has been tested; ATGM336H has a firmware preset
but remains physically unverified.

## Credits and notices

Credit to the Sentinel foundation, @valleytechsolutions, JustCallMeKoko and
the [ESP32 Marauder contributors](https://github.com/justcallmekoko/ESP32Marauder).
Retain all included licenses and notices when redistributing.
[Complete distribution notices](notices.txt) include the retained ESP32 Marauder
MIT notice and the other firmware, installer, fonts and data notices. This
acknowledgment does not change those licenses or imply upstream endorsement.

## Publication

GitHub Pages serves the root of main with .nojekyll. Updates are reviewed,
validated static exports from the private development repository. Never push
firmware source/history, credentials, captures, reports or device backups here.
The site's JavaScript and firmware binaries are public downloads by design.
