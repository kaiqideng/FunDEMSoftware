# FunDEM 2.0

FunDEM is a Windows desktop workbench for discrete element method (DEM) simulations with spherical and level-set particles. Prepare a model, run a sequence of events, and replay or analyze recorded particle, contact, and bond data. Geometry processing and simulation use the open-source [FunDEMGamma](https://github.com/kaiqideng/FunDEMGamma) core.

## Download for Windows x64

[Download FunDEM 2.00](https://github.com/kaiqideng/FunDEMSoftware/releases/tag/2.00)

| Package | Execution modes |
| --- | --- |
| [CPU](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.00/FunDEM-Workbench-Windows-x64.zip) | CPU execution without a CUDA installation. |
| [CUDA](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.00/FunDEM-Workbench-Windows-CUDA-x64.zip) | CPU, GPU, and Hybrid execution. GPU and Hybrid require compatible NVIDIA hardware and a driver supported by the release. |

Check the downloaded ZIP against [SHA256SUMS.txt](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.00/SHA256SUMS.txt). Extract the complete ZIP and run `Windows/FunDEM.exe`. Keep the bundled runtime files, examples, and documentation together. Save projects and results outside the application directory.

## From setup to results

- In **Setup**, define particle materials and separate contact material pairs for sphere-related and level-set contacts. Create reusable sphere or level-set packings, and assign bond materials for fracture and stiffness softening.
- In **Simulation**, place a packing or a single level-set particle, then configure events, loads, motion, and bonds. Set execution mode, the domain, the output directory, and the frame interval in **Run Preparation**.
- In **Results**, replay recorded frames and use the same data for plots and exports. Inspect particles, contacts, and bonds, then export the selected object's current frame to Excel. Export plots as CSV or figures and animations as MP4.

## Try an example

Choose **File → Open Project → Examples → Sphere rebound** for a first run. Submit the example's event, select **Run**, then open **Results** to play the recorded frames. The eight built-in examples also include Gömböc self-righting, interlocked chain, cloth twist, and bonded specimens for uniaxial compression and three-point bending. Read the [user manual](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.00/USER_MANUAL.md) and [example guide](https://github.com/kaiqideng/FunDEMSoftware/releases/download/2.00/EXAMPLE_GUIDE.md).

## Projects, results, and checkpoints

Keep a `.fundem.json` project together with its required `.fundem-data` files. To reopen a run, select its `run.json` in **File → Open Results**. The workbench opens Results archives and exported State projects saved in the current desktop format.

To continue a simulation from a native checkpoint, choose **File → Import State** and select the `.fstart` file produced by FunDEMGamma. A new run starts its own step and time counters at zero. Keep the original checkpoint available when reopening a saved continuation project.

## Earlier releases

[FunDEM 1.0.1](https://github.com/kaiqideng/FunDEMSoftware/releases/tag/v1.0.1) remains available for the earlier desktop workflow, including its coupled SPH–DEM mode.
