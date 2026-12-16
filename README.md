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

[Download the CPU package](https://github.com/kaiqideng/FunDEMSoftware/releases/download/sph-v0.1.0/FunDEMSPH-Windows-x64.zip) and check it against [SHA256SUMS.txt](https://github.com/kaiqideng/FunDEMSoftware/releases/download/sph-v0.1.0/SHA256SUMS.txt). Extract the complete ZIP, then run `Windows/FunDEMSPH.exe`. Try **Water impact on a square column** or **L-shaped block settling** to view the fluid and solid motion together. See the [FunDEMSPH manual](https://github.com/kaiqideng/FunDEMSoftware/releases/download/sph-v0.1.0/FunDEMSPH-USER_MANUAL.md).

## FunDEM 2.00 workflow

- In **Setup**, define particle materials and separate contact material pairs for sphere-related and level-set contacts. Create reusable sphere or level-set packings, and assign bond materials for fracture and stiffness softening.
- In **Simulation**, place a packing or a single level-set particle, then configure events, loads, motion, and bonds. Set execution mode, the domain, the output directory, and the frame interval in **Run Preparation**.
- In **Results**, replay recorded frames and use the same data for plots and exports. Inspect particles, contacts, and bonds, then export the selected object's current frame to Excel. Export plots as CSV or figures and animations as MP4.

### Try an example

Choose **File → Open Project → Small-scale Examples → Sphere rebound**. Submit the event, select **Run**, then open **Results** to play the recorded frames. FunDEM includes 5 small, 5 medium and 4 large projects. **Brazil nut segregation** is in **Medium-scale Examples**. The large projects include a 300,000-sphere silo and a packing of 100,000 irregular sand grains. Read the [user manual](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.00/USER_MANUAL.md) and [example guide](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.00/EXAMPLE_GUIDE.md).

### Projects, results, and checkpoints

Project data and recorded results can exceed 4 GiB. Keep a `.fundem.json` project together with its required `.fundem-data` files. To reopen a run, select its `run.json` in **File → Open Results**. The workbench opens Results archives and exported State projects saved in the current desktop format.

To continue a simulation from a native checkpoint, choose **File → Import State** and select the `.fstart` file produced by FunDEMGamma. A new run starts its own step and time counters at zero. Keep the original checkpoint available when reopening a saved continuation project.
