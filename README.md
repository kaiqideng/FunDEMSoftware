# FunDEM and FunDEMSPH

**FunDEM** simulates contact, motion and fracture in assemblies of spheres and irregular particles using the discrete element method (DEM). Irregular particles are represented by level sets.

**FunDEMSPH** couples fluids and solids using smoothed particle hydrodynamics (SPH) and DEM. You can follow a jet striking a plate or a moving object settling in water.

## Download for Windows x64

| Application | Download | When to choose it |
| --- | --- | --- |
| FunDEM 2.0.1 | [CPU](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.0.1/FunDEM-Workbench-Windows-x64.zip) | Run DEM simulations on the CPU without an NVIDIA GPU. |
| FunDEM 2.0.1 | [CUDA](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.0.1/FunDEM-Workbench-Windows-CUDA-x64.zip) | Choose CPU, GPU or Hybrid for DEM simulations. |
| FunDEMSPH 0.1.0 | [CPU and GPU](https://github.com/kaiqideng/FunDEMSoftware/releases/download/sph-v0.1.0/FunDEMSPH-Windows-x64.zip) | Run fluid and coupled fluid–solid simulations on the CPU or one NVIDIA GPU. |

Extract the entire ZIP. Open `Windows/FunDEM.exe` or `Windows/FunDEMSPH.exe` and keep the files in the extracted folder together. The packages include the runtime libraries. You do not need to install the CUDA Toolkit.

For GPU execution, use an NVIDIA GPU with compute capability 7.5 or later and a driver compatible with CUDA 13.2 for FunDEM or CUDA 12.9 for FunDEMSPH. The release pages include checksums and hardware details for [FunDEM](https://github.com/kaiqideng/FunDEMSoftware/releases/tag/2.0.1) and [FunDEMSPH](https://github.com/kaiqideng/FunDEMSoftware/releases/tag/sph-v0.1.0).

## Run your first example

1. Choose **File → Built-in Examples**. In FunDEM, open **Small-scale Examples → Sphere rebound**. In FunDEMSPH, open **Water impact on a square column**.
2. Open **Simulation Plan → Run Preparation**. Keep the example's time step and output interval. Choose **CPU** for a first run or select **GPU** and a compatible device.
3. Click **Add to Queue**, then **Run**. Projects run one at a time in queue order.
4. Open **Results → Animation**. Watch the sphere rebound from the floor or the water split around the column.

For a plot of the bounce height, follow [the Sphere rebound example](EXAMPLE_GUIDE.md#run-sphere-rebound). For a moving solid, try [L-shaped block settling](FunDEMSPH/EXAMPLE_GUIDE.md#l-shaped-block-settling).

## Build your own model

- **FunDEM** — Define particle materials, contact pairs and geometries in **Model**. In **Simulation Plan**, add particle instances to an event and specify loads, prescribed motion or bonds. For two irregular particles, **Surface patch** estimates the bond area from the smaller of the two facing patches.
- **FunDEMSPH** — In **Simulation Plan → SPH Settings**, set the fluid properties and wall sampling, then select **Lock**. Add a **Fluid Block** to fill a region or a **Fluid Jet** to inject fluid over time. Enable **Fluid boundary** on each solid that interacts with the fluid.

## Reopen a project or continue a run

Use **File → Open Project...** and select the `.fundem.json` file. Keep the project folder together when you move it. Both applications load recorded frames from `results/` beside the project file. Manual exports go to the adjacent `exports/` folder by default.

- **Pause** and **Resume** control the active calculation.
- **Terminate** saves a restart point at a completed step. To continue unfinished work with a valid restart point, add the project to the queue again.
- **Reset** deletes the project's recording and restart data after confirmation. It keeps the model, input files and manual exports.

## Guides

| Application | User manual | Built-in examples |
| --- | --- | --- |
| FunDEM | [Model setup, simulation and results](USER_MANUAL.md) | [14 DEM projects](EXAMPLE_GUIDE.md) |
| FunDEMSPH | [Fluid settings and coupled simulations](FunDEMSPH/USER_MANUAL.md) | [4 SPH projects](FunDEMSPH/EXAMPLE_GUIDE.md) |

Both applications use the open-source [FunDEMGamma](https://github.com/kaiqideng/FunDEMGamma) computational core. FunDEMSPH uses [SPHinXsys](https://github.com/Xiangyu-Hu/SPHinXsys) for fluid dynamics.
