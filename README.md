# Shell Topology Optimization

Topology optimization of a dome/shell structure to minimize weight while preserving structural strength under realistic loading.

## Geometry

| Property | Value |
|----------|-------|
| Diameter | ~142 mm |
| Height | 150 mm (Z: 25 → 175) |
| Shape | Symmetric dome/cylinder about Z-axis |
| Files | `input/shell.step` (CAD), `input/shell.stl` (surface mesh) |
| Triangle count | 12,032 |

## Problem Definition

| | Description |
|-|-------------|
| **Boundary condition** | Bottom face (Z = 25) fully fixed |
| **Load 1** | High lateral force on side wall |
| **Load 2** | High force on dome top |
| **Objective** | Minimize volume (weight) |
| **Constraint** | Maintain structural strength / stiffness |
| **Method** | SIMP (Solid Isotropic Material with Penalization) |

## Planned Pipeline (Ubuntu)

```
input/shell.step
  → Gmsh              # STEP → tetrahedral volume mesh (.msh)
  → FEniCSx (dolfinx) # FEM linear elasticity solver
  → SIMP loop         # iterative density update (40–100 iterations)
  → ParaView          # visualize density field → material to remove
```

### Key SIMP Parameters

| Parameter | Typical value | Effect |
|-----------|--------------|--------|
| Volume fraction `vf` | 0.3–0.5 | Target % of material to keep |
| Penalization `p` | 3 | Drives density toward 0 or 1 |
| Filter radius `r` | 1.5–3× mesh size | Minimum feature size |

## Ubuntu Setup

### 1. System dependencies

```bash
sudo apt update
sudo apt install -y paraview freecad python3-pip python3-venv
```

### 2. Python environment

```bash
cd ~/topo_op
python3 -m venv .venv
source .venv/bin/activate
pip install gmsh numpy scipy matplotlib pyvista
```

### 3. FEniCSx (dolfinx) — the FEM solver

```bash
conda create -n fenicsx -c conda-forge fenics-dolfinx mpich
conda activate fenicsx
pip install gmsh pyvista
```

> FEniCSx is Linux/Mac native — no WSL needed on Ubuntu.

### 4. Alternative: Kratos Multiphysics

```bash
pip install KratosMultiphysics
```

Kratos has a built-in `TopologyOptimizationApplication` and a GUI (GiD).

## Repository Structure

```
topo_op/
├── input/
│   ├── shell.step       # Source CAD geometry (use this for meshing)
│   └── shell.stl        # Surface mesh (reference / visualization)
├── scripts/             # Python pipeline scripts (to be added)
├── output/              # Optimization results (gitignored)
├── README.md
└── .gitignore
```

## Next Steps

- [ ] Transfer repo to Ubuntu
- [ ] Install FEniCSx + Gmsh
- [ ] Write meshing script (`scripts/01_mesh.py`)
- [ ] Write FEM + SIMP script (`scripts/02_optimize.py`)
- [ ] Visualize result in ParaView
- [ ] Export optimized geometry back to STL for manufacturing

## References

- [A 99 line topology optimization code (Sigmund 2001)](https://link.springer.com/article/10.1007/s001580050176) — canonical SIMP reference
- [FEniCSx docs](https://docs.fenicsproject.org/)
- [Gmsh docs](https://gmsh.info/doc/texinfo/gmsh.html)
- [Kratos TopologyOptimizationApplication](https://github.com/KratosMultiphysics/Kratos/tree/master/applications/TopologyOptimizationApplication)
