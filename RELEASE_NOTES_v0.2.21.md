# v0.2.21 (2026-12-XX)   <!-- DRAFT: items marked TBD must be filled in before publishing -->

First formal release of the LIFCL-40 USB 3.x device controller IP.

## Components

| Part | Version |
| --- | --- |
| IPK `usb3_dev_controller_32b` (LIFCL-40) | 0.2.21 (same as the release version) |
| Controller | 0x0218 (commit 67033382) |
| Driver | 0x0103 (commit b29372ef) |
| Register ABI | 0x0101 |
| Evaluation project (AiC demo) | firmware 4.1.0.0 (0x4100, git 10f0188), USB PID 0xFC41, bcdDevice 0x4100 |
| USB Tools | UVC viewer 1.8.0 |
| IP User Guide | v0.1 |
| Quick Demo guide | v0.1 |
| Radiant | 2026.1 |

## IPK 0.2.21

- Controller 0x0218
  - Unified register map, register ABI 0x0101.
  - 32-bit datapath; SPI flash, I2C and console UART are inside the controller register file.
- Driver 0x0103 (v1.3)
  - The IPK carries the whole `usb3` driver tree (`core`, `class`, `app`).
  - `core` and `class` are the driver; `app` is the user-replaceable example application.
  - UVC multi-format: RW10 and YUY2 test pattern; Extension Unit.
  - DFU: plain DFU 1.1 interface; the viewer Firmware Update dialog works with it.
- Packaging
  - Supported family: LIFCL; the netlist is encrypted.
  - Built with Radiant 2026.1.

## Evaluation Projects

- AiC demo design on the LIFCL-40-8MG289I AiC board: one OV2740 camera on J1, RAW10 1920x1080 at 60 frames/s to the host,
  YUY2 1080p105 test pattern with a bouncing Lattice logo, Extension Unit, product name "Lattice USB3 UVC",
  firmware 4.1.0.0, VID 0x2AC1, PID 0xFC41, DFU interface "Lattice DFU".
- Bitstream: `aic_cam_ipk0.2.21_fw4100_10f0188.bit` (firmware included; PAR seed 20).
- Reference design project: `reference design/lifcl40_usb_AiC_bringup-4.1.0.0-ipk0.2.21.zip`.
- The bitstream and Propel memory file names carry the git id (stamped by the build scripts).

## Documents

- Lattice_USB3.0_Device_Controller_UG_v0.1
- Lattice USB 3.0 IPK Quick Demo v0.1
- Lattice UVC Viewer for USB3.0 IPK v0.1

## USB Tools

- UVC viewer 1.8.0 with the Firmware Update dialog (DFU 1.1). (TBD: change list.)

## Known Issues

- TBD (none known yet; to be confirmed after testing).
- YUY2 1080p105 test pattern: the host reports about 4 percent lost frames at 105 fps (device lost 0, no device-side error); it is the 3.5 Gbit/s mode on the test host.

## Test Status

| Suite                     | Result  |
| ------------------------- | ------- |
| UVC (Gen1 / Gen2)         | Working |
| CDC-ACM                   | TBD     |
| DFU                       | Working |
| USB-IF Chapter 9 (USB3CV) | TBD     |

Only results actually measured on hardware are to be entered; untested items are marked "not tested".
