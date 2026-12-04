# Bicycle Crank Arm Model and FEA

This repository contains a 3D CAD model of a bicycle crank arm along with multiple Finite Element Analysis (FEA) simulation projects and result sets.

## Project Structure

- `Bicycle Crank Arm.SLDPRT`: SolidWorks 3D part file for the bicycle crank arm.
- `Bicycle crank arm first simulation.wbpj` (and `_files/`): First ANSYS project containing engineering data, mechanical models, and simulation results.
- `Bicycle crank arm second simulation.wbpj` (and `_files/`): Second iterative ANSYS project configuration and results.
- `Crank Arm Third Simulation.wbpj` (and `_files/`): Third iterative ANSYS project configuration and results.

## Tech Stack

- **CAD**: SolidWorks (`.SLDPRT`)
- **FEA / Simulation**: ANSYS (`.wbpj`, `.mechdb`, XML/MatML material definitions, journal files)

## Getting Started

1. **CAD Model**: Open `Bicycle Crank Arm.SLDPRT` using SolidWorks to view or modify the 3D geometry.
2. **Simulations**: Open any of the ANSYS project files (`.wbpj`) using ANSYS Workbench to inspect the mesh, boundary conditions, engineering data, and structural analysis results.

## Notes

- Certain large data files (such as `.dat` and large result `.rst` files) are excluded or omitted from direct version control via `.gitignore`.
