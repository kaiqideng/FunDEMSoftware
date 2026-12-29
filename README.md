# FunDEM and FunDEMSPH

**FunDEM** uses the discrete element method (DEM) to simulate how particles move, collide and break apart. A model can combine spheres with irregular particles represented by level sets.

**FunDEMSPH** couples smoothed particle hydrodynamics (SPH) with DEM. Use it to study free surfaces, water jets and forces exchanged between fluids and moving solids.

[Windows downloads](#download-for-windows-x64) · [First simulation](#run-your-first-example) · [User guides](#guides)

## Breaking into 2027

[![A hammer breaks the shell and the gold 2027 rises through the beads as the box vibrates](media/breaking-into-2027.gif)](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.0.1/breaking-to-2027-animation.mp4)

A hammer breaks a bonded shell containing 20,000 small spheres and a single irregular particle shaped like **2027**. After the particles settle, the box starts vibrating. Watch the gold digits rise through the smaller beads around **8 seconds** into the video. This is the **Brazil nut effect**.

FunDEM computed the motion of the spheres and level-set particles together on the GPU. You can inspect bond stress and breakage in **Results**. This showcase is separate from the built-in examples.

[Download the original MP4](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.0.1/breaking-to-2027-animation.mp4) · 17 s · 1920 × 1080 · 30 fps

## Download for Windows x64

| Application | Package | Execution modes |
| --- | --- | --- |
| [FunDEM 2.0.1](https://github.com/kaiqideng/FunDEMSoftware/releases/tag/2.0.1) | [CPU ZIP](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.0.1/FunDEM-Workbench-Windows-x64.zip) | CPU only. No NVIDIA GPU required. |
| [FunDEM 2.0.1](https://github.com/kaiqideng/FunDEMSoftware/releases/tag/2.0.1) | [CUDA ZIP](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.0.1/FunDEM-Workbench-Windows-CUDA-x64.zip) | CPU, GPU or Hybrid for DEM. |
| [FunDEMSPH 0.1.0](https://github.com/kaiqideng/FunDEMSoftware/releases/tag/sph-v0.1.0) | [CPU and GPU ZIP](https://github.com/kaiqideng/FunDEMSoftware/releases/download/sph-v0.1.0/FunDEMSPH-Windows-x64.zip) | CPU or GPU for SPH and coupled SPH–DEM. Hybrid is limited to standalone DEM. |

Download one of the ZIPs above, extract the whole archive and open `Windows/FunDEM.exe` or `Windows/FunDEMSPH.exe`. Keep the libraries, examples and other files together. The application packages include their runtime libraries. You do not need to install the CUDA Toolkit.

GPU execution uses one NVIDIA GPU with compute capability 7.5 or later. Use a driver compatible with CUDA 13.2 for FunDEM or CUDA 12.9 for FunDEMSPH. You can verify the downloads against the [FunDEM checksums](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.0.1/SHA256SUMS.txt) or [FunDEMSPH checksums](https://github.com/kaiqideng/FunDEMSoftware/releases/download/sph-v0.1.0/SHA256SUMS.txt).

## Run your first example

1. Choose **File → Built-in Examples**. In FunDEM, open **Small-scale Examples → Sphere rebound**. In FunDEMSPH, open **Water impact on a square column**.
2. In **Simulation Plan → Run Preparation**, choose **CPU** under **Execution → Compute mode** for your first run. Keep the example's time step and output interval.
3. Click **Add to Queue**, then **Run**. Projects run one at a time in queue order.
4. Open **Results → Animation** to replay the motion. For a plot of the sphere's height, follow [Sphere rebound](EXAMPLE_GUIDE.md#run-sphere-rebound).

## Build your own model

- **FunDEM** — Define materials, contact pairs and geometries in **Model**. In **Simulation Plan**, add particle instances to an event and specify loads, prescribed motion or bonds. For two irregular particles, **Surface patch** uses the smaller of the two facing patch areas.
- **FunDEMSPH** — In **Simulation Plan → SPH Settings**, set the fluid properties and wall sampling, then select **Lock**. Add a **Fluid Block** to fill a region or a **Fluid Jet** to inject fluid over time. Enable **Fluid boundary** on each level-set solid that interacts with the fluid.

## Reopen or continue a project

Choose **File → Open Project...** and select the `.fundem.json` file. Both applications automatically load matching frames from the project's `results/` folder. Keep the whole project folder together when moving it. Manual exports default to the adjacent `exports/` folder.

- **Pause** and **Resume** control the active calculation.
- **Terminate** ends the run at a completed step and saves a restart point. Add an unfinished project with a valid restart point to the queue again to continue it.
- **Reset** deletes the project's recording and restart data after confirmation. It keeps the model, input files and files in `exports/`.

## Guides

| Application | User manual | Built-in examples |
| --- | --- | --- |
| FunDEM | [Model setup, simulation and results](USER_MANUAL.md) | [14 DEM projects](EXAMPLE_GUIDE.md) |
| FunDEMSPH | [Fluid settings and coupled simulations](FunDEMSPH/USER_MANUAL.md) | [4 SPH projects](FunDEMSPH/EXAMPLE_GUIDE.md) |

Both applications use the open-source [FunDEMGamma](https://github.com/kaiqideng/FunDEMGamma) computational core. FunDEMSPH uses [SPHinXsys](https://github.com/Xiangyu-Hu/SPHinXsys) for fluid dynamics.

[Core documentation](https://github.com/kaiqideng/FunDEMGamma/tree/main/doc) · [Numerical validation cases](validation/README.md)
