# FunDEM and FunDEMSPH

**FunDEM** is a Windows application for particle simulation using the discrete element method (DEM). It models particle motion, frictional contact and bond fracture in assemblies of spheres and irregular particles. Level sets represent the geometry of irregular particles.

**FunDEMSPH** extends FunDEM with smoothed particle hydrodynamics (SPH) for single-phase free-surface flow. It supports fluid jets, fixed and moving boundaries, and two-way coupling between the fluid and rigid bodies.

[Windows downloads](#download-for-windows-x64) · [First simulation](#run-your-first-example) · [Reopen a project](#reopen-or-continue-a-project) · [User guides](#guides)

## Download for Windows x64

| Application | Execution modes | Download |
| --- | --- | --- |
| [FunDEM 2.0.1](https://github.com/kaiqideng/FunDEMSoftware/releases/tag/2.0.1) | CPU only | [CPU ZIP](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.0.1/FunDEM-Workbench-Windows-x64.zip) |
| [FunDEM 2.0.1](https://github.com/kaiqideng/FunDEMSoftware/releases/tag/2.0.1) | CPU, GPU or Hybrid | [CUDA ZIP](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.0.1/FunDEM-Workbench-Windows-CUDA-x64.zip) |
| [FunDEMSPH 0.1.0](https://github.com/kaiqideng/FunDEMSoftware/releases/tag/sph-v0.1.0) | CPU or GPU for SPH and coupled SPH–DEM. Hybrid is available for standalone DEM only. | [CPU and GPU ZIP](https://github.com/kaiqideng/FunDEMSoftware/releases/download/sph-v0.1.0/FunDEMSPH-Windows-x64.zip) |

**System requirements.** CPU mode does not require an NVIDIA GPU. GPU and Hybrid modes require an NVIDIA GPU with compute capability 7.5 or higher and a compatible NVIDIA driver. We recommend the latest driver available for your GPU.

**CUDA builds.** The FunDEM CUDA package was built with CUDA 13.2 and FunDEMSPH with CUDA 12.9. These are build versions. [NVIDIA driver compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/minor-version-compatibility.html) depends on the GPU and the features used, including runtime compilation.

**Installation.** Extract the complete ZIP archive. Keep the directory structure intact and launch `Windows/FunDEM.exe` or `Windows/FunDEMSPH.exe`. The packages include the required runtime libraries. The CUDA Toolkit is not required.

[FunDEM checksums](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.0.1/SHA256SUMS.txt) · [FunDEMSPH checksums](https://github.com/kaiqideng/FunDEMSoftware/releases/download/sph-v0.1.0/SHA256SUMS.txt)

## Breaking into 2027

<p align="center">
  <img src="media/breaking-into-2027.webp" width="680" alt="A bonded shell fractures. Vibration carries the 2027-shaped body to the surface of the granular bed.">
</p>

A hammer fractures a bonded shell, releasing 20,000 beads and a single rigid body shaped like “2027”. As the container vibrates, the larger body rises through the granular bed. This form of size segregation is known as the **Brazil nut effect**.

## Run your first example

Open **File → Built-in Examples** and choose a project.

| Application | Built-in example | Expected behavior |
| --- | --- | --- |
| FunDEM | [Small-scale Examples → Sphere rebound](EXAMPLE_GUIDE.md#run-sphere-rebound) | The sphere rebounds from a fixed plane. Plot the vertical position of the sphere center to compare rebound heights. |
| FunDEMSPH | [Water jet impact on a plate](FunDEMSPH/EXAMPLE_GUIDE.md#water-jet-impact-on-a-plate) | The jet impinges on the plate and spreads radially across its surface. |

1. In **Simulation Plan → Run Preparation → Execution**, set **Compute mode** to **CPU**. Retain the example time step and recording interval.
2. Choose **Add to Queue**. If the queue is idle, click **Run**. Projects run one at a time in queue order.
3. Open **Results → Animation** to replay the recorded frames.

On first use, the application creates a working copy in `Built-in/<example name>/` under the default project directory (`Documents/FunDEM Projects` unless changed in **Edit → Preferences...**). Reopening the example loads the saved project and its results. To run a parameter study without overwriting the original results, choose **File → Save Project As...**. The new project starts without recorded results.

## Build your own model

- **FunDEM** — Define materials, contact pairs and geometries in **Model**. In **Simulation Plan**, add particle instances to an event, then specify loads, prescribed motion or bonds. [Set up a DEM project](USER_MANUAL.md#open-and-prepare-a-project).
- **FunDEMSPH** — In **Simulation Plan → SPH Settings**, set the fluid properties and wall sampling, then select **Lock**. Add a **Fluid Block** for the initial liquid or a **Fluid Jet** for an inlet. Enable **Fluid boundary** on each level-set solid that interacts with the fluid. [Set up a coupled project](FunDEMSPH/USER_MANUAL.md#coupled-sphdem).

In **Simulation Plan → Run Preparation**, set the time step under **Execution** and vertical gravity under **Environment**. Both settings apply to every event in the project.

### Import or preview a model

Choose **Import → Modeling Plan (JSON)...** on the project toolbar. Try the [sphere bed](examples/modeling/sphereBed.json) in a new DEM project or the [fluid inlet](examples/modeling/fluidInlet.json) in a new FunDEMSPH fluid project. Select **Preview** to inspect the model, then **Apply** to accept the changes or **Discard** to keep the project unchanged.

To connect a modeling assistant, configure a local MCP client to launch the executable with `--mcp`. The application runs in the background until you request a review. You can then apply or discard the proposed changes. See the setup instructions for [FunDEM](USER_MANUAL.md#connect-a-modeling-assistant-over-mcp) or [FunDEMSPH](FunDEMSPH/USER_MANUAL.md#connect-a-modeling-assistant-over-mcp).

## Reopen or continue a project

Choose **File → Open Project...** and select the `.fundem.json` file. The application loads the corresponding recording from `results/`. The adjacent `exports/` directory is the default destination for manual exports. When transferring a project, copy the entire project directory.

| Task | Command and effect |
| --- | --- |
| Pause the active project | **Pause** suspends the calculation at the end of a step. **Resume** continues the same project. Queued projects remain on hold. |
| Stop the active project | **Terminate** saves a checkpoint at the last completed step and allows the next queued project to start. |
| Continue an unfinished project | Select **Add to Queue**, then **Run** if the queue is idle. The solver resumes from the saved checkpoint. Its step number may exceed that of the last recorded frame. |
| Reset a project | After confirmation, **Reset** permanently deletes the contents of `results/`, including checkpoints. The model, input files and `exports/` are preserved. |

## Guides

| Application | User manual | Built-in examples | Solver |
| --- | --- | --- | --- |
| FunDEM | [Model setup, simulation and results](USER_MANUAL.md) | [14 DEM projects](EXAMPLE_GUIDE.md) | [Execution modes and restart options](FUNDEM_CORE.md) |
| FunDEMSPH | [Fluid settings and coupled simulations](FunDEMSPH/USER_MANUAL.md) | [4 SPH projects](FunDEMSPH/EXAMPLE_GUIDE.md) | [Fluid and solid coupling](FunDEMSPH/FUNDEM_CORE.md) |

Both applications use [FunDEMGamma](https://github.com/kaiqideng/FunDEMGamma), the open-source C++ solver library. FunDEMSPH uses [SPHinXsys](https://github.com/Xiangyu-Hu/SPHinXsys) for fluid dynamics.

[Core documentation](https://github.com/kaiqideng/FunDEMGamma/tree/main/doc) · [Numerical validation cases](validation/README.md)
