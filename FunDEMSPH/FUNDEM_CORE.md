# FunDEMSPH solver and execution modes

FunDEMSPH uses [FunDEMGamma](https://github.com/kaiqideng/FunDEMGamma) to
couple the SPHinXsys fluid solver with the discrete element method (DEM).
Smoothed particle hydrodynamics (SPH) resolves fluid motion. DEM resolves
particle motion, contact forces and bond forces.

A signed-distance field represents the geometry of each level-set particle.
For a particle with **Fluid boundary** enabled, the solver samples its
surface to calculate fluid forces and torques. The solid motion updates
the positions and velocities of these boundary samples.

## Execution modes

FunDEMSPH uses double precision on both the CPU and GPU. In **Simulation
Plan > Run Preparation > Execution**, set [**Compute mode**](USER_MANUAL.md#choose-cpu-or-gpu)
before adding the project to the queue.

| Mode | Fluid-only and coupled SPH–DEM | Standalone DEM |
| --- | --- | --- |
| CPU | The CPU advances the fluid and any coupled solids. | All particle calculations run on the CPU. |
| GPU | One NVIDIA GPU advances the fluid and any coupled solids. | Particle calculations run on the selected NVIDIA GPU. |
| Hybrid | Unavailable | The GPU advances spheres and handles pairs involving a sphere. The CPU advances level-set particles and handles pairs of two level-set particles. |

In coupled GPU mode, the DEM solver uses CUDA and the SPH solver uses a
SYCL queue on the same CUDA device and context. The solver checks the
device's support for double precision and unified shared memory before
starting. The Windows package includes both GPU backends.

## Recordings and checkpoints

A recording contains the frames used for playback, plots and exports.
A checkpoint contains the state needed to resume the calculation. The
checkpoint can be more recent than the last recorded frame.

- **Resume the same project.** [Open the saved project and requeue it](USER_MANUAL.md#continue-or-start-over).
  Choose **Run** if the queue is idle. The simulation clock and output schedule continue from the saved step.
- **Start a new project from a checkpoint.** Choose **Import > Solver
  Checkpoint (FSTART)...** and select the primary `.fstart` file. The new
  recording starts at step 0 and time 0 s. For coupled runs, keep
  the matching SPH companion file beside the primary file. The fluid settings,
  time step, gravity and DEM bounds remain fixed.
- **Inspect a standalone DEM frame.** In **Results**, choose
  **Export > Frame Project...** to save the particles, contacts and bonds at
  one recorded step. To resume a calculation, use its checkpoint.

The [checkpoint guide](USER_MANUAL.md#continue-from-a-solver-checkpoint)
describes how to configure the new event. Checkpoint import requires a build
with HDF5 support.

## Source and licensing

See [the FunDEMGamma revision used in this release](https://github.com/kaiqideng/FunDEMGamma/commit/5868a374d366aff37c7f71b1b6b8377dbaa1289d)
for the solver source. The distribution includes its license and notices.
See the [third-party notices](THIRD_PARTY_NOTICES.md) for additional
dependencies and the accompanying license texts for their terms.
