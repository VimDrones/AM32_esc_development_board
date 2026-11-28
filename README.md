# Vimdrones ESC Development Board

<a href="https://shop.vimdrones.com/products/vimdrones-esc-development-board" target="_blank">Purchase Link</a>

**Hardware v1.2** · [Schematic PDF](vimdrones_esc_development_board_v1_2.pdf) · [KiCad 10 project](vimdrones_esc_development_board.kicad_pro) · [3D models](3dmodels/)

On v1.2, the CAN transceiver (U7, TJA1051TK-3) uses 3.3 V on VIO (pin 5), down from 5 V on v1.0 and v1.1. VCC (pin 3) remains at 5 V. [Hardware revision history](https://dev.vimdrones.com/products/vimdrones_esc_dev/#hardware-changelog)

### Firmware Support

When building [AM32 firmware](https://github.com/am32-firmware/AM32) for this board, select the `VIMDRONES_L431_CAN` target for DroneCAN support or `VIMDRONES_L431` for a build without DroneCAN.

### 3D View

<p align="center">
  <a href="images/vimdrones_esc_development_board.png?raw=true">
    <img src="images/vimdrones_esc_development_board_preview.png" alt="Top view of the Vimdrones ESC Development Board" width="220">
  </a>
</p>

### Pinout (v1.0)
![Vimdrones ESC Dev v1.0 Pinout](images/vimdrones_esc_dev_pinout.png)

### Debug Wiring 
![Vimdrones ESC Dev STLink Wiring](images/vimdrones_stlinkv3_probe_am32_esc_wiring_diagram.png)
