# FunDEM solver and execution modes

FunDEM 2.0.1 uses [FunDEMGamma](https://github.com/kaiqideng/FunDEMGamma)
to represent particle geometry, detect contacts, calculate contact and bond
forces, and integrate particle motion. FunDEM provides model editing, event
scheduling, external loads, prescribed motion and results analysis.
For coupled fluid–solid simulations, use FunDEMSPH.

## Execution modes

In **Simulation Plan > Run Preparation**, select **Compute mode** under
**Execution** before adding the project to the queue. The selected mode
applies to the entire project.

| Mode | Motion integration | Contact and bond calculations |
| --- | --- | --- |
| **CPU** | All particles on the CPU | All interactions on the CPU |
| **GPU** | All particles on the selected GPU | All interactions on the selected GPU |
| **Hybrid** | Spheres on the GPU and level-set particles on the CPU | The GPU processes all pairs involving a sphere. The CPU processes pairs of two level-set particles. |

GPU and Hybrid modes require the CUDA package and an NVIDIA GPU with
compute capability 7.5 or higher and a CUDA 13.2-compatible driver.
In Hybrid mode, the solver combines contributions from both processors when calculating the net force and torque on each particle.

## Continuing a calculation

A checkpoint stores the solver state at a completed step. A recorded frame
contains the quantities available for playback, plots and exports. Only a
checkpoint contains the history required to resume integration.

| Task | Procedure | Effect on the calculation |
| --- | --- | --- |
| Resume an unfinished project | Open the saved project with its `results/` folder. Choose **Add to Queue**, then **Run** if the queue is idle. | The solver resumes from the latest valid checkpoint and appends frames to the same recording. The checkpoint can be later than the last visible frame. |
| Start a new project from a solver checkpoint | Choose **Import > Solver Checkpoint (FSTART)...** and select a compatible `.fstart` file. | The new project starts at step 0 and time 0 with a separate recording. |
| Inspect one frame in a separate project | In **Results**, choose **Export > Frame Project...**. | The exported frame contains the recorded particles, contacts and bonds for inspection. It cannot serve as a restart point. |

The Windows packages include HDF5 for checkpoint import. Importing an
`.fstart` file restores materials,
geometry, particles, domain bounds, periodic axes, contact histories and
bond damage. During initialization, the solver recalculates the forces
and torques before recording the first frame. The source checkpoint remains
unchanged. See [Continue from a solver checkpoint](USER_MANUAL.md#continue-from-a-solver-checkpoint)
for the full procedure.

## Solver source

The Windows packages include the compiled solver. For reproducibility,
refer to the [solver revision used in this release](https://github.com/kaiqideng/FunDEMGamma/commit/5868a374d366aff37c7f71b1b6b8377dbaa1289d).
For C++ model development, see the [FunDEMGamma guides](https://github.com/kaiqideng/FunDEMGamma/tree/main/doc).
