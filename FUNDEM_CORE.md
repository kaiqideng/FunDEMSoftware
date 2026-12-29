# FunDEMGamma computation core

FunDEM 2.0.1 links the open-source FunDEMGamma core in process. FunDEMGamma
provides DEM geometry and signed-distance fields, particle state, contact
search and constitutive response, Bond response, and integration. The desktop
owns project authoring, accepted Event transactions, Event-specific external
loads and prescribed motion, and its Results archive. It runs sphere and
Level-set DEM. Use FunDEMSPH for coupled SPH–DEM projects.

## Build and backend selection

The desktop CMake project uses `FUNDEM_GAMMA_SOURCE_DIR` to locate the core.
It defaults to the sibling `FunDEMGamma` checkout. Configure
`FUNDEM_SOFTWARE_ENABLE_CUDA=OFF` for a CPU-only desktop build. An enabled
CUDA build provides CPU, GPU and Hybrid. CPU and Hybrid use the configured
CPU thread count where OpenMP is available. GPU and Hybrid use one selected
CUDA device.

Hybrid integrates spheres on the GPU and Level-set particles on the CPU.
Sphere–Sphere and Sphere–Level-set contacts are computed on the GPU.
Level-set–Level-set contacts are computed on the CPU. The core manages
the required transfers and combines the contact contributions.

## Native checkpoint and workbench archive

Requeueing an unfinished project uses its saved restart state. The project
clock and frame schedule continue across the interruption. Importing a
checkpoint into a separate project starts a new local clock and recording.

An HDF5-enabled build exposes **Import > Solver Checkpoint (FSTART)...** for a compatible
FunDEMGamma `.fstart` checkpoint. The desktop calls
`DEMSolver::loadFastStart()` on a fresh solver. It binds the restored
particle, material, geometry and Bond rows to the project before preparing the
first continuation Event. The core restores the domain bounds and periodic
axes together with the contact histories. The new solver starts at step and
time zero, and initialization computes the first-half-kick loads and captures
the initial frame. The desktop applies one shared domain for all Events in
Run Preparation. The application keeps the checkpoint unchanged.

Use `FUNDEM_SOFTWARE_HDF5_ROOT` to select a compatible thread-safe shared
HDF5 C SDK. Set `FUNDEM_SOFTWARE_REQUIRE_FAST_START=ON` to make the native
checkpoint capability a configure-time requirement.

The desktop Results archive indexes the frames used by Animation, Plot and
object state workbook export. In Results, **Export > Frame Project...** copies a complete DEM frame into a
workbench project for visual inspection. Native continuation uses the
FunDEMGamma checkpoint.

See [Continue from a solver checkpoint](USER_MANUAL.md#continue-from-a-solver-checkpoint)
for the project workflow. The package includes the FunDEMGamma license and notices.
