# Rover

Mobile rover base with 4-axis arm. Didactic project (ENFAPI).

![Rover v2](v2_completo.png)

## Rover v2

3D-printed mobile base: 190 x 210 mm plate, four wheels, a top frame with fenders and a scissor lift.

- Each wheel (55 mm) runs on its own printed shaft and 608 bearing
- Bearing supports are separate parts, with holes for the gear motors
- Every part fits a 256 x 256 mm print bed

![Base and wheels](v2_base_e_ruote.png)

### Parts to print

| File | Qty |
|---|---|
| `v2_base.stl` | 1 |
| `v2_telaio.stl` (top frame) | 1 |
| `v2_supporto_antdx_postsx_x2.stl` (bearing support) | 2 |
| `v2_supporto_antsx_postdx_x2.stl` (bearing support, mirrored) | 2 |
| `v2_perno_ruota_x4.stl` (wheel shaft) | 4 |
| `v2_ruota_sx_x2.stl` (wheel) | 2 |
| `v2_ruota_dx_x2.stl` (wheel, mirrored) | 2 |
| `v2_parafango_antdx_postsx_x2.stl` (fender) | 2 |
| `v2_parafango_antsx_postdx_x2.stl` (fender, mirrored) | 2 |
| `v2_porta_breadboard.stl` (breadboard holder) | 1 |
| `v2_sollevatore_base.stl` (lift base) | 1 |
| `v2_sollevatore_piattaforma.stl` (lift platform) | 1 |
| `v2_sollevatore_braccio_x4.stl` (lift arm) | 4 |
| `v2_sollevatore_carrello.stl` (lift carriage) | 1 |

Not printed: four 608 bearings, screws, motors and electronics.

### Other files

- `Rv_0.2.stl`: full v2 assembly, for viewing
- `rover_rv78_v2.f3d`: Fusion project
- `rover_rv78_v2.step`: full v2 assembly, editable in any CAD
- `next_update/`: revised shafts and wheels, not tested yet
- `v1/Rv_0.1.stl`: first version of the rover

## Arm

- 4 axes + motorised gripper (5 motors total)
- All axes: NEMA 17 stepper, planetary gearbox on A1 and A2
- Drivers: TMC2209
- Custom gripper, stepper-actuated
- Reach: 695 mm fully extended
- Mechanical design done from scratch in Shapr3D
- CAD: `v1/Ar_0.1.stl`

## Status

- Rover v2 base: built
- Rover v2 scissor lift: designed in CAD, not built yet
- Arm: CAD complete (27/08/2026), not built

## Known issue

The shafts and wheels in the main folder are the ones fitted on the real rover. They work, but if a wheel is pushed fully onto its shaft it touches the bearing support by about 0.5 mm.

## Next update

New shafts (46 mm instead of 44.5 mm) and wheels (8.2 mm bore instead of 8.0 mm) leave 1 mm between the wheels and the bearing supports. They are in `next_update/`. They are checked in CAD only and still have to be printed and tested on the real rover.

## Credits

Bearing supports: modified by Matteo Crivelli from a part by Davide Oliveri.

## License

MIT — see `LICENSE`.
