# FunDEM 2.0 and FunDEMSPH

FunDEM is a Windows desktop workbench for discrete element method (DEM) simulations with spherical and level-set particles. Prepare a model, run a sequence of events, and replay or analyze recorded particle, contact, and bond data. Geometry processing and simulation use the open-source [FunDEMGamma](https://github.com/kaiqideng/FunDEMGamma) core.

FunDEMSPH couples SPH fluids with level-set solids. It uses [SPHinXsys](https://github.com/Xiangyu-Hu/SPHinXsys) for the fluid and FunDEMGamma for the solids.

## Download for Windows x64

### [FunDEM 2.00](https://github.com/kaiqideng/FunDEMSoftware/releases/tag/2.00)

| Package | Execution modes |
| --- | --- |
| [CPU](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.00/FunDEM-Workbench-Windows-x64.zip) | CPU execution without a CUDA installation. |
| [CUDA](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.00/FunDEM-Workbench-Windows-CUDA-x64.zip) | CPU, GPU, and Hybrid execution. GPU and Hybrid require compatible NVIDIA hardware and a driver supported by the release. |

Check the downloaded ZIP against [SHA256SUMS.txt](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.00/SHA256SUMS.txt). Extract the complete ZIP and run `Windows/FunDEM.exe`. Keep the bundled runtime files, examples, and documentation together. Save projects and results outside the application directory.

### [FunDEMSPH 0.1.0](https://github.com/kaiqideng/FunDEMSoftware/releases/tag/sph-v0.1.0)

[Download the CPU and GPU package](https://github.com/kaiqideng/FunDEMSoftware/releases/download/sph-v0.1.0/FunDEMSPH-Windows-x64.zip) and check it against [SHA256SUMS.txt](https://github.com/kaiqideng/FunDEMSoftware/releases/download/sph-v0.1.0/SHA256SUMS.txt). Extract the complete ZIP, then run `Windows/FunDEMSPH.exe`. CPU is the default. GPU execution requires an NVIDIA GPU with compute capability 7.5 or later and a driver compatible with CUDA 12.9.

Try **Water impact on a square column** or **L-shaped block settling** to view the fluid and solid motion together.

## User guides

| Product | User manual | Example guide |
| --- | --- | --- |
| FunDEM 2.00 | [User manual](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.00/USER_MANUAL.md) | [Example guide](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.00/EXAMPLE_GUIDE.md) |
| FunDEMSPH 0.1.0 | [User manual](https://github.com/kaiqideng/FunDEMSoftware/releases/download/sph-v0.1.0/FunDEMSPH-USER_MANUAL.md) | [Example guide](https://github.com/kaiqideng/FunDEMSoftware/releases/download/sph-v0.1.0/EXAMPLE_GUIDE.md) |

## FunDEM 2.00 workflow

- In **Setup**, define particle materials and separate contact material pairs for sphere-related and level-set contacts. Create reusable sphere or level-set packings, and assign bond materials for fracture and stiffness softening.
- In **Simulation**, place a packing or a single level-set particle, then configure events, loads, motion, and bonds. Set the shared time step, execution mode, domain, and frame interval in **Run Preparation**.
- In **Results**, replay recorded frames and use the same data for plots and exports. Inspect particles, contacts, and bonds, then export the selected object's current frame to Excel. Export plots as CSV or figures and animations as MP4.
- Under **Plot → + → Mechanical Tests**, choose **Uniaxial compression** or **Three-point bending**. In **Animation → Legend**, expand **Advanced** to change the default SI units.

### Try an example

Choose **File → Examples → Small-scale Examples → Sphere rebound**. Submit the event, select **Run**, then open **Results** to play the recorded frames. FunDEM includes 5 small, 5 medium and 4 large projects. **Brazil nut segregation** is in **Medium-scale Examples**. The large projects include a 300,000-sphere silo and a packing of 100,000 irregular sand grains.

### Projects, results, and checkpoints

Choose the project folder when creating a project. Each run creates a timestamped folder next to the project file. It contains `results/` and any `exports/` created for that run. Built-in examples use `Built-in/<example name>/` under the default project directory in **Edit → Preferences... → Projects**.

Project data and recorded results can exceed 4 GiB. Keep a `.fundem.json` project together with its required `.fundem-data` files. To reopen a run, select the run folder or its `results/` subfolder in **File → Results → Open Results...**. Use **Open Results Folder** to locate the recording on screen.

To continue a simulation from a native checkpoint, choose **File → Import → Solver Checkpoint (FSTART)...** and select the `.fstart` file produced by FunDEMGamma. A new run starts its own step and time counters at zero. Save the continuation project before submitting a new Event. The first save copies the checkpoint into the project’s `assets/` folder.

## FunDEMSPH workflow

1. Configure the fluid properties and wall sampling in **Simulation → SPH Settings**, then select **Lock**.
2. Add a **Fluid Block** for fluid initially at rest or a **Fluid Jet** for a timed circular inlet. Select **Fluid boundary** for each level-set solid that exchanges loads with the fluid.
3. Select CPU or GPU and set the time step and frame interval in **Simulation → Run Preparation**. Run the Event and open **Results** to inspect fluid motion, density, pressure, and wall reactions.
