# Rover

Mobile rover base with 4-axis arm. Didactic project (ENFAPI).
Year 1: mobile base.
Year 2: robotic arm.

## Design choices

**Rover**
- Differential drive
- Steel plate chassis
- Dual Arduino architecture
- Motor drivers: BTS7960 / Cytron (TBD)

**Arm**
- 4 axes + motorised gripper (5 motors total)
- All axes: NEMA 17 stepper, planetary gearbox on A1 and A2
- Drivers: TMC2209
- Custom gripper, stepper-actuated
- Reach: 695 mm fully extended
- Mechanical design done from scratch in Shapr3D

## Status

Rover: CAD complete. (17/08/2026)
Arm: CAD complete (27/08/2026). 
Not built 

CAD files in `/cad`.

## License

MIT — see `LICENSE`.
