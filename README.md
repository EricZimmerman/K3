# Annex K3

Klipper config (Kalico) for my Annex K3.

## Hardware

- Chube Conduction hotend, 0.5 mm nozzle
- Sherpa Micro extruder
- BTT Octopus Pro 1.1 (H723); Watterott TMC5160HV for XY, TMC2240 for everything else
- Beacon probe (contact), Z tilt, nozzle brush
- Filament motion and switch sensors
- Boxxy/Provok3d bed, metal party plate

## Config layout

- `printer.cfg`: includes, plus this printer's values for the shared macros. The comments there say what each value
  does.
- `common/`: [klipper-common](https://github.com/EricZimmerman/klipper-common), the macros shared by all my printers
  (PRINT_START/END, purge, park, LEDs, filament, Spoolman). Cloned here, not part of this repo; its README has a
  "Where to adjust what" table.
- `config/*.cfg`: this printer's hardware (MCUs, steppers, Beacon, heaters with MPC values, fans, sensors, LEDs).

## Slicer side

OrcaSlicer presets for this printer are in klipper-common's
[`orca/`](https://github.com/EricZimmerman/klipper-common/tree/main/orca) folder.

- First-layer Z: `z_offset` in `printer.cfg` is the base; per-filament changes are in the Orca filament presets
  (Filament start G-code: `SET_GCODE_OFFSET Z_ADJUST=<mm> MOVE=1`).
- Pressure advance, retraction and flow are set per filament in Orca, not in Klipper.
- Meshes are adaptive and never saved.
