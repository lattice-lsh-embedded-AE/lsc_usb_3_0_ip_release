# Lattice USB 3.0 Device Controller Releases

Release index of the Lattice USB 3.0 device controller IP.
The deliverables are attached to the GitHub Release page of each tag; this repository
holds the overview, the compatibility table and the release notes.

Target device (AiC demo board): LIFCL-40-8MG289I.

## Release contents (per tag vX.Y.Z)

- **IPK**: encrypted controller RTL, the `lsc_usb` firmware driver (C) and example
  constraints. Installed in Radiant or Propel.
- **Evaluation project**: the AiC demo design (UVC with RW10 / YUY2 test pattern,
  Extension Unit, DFU, EP0 control) and its prebuilt bitstream.
- **USB Tools**: Windows UVC viewer (streaming and firmware update).
- **Documents**: IP User Guide, Quick Demo, UVC Viewer guide (PDF).
- **Test report**: class-function and USB-IF reports, when available for the release.

## Version compatibility

| Release | IPK          | Controller | Driver        | Register ABI | Eval design          | Tools | Radiant |
| ------- | ------------ | ---------- | ------------- | ------------ | -------------------- | ----- | ------- |
| v0.2.21 | 0.2.21       | 0x0218     | 0x0103 (v1.3) | 0x0101       | AiC demo, FW 4.1.0.0 | 1.8.0 | 2026.1  |

- IPK, controller and driver versions are independent.
- An evaluation project is valid only with the IPK in its row.
- The firmware must be built against the same register ABI as the IPK; the driver
  checks this at `lsc_usb_init`.

## Repository layout

- `README.md`: this overview and the compatibility table.
- `RELEASE_NOTES_v0.2.21.md`: changes, known issues and test status of the release.
- `usb3_dev_controller_32b_0.2.21.ipk`: the IPK.
- `aic_cam_ipk0.2.21_fw4100_10f0188.bit`: prebuilt AiC demo bitstream (firmware included).
- `reference design/`: AiC reference design project (`lifcl40_usb_AiC_bringup-4.1.0.0-ipk0.2.21.zip`).
- `Doc/`: documents (PDF).

## Getting started

1. Download the assets of the latest release from the Release page.
2. Follow the Quick Demo guide to program the demo bitstream and run it with the UVC viewer.
3. To integrate the controller, install the IPK and follow the IP User Guide.

## Documents

- Lattice_USB3.0_Device_Controller_UG_v0.1.pdf
- Lattice USB 3.0 IPK _Quick_Demo_v0.1.pdf
- Lattice UVC Viewer for USB3.0 IPK_v0.1.pdf
