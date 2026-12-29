# FunDEMGamma solver

FunDEM 2.0.1 uses [FunDEMGamma](https://github.com/kaiqideng/FunDEMGamma)
to represent particle geometry, detect contacts, calculate contact and bond
forces, and integrate particle motion. FunDEM provides model editing, event
scheduling, external loads, prescribed motion and results analysis.
For coupled fluid–solid simulations, use FunDEMSPH.

## Execution modes

Choose **Simulation Plan > Run Preparation > Execution > Compute mode**.
The selected mode applies to the entire project.

| Mode | Particle motion | Contacts and bonds |
| --- | --- | --- |
| **CPU** | All particles on the CPU | All interactions on the CPU |
| **GPU** | All particles on the selected GPU | All interactions on the selected GPU |
| **Hybrid** | Spheres on the GPU and level-set particles on the CPU | Pairs involving a sphere on the GPU and pairs of two level-set particles on the CPU |

GPU and Hybrid modes require the CUDA package, a compatible NVIDIA GPU and
its driver. In Hybrid mode, the solver combines contributions from both
processors when calculating the net force and torque on each particle.

## Continuing a calculation

Choose the option that matches your goal.

| Goal | Procedure | Time and results |
| --- | --- | --- |
| Resume an unfinished project | Open the saved project and choose **Add to Queue**. | The simulation resumes from the saved step and appends frames to the existing recording. |
| Start a new project from a solver checkpoint | Choose **Import > Solver Checkpoint (FSTART)...** and select a compatible `.fstart` file. | The new project starts at step 0 and time 0 with a separate recording. |
| Inspect one frame in a separate project | In **Results**, choose **Export > Frame Project...**. | The exported frame contains the recorded particles, contacts and bonds for inspection. It cannot serve as a restart point. |

Checkpoint import requires HDF5 support. A checkpoint restores materials,
geometry, particles, domain bounds, periodic axes, contact histories and
bond damage. During initialization, the solver recalculates the forces
and torques before recording the first frame. The source checkpoint remains
unchanged. See [Continue from a solver checkpoint](USER_MANUAL.md#continue-from-a-solver-checkpoint)
for the full procedure.

## Building from source

The packaged application includes the solver. When compiling FunDEM, set
`FUNDEM_GAMMA_SOURCE_DIR` to the FunDEMGamma source directory. By default,
CMake looks for a sibling directory named `FunDEMGamma`.
Set `FUNDEM_SOFTWARE_ENABLE_CUDA=OFF` for a CPU-only build.
To enable checkpoint import, set `FUNDEM_SOFTWARE_HDF5_ROOT` to a
thread-safe shared HDF5 C SDK. Set `FUNDEM_SOFTWARE_REQUIRE_FAST_START=ON`
to stop configuration if checkpoint support is unavailable.
