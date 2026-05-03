# KH Instability Full Reproduction

This repository provides a full reproduction of the Kelvin–Helmholtz (KH) instability simulations presented in the paper.

The reproduction is performed using:
- **kh2d-solver** (numerical simulation)
- **official supplementary scripts** (figure generation & statistical analysis)

---

## Reproduction Workflow

The full reproduction process consists of three main steps:

1. **Run KH simulation (kh2d-solver)**
   - Generate velocity and density fields over time
   - Four test cases:
     - Basic shear
     - Double shear
     - Rotating flow
     - Forced turbulence

2. **Save simulation results**
   - Results are stored as **NetCDF (.nc) files**
   - Each file contains:
     - Velocity fields (`u`, `w`)
     - Density field (`rho`)
     - Vorticity
     - Grid (`x`, `z`) and time (`t`)

3. **Post-processing (supplementary scripts)**
   - Use official script: `desc_stats.py`
   - Generate:
     - Density contour + velocity quiver figures
     - Statistical analysis (entropy, complexity, normality tests)

---

## How to Run (Colab)

1. Open the notebook: full_reproduction.ipynb

2. Run all cells:

3. The notebook will automatically:
- Install required packages
- Run kh2d-solver for all cases
- Generate `.nc` files
- Execute supplementary scripts
- Display reproduced figures

❗ No additional file download or manual setup is required.

---

