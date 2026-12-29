# FunDEM and FunDEMSPH

Choose a Windows desktop application for your simulation.

- **FunDEM** uses the discrete element method (DEM) to simulate particle motion, contact and bond fracture. You can mix spheres and irregular particles in the same model.
- **FunDEMSPH** adds fluid flow using smoothed particle hydrodynamics (SPH). Use it for free surfaces, jets and two-way interaction between a liquid and moving solids.

[Windows downloads](#download-for-windows-x64) · [First simulation](#run-your-first-example) · [Reopen a project](#reopen-or-continue-a-project) · [User guides](#guides)

## Download for Windows x64

| Application | Choose this package for | Download |
| --- | --- | --- |
| [FunDEM 2.0.1](https://github.com/kaiqideng/FunDEMSoftware/releases/tag/2.0.1) | DEM on the CPU. No NVIDIA GPU required. | [CPU ZIP](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.0.1/FunDEM-Workbench-Windows-x64.zip) |
| [FunDEM 2.0.1](https://github.com/kaiqideng/FunDEMSoftware/releases/tag/2.0.1) | DEM on the CPU, one NVIDIA GPU or both in Hybrid mode. | [CUDA ZIP](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.0.1/FunDEM-Workbench-Windows-CUDA-x64.zip) |
| [FunDEMSPH 0.1.0](https://github.com/kaiqideng/FunDEMSoftware/releases/tag/sph-v0.1.0) | Fluid flow or coupled SPH–DEM on the CPU or one NVIDIA GPU. | [CPU and GPU ZIP](https://github.com/kaiqideng/FunDEMSoftware/releases/download/sph-v0.1.0/FunDEMSPH-Windows-x64.zip) |

**Getting started without a GPU?** Download the FunDEM CPU ZIP for particles or the FunDEMSPH ZIP for fluids. Extract the **entire ZIP** and open `Windows/FunDEM.exe` or `Windows/FunDEMSPH.exe`. Keep the files together. The packages include the runtime libraries, so you can run them without installing the CUDA Toolkit.

**Using an NVIDIA GPU?** These packages target compute capability 7.5 or later. Use a driver compatible with CUDA 13.2 for FunDEM or CUDA 12.9 for FunDEMSPH. Hybrid mode is available only for standalone DEM.

[FunDEM checksums](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.0.1/SHA256SUMS.txt) · [FunDEMSPH checksums](https://github.com/kaiqideng/FunDEMSoftware/releases/download/sph-v0.1.0/SHA256SUMS.txt)

## Breaking into 2027

<p align="center">
  <img src="media/breaking-into-2027.webp" width="680" alt="The shell breaks and the gold 2027 rises through the vibrating beads.">
</p>

A hammer breaks the shell, releasing 20,000 beads and a single gold object shaped like “2027”. As the box vibrates, the larger object rises through the beads. This is the **Brazil nut effect**.

## Run your first example

Open **File → Built-in Examples** and choose a project.

| Application | Select | What to look for in Results |
| --- | --- | --- |
| FunDEM | [Small-scale Examples → Sphere rebound](EXAMPLE_GUIDE.md#run-sphere-rebound) | A sphere falls onto a plane and rebounds. Follow the guide to plot its height. |
| FunDEMSPH | [Water jet impact on a plate](FunDEMSPH/EXAMPLE_GUIDE.md#water-jet-impact-on-a-plate) | A jet strikes the plate and spreads outward. Switch to the top view to see the spreading pattern. |

1. In **Simulation Plan → Run Preparation**, under **Execution**, select **CPU** for your first run. Keep the supplied time step and output interval.
2. Choose **Add to Queue**. If the queue is idle, click **Run**. Projects run one at a time in queue order.
3. Open **Results → Animation** to replay the recorded frames.

The first time you open an example, the application creates a working project in `Built-in/<example name>/` under the default project directory. The initial location is `Documents/FunDEM Projects`. Selecting the same example again opens the saved project, including any results. Use **File → Save Project As...** to try different settings in a separate copy without the previous results.

## Build your own model

- **FunDEM** — Define materials, contact pairs and geometries in **Model**. In **Simulation Plan**, add particle instances to an event, then specify loads, prescribed motion or bonds. [Set up a DEM project](USER_MANUAL.md#open-and-prepare-a-project).
- **FunDEMSPH** — In **Simulation Plan → SPH Settings**, set the fluid properties and wall sampling, then select **Lock**. Add a **Fluid Block** for the initial liquid or a **Fluid Jet** for an inlet. Enable **Fluid boundary** on each level-set solid that interacts with the fluid. [Set up a coupled project](FunDEMSPH/USER_MANUAL.md#coupled-sphdem).

## Reopen or continue a project

Choose **File → Open Project...** and select the `.fundem.json` file. Keep the whole project folder together when moving it. The application loads matching frames from `results/`. Manual exports go to the adjacent `exports/` folder by default.

| Goal | Action |
| --- | --- |
| Pause briefly | **Pause**, then **Resume**. The next project waits. |
| End the current run early | **Terminate**. The solver saves a checkpoint at a completed step. The next waiting project can then start. |
| Continue an unfinished project | **Add to Queue**, then **Run** if the queue is idle. The solver continues from the saved checkpoint, which can be later than the last visible frame. |
| Change settings and start over | **Reset**. After confirmation, this permanently deletes the contents of `results/`, including checkpoints. The model, input files and `exports/` are preserved. |

## Guides

| Application | User manual | Built-in examples | Solver |
| --- | --- | --- | --- |
| FunDEM | [Model setup, simulation and results](USER_MANUAL.md) | [14 DEM projects](EXAMPLE_GUIDE.md) | [Execution modes and restart options](FUNDEM_CORE.md) |
| FunDEMSPH | [Fluid settings and coupled simulations](FunDEMSPH/USER_MANUAL.md) | [4 SPH projects](FunDEMSPH/EXAMPLE_GUIDE.md) | [Fluid and solid coupling](FunDEMSPH/FUNDEM_CORE.md) |

Both applications use [FunDEMGamma](https://github.com/kaiqideng/FunDEMGamma), the open-source C++ solver library. FunDEMSPH uses [SPHinXsys](https://github.com/Xiangyu-Hu/SPHinXsys) for fluid dynamics.

[Core documentation](https://github.com/kaiqideng/FunDEMGamma/tree/main/doc) · [Numerical validation cases](validation/README.md)
