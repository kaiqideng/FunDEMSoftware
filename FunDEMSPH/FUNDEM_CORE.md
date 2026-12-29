# How FunDEMSPH runs a simulation

FunDEMSPH uses [FunDEMGamma](https://github.com/kaiqideng/FunDEMGamma)
for fluid and solid dynamics. SPHinXsys calculates fluid motion using
smoothed particle hydrodynamics (SPH). The discrete element method (DEM)
calculates solid motion, contact forces and the response of bonds between
particles. Level-set surfaces define the boundaries through which the
fluid and solids exchange forces.

## Execution modes

The Windows x64 application uses double precision on both CPU and GPU.
Use the **Coupled SPH–DEM** column for new fluid projects and the
**Standalone DEM** column for projects without a fluid solver. Select the [execution mode](USER_MANUAL.md#choose-cpu-or-gpu)
in **Simulation Plan > Run Preparation > Execution**.

| Mode | Coupled SPH–DEM | Standalone DEM |
| --- | --- | --- |
| CPU | Fluid and solid calculations run on the CPU. | All particle calculations run on the CPU. |
| GPU | Fluid and solid calculations share one NVIDIA GPU. | Particle calculations run on the selected NVIDIA GPU. |
| Hybrid | Unavailable | The GPU advances spheres and handles pairs involving a sphere. The CPU advances level-set particles and handles pairs of two level-set particles. |

In coupled GPU mode, the DEM solver uses CUDA and the SPH solver uses a
SYCL queue on the same CUDA device and context. The solver checks the
device's support for double precision and unified shared memory before
starting. A DEM-only CUDA build cannot run the SPH solver on the GPU.

## Recordings and checkpoints

A recording contains the frames used for playback, plots and exports.
A checkpoint contains the state needed to resume the calculation. The
checkpoint can be more recent than the last recorded frame.

- **Resume the same project.** [Open the saved project and requeue it](USER_MANUAL.md#continue-or-start-over).
  Choose **Run** if the queue is idle. The simulation clock and output schedule continue from the saved step.
- **Start a new project from a checkpoint.** Choose **Import > Solver
  Checkpoint (FSTART)...** and select the primary `.fstart` file. The new
  recording starts at local step and time zero. For coupled runs, keep
  the matching SPH companion file beside the primary file. The fluid settings,
  time step, gravity and DEM bounds remain fixed.
- **Inspect a standalone DEM frame.** In **Results**, choose
  **Export > Frame Project...** to save the particles, contacts and bonds at
  one recorded step. To resume a calculation, use its checkpoint.

The [checkpoint guide](USER_MANUAL.md#continue-from-a-solver-checkpoint)
describes how to prepare the next Event. Checkpoint import requires a build
with HDF5 support.

## Source and licensing

See [the FunDEMGamma revision used in this release](https://github.com/kaiqideng/FunDEMGamma/commit/e11e9d86ea7bda9cf4db3e8fe267a04b829240a3)
for the solver source. The distribution includes its license and notices.
See the [third-party notices](THIRD_PARTY_NOTICES.md) for additional
dependencies and the accompanying license texts for their terms.
