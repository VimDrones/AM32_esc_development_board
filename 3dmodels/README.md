# Component 3D models

KiCad resolves the board's model paths relative to the project directory using `${KIPRJMOD}`. Keep this directory alongside the PCB when copying the project.

- `KiCad/` contains models from the [KiCad 3D library](https://gitlab.com/kicad/libraries/kicad-packages3D). The files retain their author and license notices. See the [KiCad library license](KiCad/LICENSE.md) and each STEP header. The two files in `Package_DFN_QFN.3dshapes` carry GPL-3.0-or-later with the embedding exception stated in their headers.
- `Vimdrones/` contains the component files referenced from the Vimdrones model library. For the motor and SKRKAE switch, the STEP header uses the model basename in place of the workstation export path. Their geometry and author fields are unchanged.
