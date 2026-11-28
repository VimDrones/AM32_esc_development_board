# Vimdrones ESC Development Board v1.2

The TJA1051TK-3 CAN transceiver (U7) now uses 3.3 V on its VIO pin (pin 5). On v1.0 and v1.1 this pin was connected to 5 V. The transceiver's VCC supply (pin 3) remains at 5 V. [Hardware revision history](https://dev.vimdrones.com/products/vimdrones_esc_dev/#hardware-changelog)

- Open the [KiCad 10 project](vimdrones_esc_development_board.kicad_pro) to edit the schematic and PCB, or view the [schematic PDF](vimdrones_esc_development_board_v1_2.pdf). The PCB loads its [component models](3dmodels/) directly from the project directory.

The hardware design is distributed under the [GNU General Public License v3.0](LICENSE).
