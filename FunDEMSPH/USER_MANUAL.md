# FunDEMSPH user manual

FunDEMSPH models single-phase free-surface flow and fluid–solid interaction.
It couples smoothed particle hydrodynamics (SPH) with the discrete element
method (DEM). A model can contain fluid alone or include rigid bodies with
level-set geometry.

For a first run, choose **File > Built-in Examples > Water jet
impact on a plate**, select **Add to Queue**, then **Run** if the queue is idle.
Open **Results > Animation** to play the recording. The [example guide](EXAMPLE_GUIDE.md)
describes all four built-in projects.

| Task | Procedure |
| --- | --- |
| Set up a new simulation | [Choose a project folder](#choose-where-to-save-files) and [create a coupled project](#coupled-sphdem) |
| Choose hardware and start a run | [Choose CPU or GPU](#choose-cpu-or-gpu) and [run the project queue](#run-the-project-queue) |
| Review or share a run | [Read fluid and solid results](#read-fluid-and-solid-results) or [choose an export](#choose-an-export) |
| Resume an unfinished project | [Continue the same recording](#continue-or-start-over) |
| Start a separate run from saved solver data | [Import a solver checkpoint](#continue-from-a-solver-checkpoint) |
| Work with solids only | [Open a standalone DEM project](#open-and-prepare-a-standalone-dem-project) |

## Find a command

Choose **File > Open Project...** to open an existing `.fundem.json` project
and its results. Use **File > Built-in Examples** to choose an example.
Choose **Help > User Guide** for instructions by topic or **Help > Keyboard
Shortcuts** for the current key bindings.

| Task | Command or location |
| --- | --- |
| Set the default project directory and execution settings | **Edit > Preferences...** |
| Set the name and location of a project | **File > New Project...** or **Save Project As...** |
| Change compute mode, time step, gravity, boundary or recording interval | **Simulation Plan > Run Preparation** |
| Find the recording on disk | Open `results/` beside the project file. |
| Find objects using a material, geometry or Packing | Right-click the definition in **Model** and choose **References...** |
| Restore a hidden panel or reset panel sizes | **View > Panels** or **View > Restore Layout** |
| Show memory, disk and cache controls | Click **RAM**, **GPU** or **Files** on the status bar |
| Save or recall a named view | **View > Saved Views** |
| Set lighting and image quality | **View > Render Settings...** |
| Inspect particles in Results | Right-click the displayed frame in Render View |
| Create a project in a new tab | Click **+** next to the project tabs or choose **File > New Project...** |
| Switch projects in the same window | Select the project tab beside the queue controls |
| Close a project | Click **×** on its tab. Remove it from the queue or terminate its calculation first, then resolve any unsaved changes. |
| Change the order of waiting projects | Right-click a waiting project's tab and choose **Move Up in Queue** or **Move Down in Queue** |
| Import or export project data | Use **Import** or **Export** beside **Reset** on the active project's toolbar. **Export** requires a recorded frame in **Results**. |
| Toggle full screen | **View > Full Screen** or **F11** |
| Find the version, FunDEMGamma source and third-party notices | **Help > About FunDEMSPH** |

**Edit > Undo** and **Redo** apply to the active editor, the project or the
separate Results history. Right-click a Work Tree selection and choose
**Delete...**, or press Delete while the tree has focus. In Results, only
editable analysis objects can be deleted this way.

## Import a modeling plan

Open an editable project. On its toolbar, choose **Import > Modeling Plan (JSON)...** and select a local JSON file. Review the proposed objects, settings and particle counts. Select a row and choose **Preview** to inspect its geometry, packing or event scene.

- **Apply** accepts the complete plan as one project edit. Save the project separately. Use **Undo** to reverse the edit when the history budget permits.
- **Discard** leaves the open project unchanged. Cancellation or a failed operation also leaves it unchanged.
- Review warnings before adding the project to the queue. A partial model can be edited further. A Bond definition creates connections when its event begins.

A plan is an ordered array of operations. Assign an optional `alias` when creating an object and refer to it later with `$alias`. Use the stable object ID in the project when editing an existing object. Relative OBJ and DAT paths start in the folder containing the plan.

In a new standalone DEM project, this example creates a material, a 24-sphere packing and an instance in a settling event. The example illustrates placement. Add the required boundaries and contact properties before using it for a physical study.

```json
[
  {"action":"configureRunPreparation","execution":{"gravityZ":-9.81}},
  {"action":"create","kind":"material","name":"Glass","alias":"glass","parameters":{"density":2500}},
  {"action":"create","kind":"sphereLattice","name":"Bed","alias":"bed","parameters":{"count":[2,3,4],"radius":{"value":5,"unit":"mm"}}},
  {"action":"create","kind":"event","name":"Settling","alias":"settle","parameters":{"steps":10000}},
  {"action":"create","kind":"eventParticleInstances","name":"Beads","parameters":{"eventId":"$settle","particleTemplateId":"$bed","materialId":"$glass"}}
]
```

The first action sets **Run Preparation > Environment > Gravity Z (m/s²)** for every event.

Plain numbers use the units shown in the corresponding editor. Explicit quantities may use compatible units such as `mm`, `MPa` or `rpm`. Set the time step before specifying event durations in seconds. Durations and frame intervals must resolve to whole integration steps.

For a coupled project, use `configureSPH` with `parameters` and set `settingsLocked` to `true` before creating a `sphBlock` or `sphJet`. Unlocking SPH Settings removes existing Fluid Blocks and Fluid Jets from the candidate. Review those removals before applying the plan.

## Connect a modeling assistant over MCP

FunDEMSPH starts in the background when a modeling assistant connects over MCP. The assistant can inspect one project, validate it and prepare changes without opening a window. Use a trusted client. The client can receive project names, object parameters, file references and validation messages. Check the client's data handling policy before sharing a project.

1. In your client, add a local **stdio** server. Set the command to the full path of `FunDEMSPH.exe` and supply `--mcp` as the first argument. For a saved project, add its full `.fundem.json` path as a second argument.
2. Omit the path to start with a new, unsaved project. To work on a different project, update the path and restart the connection.
3. Ask the assistant to inspect the project, prepare a preview and report any warnings. An example request is *List the existing materials. Propose a new particle material named Glass with a density of 2,500 kg/m³. Show me the changes before I apply them.*
4. Ask the assistant to request a review. FunDEMSPH opens the project window and displays **Review Modeling Changes (MCP)**. Keep the original project tab active while using the assistant. In the dialog, inspect the selected changes and use **Preview** for geometry and event scenes. **Apply** accepts one project edit. **Discard** leaves the project unchanged.
5. Use **Save Project** to keep the accepted changes. The user controls saving, queue entry and computation in the desktop window.

Example configuration for clients that use an `mcpServers` object. Replace both paths with your own.

```json
{
  "mcpServers": {
    "fundemsph": {
      "command": "C:/Applications/FunDEMSPH/FunDEMSPH.exe",
      "args": ["--mcp", "D:/Projects/Bed/Bed.fundem.json"]
    }
  }
}
```

Each successful preview replaces the previous one. A failed plan leaves the last valid preview available. If you change the project before review, request a fresh preview. Save the project before referencing OBJ or DAT files over MCP. Use relative paths to files inside the project folder. The normal file importer continues to resolve assets relative to the plan file.

For a coupled model, review the SPH Settings lock and the fluid source list. Unlocking the settings removes all Fluid Blocks and Fluid Jets from the preview.

## Choose where to save files

At startup and after you close the last project, the tab bar is empty.
Choose **File > Open Project...** to open a saved project. A tab appears
only after you open or create a project. Cancelling leaves the tabs unchanged.

To create a project, click **+** or choose **File > New Project...**.
Enter **Project name** and choose the parent folder under **Location**.
Type an absolute path or use **Browse...**.
Check **Project directory** and **Available space**, then choose **Create**.
For example, naming the project `Tank` creates `Tank/Tank.fundem.json`
under the selected location. Choose an unused project name in that folder.

**File > Save Project** updates the current project. **Save Project As...**
creates a new project folder without copying past runs. Keep the project file
and its companion data together. When importing a solver checkpoint, save
the continuation project before adding it to the queue.

**Edit > Preferences... > Projects** sets the **Default project directory**.
The initial location is `Documents/FunDEM Projects`. A saved
custom directory takes precedence. Use **Restore Defaults** and **Save**
to return to the initial location. Existing files stay in place.

**File > Built-in Examples** uses `Built-in/<example name>/` under the
default project directory. The first time you select an example,
FunDEMSPH creates a working copy of the packaged model. Selecting the same
example again opens the saved copy with your edits and recording. Use
**Save Project As...** to change parameters while preserving the original recording.

In **Simulation Plan > Run Preparation**, check **Project directory**,
**Available space** and **Estimated storage**. The project folder holds
one `results/` directory and a separate `exports/` directory. Keep each
project in its own folder.

### Opening an older project

FunDEMSPH moves the common time step and vertical gravity from older events
to **Run Preparation**. Check **Execution > Time step (s)** and
**Environment > Gravity Z (m/s²)**. If ordinary events disagree on either
value, resolve the conflict before opening the project.

If a project has no shared recording interval, the first event that advances
the simulation supplies it. Where separate State and Animation intervals
exist, FunDEMSPH uses the shorter valid interval.

**Save Project** stores these shared settings in the project file.
Existing recordings retain their original timestamps and gravity values.

## Choose CPU or GPU

Extract the entire Windows x64 archive, then open `Windows/FunDEMSPH.exe`.
The same executable supports both CPU and GPU calculations. The package
includes the required runtime libraries. The CUDA Toolkit is not required.

Before choosing **Add to Queue**, open **Simulation Plan > Run Preparation**.
Under **Execution**, set **Compute mode**.

- **CPU** is the default. Set **CPU threads** to the number of threads to use.
- **GPU** advances the fluid and level-set solids on one NVIDIA GPU. Select
  **GPU device** by its CUDA index and model name. The Windows release targets
  compute capability 7.5 or later and requires a compatible NVIDIA driver
  for CUDA 12.9. The first GPU run can take longer while the driver compiles
  kernels for your device.

If the saved device is unavailable, choose another listed device or select
**CPU**. The application reports a failed GPU request without switching modes.
**Hybrid** is available only for standalone DEM projects.

On a computer with multiple NVIDIA GPUs, the fluid and solid solvers must
use the same device. If you see a device or context mismatch, close the
application and open PowerShell in the folder containing `FunDEMSPH.exe`.
Replace `1` below with the CUDA index of the GPU you want to use.

```powershell
$env:CUDA_VISIBLE_DEVICES = '1'
$env:ONEAPI_DEVICE_SELECTOR = 'cuda:0'
.\FunDEMSPH.exe
```

Select device **0** in Run Preparation. The chosen GPU is the only one
visible to this process. Close this PowerShell window to discard the settings.

## Coupled SPH–DEM

Choose **File > New Project...**. A coupled project has one simulation
event, nonperiodic boundaries and at least one Fluid Block or Fluid Jet.
Solids are optional. A jet can run without an initial block of fluid.

### Set the fluid properties

Under **Simulation Plan > SPH Settings**, all Fluid Blocks and Fluid Jets
share the same fluid properties and wall sampling settings.

| Parameter | Physical or numerical role |
| --- | --- |
| **Fluid sample spacing (m)** | Distance between adjacent particle centers in a block or jet layer. |
| **Smoothing length (m)** | The fluid kernel includes neighbors within twice this length. |
| **Reference density (kg/m³)** | Initial particle mass equals reference density times the cube of the fluid sample spacing. |
| **Dynamic viscosity (Pa·s)** | Viscous forces. Zero disables physical viscosity. Numerical dissipation can still occur. |
| **Surface tension (N/m)** | Free-surface tension. The default of 0 skips the calculation. |
| **Artificial speed of sound (m/s)** | Fluid compressibility and the acoustic time step. Use at least ten times the expected maximum flow speed. |
| **Reference velocity (m/s)** | Speed used to choose the fluid advection time step. |
| **Wall sample spacing (m)** | Distance between samples on solid boundaries. Check this under **Wall sampling** when changing fluid resolution. |

Click **Lock** before adding fluid sources. **Confirming Unlock removes all
Fluid Blocks and Fluid Jets.** Solid instances stay in the project. To keep
the current setup, choose **File > Save Project As...** before unlocking.

### Add the Event and fluid sources

Click **+** beside **Events** and enter the **Name** and **Steps**.

Click **+** beside the event's **Particle Instances** and choose a source.

- **Fluid Block...** Enter **Minimum corner XYZ (m)** in world coordinates
  and a positive integer for each **Particle count XYZ**. The block starts
  at rest. Each side length equals the count along that axis times the
  spacing. The first particle center is half a spacing inside the block
  along each axis. Blocks may share a face but cannot overlap.
- **Fluid Jet...** Under **Geometry**, set **Outlet center XYZ (m)**,
  **Direction XYZ** and **Radius (m)**. Use a nonzero direction pointing
  downstream. The solver normalizes it. Under **Injection**, set **Speed (m/s)**,
  **Start time (s)** from the start of the event and **Duration (s)**.
  The time between successive layers equals the fluid sample spacing
  divided by the jet speed.
  Set the duration long enough to supply at least one complete layer.

The jet preview shows one circular layer at the outlet. Select the jet
and check **Information** for the particles per layer, total layers,
total particle count, mass flow rate, total mass and end time. Use
**Reconfigure** to change the geometry or injection schedule. To see the
full release, run the event at least until the latest jet end time.

### Couple solids to the fluid

Define a **Particle Material** and **Level-set Particle Geometry** in
**Model**. Under the event's **Particle Instances**, use **Single Level-set
Particle...** or **From Packing...** for a level-set packing. Enable **Fluid
boundary** on each instance that exchanges forces and torques with the
fluid. This option applies only to level-set particles.

The signed-distance field represents the solid geometry. Its zero level
set is the solid surface. Check that signed distances are negative inside
the solid and positive on the fluid side. Several wall slabs can form a tank.
A coupled solid can stay fixed, follow prescribed motion or move in response
to the fluid. The simulation bounds alone do not create physical walls.

For prescribed motion, **Duration (steps)** counts from the start of the
event. Zero keeps the constraint active throughout. A positive value N
releases the body after step N. **L-shaped block settling** holds the block
for 100,000 steps (1 s), then releases it.

### Set the duration, gravity and recording interval

In **Simulation Plan > Run Preparation**, review the following settings.

1. Under **Execution**, [choose CPU or GPU](#choose-cpu-or-gpu) and set
   **Time step (s)**. This is the DEM time step. Event duration equals
   **Steps** multiplied by the DEM time step. For example, 100,000 steps
   at 0.00001 s per step simulate 1 s.
2. Under **Environment**, set **Gravity Z (m/s²)** for the fluid and solids.
   The default is −9.81. Both jet examples use 0. Coupled checkpoint
   imports retain the saved gravity and make this field read-only.
3. Under **Boundary**, **Default** estimates the fluid domain
   from the solids, fluid blocks and expected jet paths. With **Custom**,
   allow space for the outlets, upstream inlet layers and downstream flow.
4. Under **Output**, set **Output interval (steps)**. The interval controls the
   number of frames saved for playback, plots and exports. It does not
   change the integration time step.

Check the event's **Information** panel for the time, step and frame ranges.
Choose **Add to Queue**, then **Run** if the queue is idle. Run Preparation
locks when the project enters the queue.

### Read fluid and solid results

In **Results**, replay the motion of the fluid and solids together or plot
fluid density, pressure and velocity. FunDEMSPH records step zero and each
subsequent multiple of the output interval.

The timeline, time-history plots and **Time (s)** on the Excel workbook's
**Frame** sheet all show the DEM frame time. Each frame contains the most
recent fluid sample. The fluid and solid solvers advance at different
intervals, so consecutive DEM frames can show identical fluid positions.
For comparisons at a specific time, check when the fluid positions were
last updated.

To check the time of a fluid sample, open `results/sph-frame-times.csv`.
Match `step` with **Total step** on the **Frame** sheet. The file contains one row
per recorded frame, including step zero. All times are in seconds.

| Column | Meaning |
| --- | --- |
| `dem_time_s` | Time shown in Results and used on plot axes |
| `native_dem_endpoint_time_s` | End time of the DEM step used for fluid–solid coupling |
| `sph_accepted_time_s` | Time of the latest fluid sample in the frame |
| `sph_position_commit_time_s` | Time of the last update to the recorded fluid positions |

FunDEMSPH displays each fluid sample at the recorded position without
interpolation. Older recordings may omit the sample time file.

For solids with **Fluid boundary** enabled, `results/sph-wall-reactions.csv`
records the fluid force and torque on each coupled solid. Match
`instance_id` to **Particle instance ID** on the workbook's **Frame** sheet.
The `local_index` is the particle number within that instance, starting at 0.
The CSV also gives the torque reference point, the fluid load sample time
and the wall motion time.

To play the synchronized fluid and solid frames in ParaView 6.1, choose
**File > Load State** and open `results/animation/coupling.pvsm`. Both
sequences use the timestamps shown in **Results**. When you resume a
calculation, new frames continue on the same timeline. Keep the entire
`animation/` folder together. This export requires a build with HDF5 support.

The checkpoint in `results/checkpoint/` represents the state at the last
completed step, which may fall between frames. Select `restart.fstart` for
a separate import. Keep its matching SPH companion file in the same folder.
[Resume the project](#continue-or-start-over)
to keep the original simulation time or
[import the checkpoint](#continue-from-a-solver-checkpoint)
to start at step and time zero.

### Display fluid surfaces and jets

In **Results > Animation > Particle Instances**, select a fluid source.
For a jet, **Information** distinguishes inlet particles from released
particles and reports the released mass. The total particle count includes
particles waiting behind the outlet. Released fluid keeps moving after
injection stops.

Set **Shape** to **Free surface** to see a continuous envelope of its visible
particles, or **Arrow** to inspect the velocity field. **Arrow stride** of
5 displays every fifth particle, starting with particle 0. For a jet,
clear **Show inlet particles** to see only the released fluid. On particles
and surfaces, **Pressure** displays negative values as zero. **Signed
pressure** displays the recorded values, including negative pressures.
These controls affect rendering and captures only. The envelope is an
approximation. The original particle positions remain available for probing.

In **Results**, open **View > Render Settings... > Fluid Rendering**.
Choose **Low**, **Medium** (default) or **High** surface quality.
**Merge fluid surfaces** combines visible blocks and jets in Free surface mode
and blends color and opacity at interfaces. Turn it off for separate surfaces.
Use **Glossy fluid** for highlights. **Show jet outlets** adds a ring and
direction arrow at each visible jet. The **Show inlet particles** option on
each jet controls the particles separately. **Signed pressure** uses a
blue–white–red legend with white at 0 Pa.

### Storage and playback

Plot reads only the data needed for the selected curves in current recordings.
Playback loads complete frames. Allow enough memory for the frames in use
and disk space for temporary files.

A longer output interval reduces the number of frames saved. It leaves the
data in each frame unchanged.

FunDEMSPH for Windows can write results and reopen checkpoints on
Windows Subsystem for Linux (WSL) shares. Windows ParaView uses file locks
when it opens those HDF5 frames.
For direct playback with standard ParaView settings, choose a local Windows
project folder. To view a completed WSL run in Windows ParaView, start a
separate viewing session from a new PowerShell window. The following
command disables HDF5 file locking for that session. Use it only after
all writes have finished and keep the files read-only while viewing.

```powershell
$env:HDF5_USE_FILE_LOCKING = "FALSE"
& "C:\Program Files\ParaView 6.1.1\bin\paraview.exe"
```

Then load `results/animation/coupling.pvsm`. The environment setting applies
to that PowerShell session and its child processes.

## Open and prepare a standalone DEM project

Choose **File > Open Project...** and select an existing standalone DEM
`.fundem.json` file. Keep any companion files in the same folder. A standalone
DEM project supports spheres, level-set particles and mixed systems. For a
new fluid simulation, [create a coupled project](#coupled-sphdem).

In **Model**, click **+** beside a category to add a definition.

- Under **Particle Materials**, enter density in kg/m³ and Young's modulus
  in Pa. Poisson's ratio is dimensionless. For a wall, select **Wall**
  instead of entering a density. Forces cannot accelerate a wall, but you
  can prescribe its motion. A geometry with **Wall geometry** selected
  requires a wall material.
- For each shape represented by a level set, add a definition under
  **Level-set Particle Geometries**. The signed-distance field represents
  the particle geometry. Its zero level set is the particle surface.
  Negative values identify the solid side. **Reverse signed-distance field**
  swaps the solid and free sides without moving the surface.
- Create reusable **Sphere Packings** or **Level-set Particle Packings** for
  groups of particles. A packing describes a group in its own local coordinates.
  To place that group in the simulation, [add an instance to an event](#run-events).
  A single level-set particle can use a geometry and material directly.
- Define contact properties for each material pair that can come into contact.
  If the same materials interact through both contact types, define a pair
  in each of the following categories.

| Particles in contact | Definition in Model | Stiffness |
| --- | --- | --- |
| Two spheres, or a sphere and a level-set particle | **Sphere-related Contact Material Pairs** | **From materials** uses Hertz–Mindlin stiffness. With **Custom linear**, enter normal, sliding, rolling and torsional stiffnesses in N/m. |
| Two level-set particles | **Level-set Contact Material Pairs** | Enter normal and tangential stiffnesses per unit contact area in N/m³. Zero disables the corresponding spring. |

For mixed systems, the smallest positive signed distance sampled on the
six faces of each level-set grid must exceed the largest sphere radius
in the project. Increase **Padding (cells)** to extend the grid without
changing the particle dimensions. **Grid spacing (m)** sets the distance
between adjacent grid nodes.

Select a material pair and open **Property > Damping**. The default
**Damping source** is **From restitution**, with a dimensionless
**Restitution coefficient** of 0.9. Choose **Custom dashpots** to enter
damping coefficients in N·s/m. For two level-set particles, the normal
and tangential damping coefficients apply to the whole contact.
Switching sources preserves both sets of inputs.

For bonded particles, create a material under **Bond Materials**.
In **Configuration > Failure**, select **Fracture** or **Stiffness softening**
as needed. Enabling softening also enables fracture. Disabling fracture
clears softening. Enter the material properties in **Property**. To change
the failure options later, choose **Reconfigure**.

## Run events

These instructions apply to standalone DEM projects. [Coupled projects](#coupled-sphdem)
use one simulation event, nonperiodic boundaries and CPU or GPU execution.

1. In **Simulation Plan**, click **+** beside **Events**. Enter **Name** and
   **Steps**. A new event defaults to 100,000 steps.
2. Expand the event and click **+** beside **Particle Instances**.
   Choose **From Packing...** for a group or **Single Level-set Particle...**
   for one particle defined by a geometry and a material.
3. Under **Placement**, set **Position XYZ (m)**. For a packing, this
   places the center of its local bounding box in world coordinates.
   For a single level-set particle, also set **Orientation XYZ (deg)**.
   Under **Initial state**, enter **Velocity XYZ (m/s)** and **Angular
   velocity XYZ (rad/s)**. Add the instance only when it first enters the
   simulation. Its calculated state carries over to subsequent events.
4. Add **Bonds** if needed. Under **Particle External Constraints**, set
   the loads and motions that apply during this event.

### Set the time step, gravity and recording interval

Open **Simulation Plan > Run Preparation** before queueing the project.

- Under **Execution**, choose **Compute mode** and set **Time step (s)**.
  These settings apply to all events. CPU and Hybrid use **CPU threads**.
  GPU and Hybrid use the selected **GPU device**.
- Under **Environment**, set **Gravity Z (m/s²)** for the whole project.
  The default is −9.81. Set 0 for zero vertical gravity.
- Under **Output**, set **Output interval (steps)**. The default is
  1,000 steps. The output interval affects recording frequency and disk use.
  It leaves the integration step unchanged.
- In **Hybrid** mode, the GPU advances spheres and computes all contacts
  and bonds involving a sphere. The CPU advances level-set particles and
  computes interactions between two level-set particles.

In **Run Preparation > Boundary**, select **Default** for a nonperiodic
domain based on the initial bounds of all particles, including those added
in later events. Select **Custom** to enter the minimum and maximum corners
and enable periodicity along X, Y or Z. On each periodic axis, the domain
length must exceed twice the maximum contact search distance. Use a
nonperiodic domain for bonded particles. To confine particles, add wall
geometry and assign a material with **Wall** selected. The domain limits
alone exert no forces.

Event duration equals **Steps** × **Time step (s)**. At the default time step
of 0.00001 s, 100,000 steps represent 1 s. After changing the time step,
check **Time range (s)**, **Step range** and **Frame range** in the
event's **Information** panel.

FunDEMSPH records step 0 after initialization. It then counts steps across
all events, recording a frame at each multiple of the output interval.
For example, an interval of 100 records steps 0, 100, 200 and so on.
If one event ends at step 150, the next frame is still at step 200.
An event boundary or the end of a run adds no extra frame. **Frame range**
shows **None** for an event with no scheduled frame.

For an unbonded model, [run the project queue](#run-the-project-queue).
To connect particles before running, define the bonds below.

### Connecting particles across a gap

Under the event, click **+** beside **Bonds**. A bond can transmit forces
and moments between particles even when their surfaces are separated.

1. Select **Particle instance 1**, **Particle instance 2** and **Bond material**.
   To connect particles within a packing, select the same instance twice.
   Set **Max. gap (m)** to the largest surface separation to include when
   creating bonds. Zero includes touching and overlapping particles.
2. Choose **Normal mode** to locate and orient each bond. **Surface to
   surface** uses the local surface geometry and is the default when either
   particle is a level-set particle. **Center to center** places the bond
   halfway between the facing surface intersections on the line joining
   the particle centers. Two spheres always use **Center to center**.
   The bond normal points from the slave particle to the master particle.
   In a mixed pair, the sphere is the master.
3. Set **Length mode** and **Area mode** independently. The table below
   gives the defaults for new bonds. Existing projects retain their
   saved settings.
4. Under **Stiffness source**, choose **Custom** to enter normal and shear
   stiffnesses in N/m and bending and torsional stiffnesses in N·m/rad
   in **Property**. Choose **Euler–Bernoulli beam** to calculate stiffness
   from the material properties and bond geometry. The beam model requires
   positive length and area. Fracture also requires positive area.

| Particle pair | Default length mode | Default area mode |
| --- | --- | --- |
| Two spheres | **Center distance** | **Radius factor** |
| Sphere and level-set particle | **Custom** | **Radius factor** |
| Two level-set particles | **Custom** | **Surface patch** |

**Center distance** uses the distance between particle centers at bond
creation. For **Custom** length, set **Equivalent length (m)** in **Property**.
This is the undeformed length of the bond. Its initial value is zero.
Enter a positive value before using the beam model.

**Radius factor** multiplies the smaller positive particle radius to give
the radius of the circular bond cross section. For a level-set particle,
the radius is the distance from its local origin to its farthest surface
node. For **Custom** area, enter **Bond area (m²)** in **Property**.

For example, to connect grains up to 0.5 mm apart, enter **0.0005** in
**Max. gap (m)**. For each level-set grid, the smallest positive distance
on its six faces must exceed the gap plus the opposing sphere radius, if
any. Increase **Padding (cells)** if necessary.

The first matching bond definition creates at most one bond per particle
pair. **Center to center** traces a ray from each particle center toward the
other and uses the farthest forward intersection with each level-set mesh.
If a ray misses the mesh, use **Surface to surface**. For coincident centers
with a level-set particle, also select **Custom** length.

For two level-set particles, **Surface patch** identifies the largest
connected region within **Max. gap (m)**. It sums the surface areas
associated with the nodes on each side and takes the smaller sum. For
example, if the sums are 4 mm² and 10 mm², the bond area is 4 mm² in either
normal mode. The gap and mesh resolution can affect this estimate. Each
bond retains its initial area.

With **Surface patch** and **Surface to surface**, the 4 mm² side in this
example determines the bond position and normal. The calculation weights
each midpoint and normal by the corresponding node area. A midpoint lies
halfway between a node and its projection on the other surface. If the
two area sums agree within rounding error, both sides contribute. If only
one side has samples, it determines the area, position and normal.
**Radius factor** and **Custom** area use both sides for surface placement
when available. **Center to center** always uses the two rays for placement.

After running, check the bond count and geometry in
**Results > Animation > Bonds**. Older definitions that connect only particles in contact retain
that rule until you reconfigure them.

## Run the project queue

FunDEMSPH runs one project at a time. **Run**, **Pause** and **Resume** control
the queue, even when you select a different tab. The toolbar below the tabs
controls the selected project.

1. Select a project and click **Add to Queue**. FunDEMSPH saves pending edits
   and checks the plan. If validation fails, correct the reported errors and
   select **Add to Queue** again. While queued, **Model** and **Simulation Plan** are read-only.
2. Repeat for any other projects. The running or paused project appears
   first, followed by the waiting projects. Right-click a waiting tab and
   choose **Move Up in Queue** or **Move Down in Queue** to change the order.
3. If the queue is idle, click **Run**. Switching tabs does not change
   which project is running.

| Queue operation | Command and effect |
| --- | --- |
| Pause and resume the queue | **Pause** suspends the active calculation at the end of the current step. **Resume** continues the same project. |
| Stop the active calculation | Select the active project tab, click **Terminate** and confirm. The solver saves progress at the end of the current step. A paused calculation stops at its saved step. The next queued project can then start. |
| Withdraw a waiting project | Select its tab and click **Remove from Queue**. Earlier progress is preserved and no new recording is created. |

**Terminate** becomes available once the solver can save a restart point.
Finished, terminated and withdrawn projects return to the unqueued group.

### Continue or start over

Choose **File > Open Project...** and select the project's `.fundem.json` file.
You can also pass that file to `FunDEMSPH.exe` at startup. Keep the `results/`
folder beside the project file. The application loads the first recorded frame in
**Results** when available. Opening a recorded project leaves it outside
the queue. The model, run settings and completed events remain locked.

**Add to Queue** continues unfinished work from a valid saved restart
point. Click **Run** if the queue is idle. New frames are appended to
the existing recording. After a standalone
DEM project finishes, you can add more events and queue it again.
Completed events stay locked and their calculations are preserved.

The latest restart step can be later than the last visible frame. With
an interval of 100, termination at step 4,285 leaves a frame at 4,200.
The next calculation step is 4,286 and the next frame is at 4,300. If
the restart data is missing or incompatible, use any readable frames
for inspection. They cannot substitute for the restart data.

To start a separate simulation from a FunDEMGamma `.fstart` file,
[import a solver checkpoint](#continue-from-a-solver-checkpoint).

**Reset permanently deletes the contents of this project's `results/`
folder**, including its recording and restart data. Remove the project from
the queue or terminate its calculation first. Check the project name and
folder in the warning. Choose **Cancel** to keep everything or **Reset and
Delete Results** to unlock the settings and start again from step zero.
FunDEMSPH preserves the model, events, original inputs and files in `exports/`.

## Inspect results

In **Results**, open **Animation** for playback or **Plot** for analysis.
If the project is closed, choose **File > Open Project...** and select
its `.fundem.json` file. Click **Reload** to include frames recorded
after you loaded a plot.

To check memory and disk use for the selected project, click **RAM**,
**GPU** or **Files** on the status bar. During a run, **Resource Usage**
estimates the recording size from newly saved frames and shared data.
Choose **Refresh** to measure disk use directly. Playback loads frames
as needed. To cache more frames, choose **Cache > Preload animation**.

All events and continuations share one recording. If initialization fails,
check the **Console** for details before retrying.

```text
Tank/
├── Tank.fundem.json
├── data-*.fundem-data           companion data, when required
├── assets/                      imported checkpoint, when present
├── results/
│   ├── run.json                 recording manifest
│   ├── frame-index.jsonl        recorded frame index
│   ├── project.json             snapshot of the recorded project
│   ├── definitions/             shared frame definitions
│   ├── frames/                  recorded frames for Animation and Plot
│   ├── analysis.json            saved analysis settings, when available
│   ├── sph-frame-times.csv      fluid sample times for coupled projects
│   ├── sph-wall-reactions.csv   fluid loads on coupled solids, if present
│   ├── animation/               coupled ParaView series, when available
│   └── checkpoint/              solver restart data, when available
└── exports/
    ├── animation/               MP4 videos and PNG scene images
    ├── plots/                   CSV data and PNG, SVG or PDF figures
    └── state/                   Frame Projects, instances and workbooks
```

Export folders are created as needed. Keep the whole project folder together.
Changing an export location leaves the recording in `results/`.

### Play and inspect a recording

Use the five timeline buttons to go to the first, previous, next or last
frame, or to play and pause. Select **0.1×**, **0.25×**, **0.5×**, **1×**,
**2×** or **5×**. **Loop...** repeats a range including both endpoints.
Clear **Repeat range** and choose **Apply** to turn it off. **Go to...**
accepts a frame number (starting at 1), a step or a time. For a step or time it
finds the nearest recorded frame, choosing the earlier frame on a tie.
The playback speed leaves the saved times and the solver time step unchanged.

With a frame open in **Results**, right-click the scene and choose an
inspection tool. Left-click a visible particle to select it for inspection.
To finish, press **Esc** in Render View or right-click and choose
**Stop Inspection**. The Work Tree selection stays in place.

| Tool | Action |
| --- | --- |
| Probe Particle | Read the source, particle number (starting at 0), position and velocity. |
| Measure Distance | Pick two particle centers. The distance in meters updates as you play. A third pick starts a new pair. |
| Follow Particle | Keep the selected particle at the center of the view. |
| Follow Instance | Track the center of the visible bounding box of the particle's instance. |

If the tracked particle is absent or hidden, the tool reports it as unavailable.
A pick on a free surface refers to a recorded particle near the click. Fluid
probes also show the recorded density and pressure, including negative values.

### Choose an export

In **Results**, use **Export** for videos, frame images, particle data
and frame projects. Check the frame number or range before exporting.
These commands use the recording even when a plot is visible. To export
a chart or its data, use the plot toolbar.

| Output | Command | Selection |
| --- | --- | --- |
| MP4 video | **Animation (MP4)...** | First and last frames, inclusive. Choose 20, 30 (default) or 60 fps. |
| PNG image | **Frame Image (PNG)...** | One recorded frame |
| Reusable solid instance | **Particle Instance (DAT)...** | One solid instance at the chosen frame |
| Project for inspection | **Frame Project...** | One standalone DEM frame with its contacts and bonds |
| Excel workbook | **Property > Information > Export** | One solid instance, fluid source, contact pair or bond definition at the displayed frame |
| CSV data | Plot toolbar **Export Data (CSV)...** | All curves in Chart or the filtered rows in Data Table |
| PNG, SVG or PDF chart | Plot toolbar **Export Figure...** | Chart of the loaded samples, available in either view |

Use **Import > Particle Instance (DAT)...** for an exported solid
instance. Open a Frame Project with **File > Open Project...** and keep its
data files alongside it. The project supports inspection. To continue, reopen
the original project or import a solver checkpoint into a separate project.
For coupled recordings, **Frame Project...** is unavailable. Reopen the project
to inspect the recording. Coupled continuation requires both checkpoint files.

### Use the export dialog

All exports use the same dialog. For an MP4 video, **Playback speed**
sets the simulation time shown per second of video. **Frame rate (fps)**
sets the number of video frames per second. The exporter can repeat or
skip recorded frames. To capture more detail during a rapid impact,
reduce **Output interval (steps)** before running the simulation.

1. Select the frame, object or Plot to export. When **Settings** appears,
   choose the options for this export, such as the video frame range or
   figure format.
2. Under **Output**, edit **File name** without the extension. The group
   heading shows the extension that will be added automatically.
3. Keep the suggested **Directory**, enter another folder or select
   **Browse...**. Choose a location outside the recorded `results/` folder.
   **Reset directory** returns to the project's default export category.
   This change applies only to the current export.
4. Choose **Export**. If the file already exists, check the path before
   choosing **Replace**. Errors appear in the same dialog for correction.
5. After export, choose **Open file**, **Open folder** or **Close**.

### Export one object to Excel

1. In **Results > Animation**, select one solid instance, fluid source,
   contact pair or bond definition. Choose **Property > Information > Export**.
   The button is disabled when the object has no records in the displayed frame.
2. The dialog keeps the frame you selected even while the calculation
   continues. Edit the suggested `<frame number>-<object name>` or leave it
   unchanged. The application adds `.xlsx`.
3. Choose the directory, then **Export** or **Replace**.

This action is available only in Results. The workbook includes all records
for the selected object, including hidden ones. Particle numbers start at 0
within each instance. The default workbook directory is `exports/state/`.
SPH rows include smoothing length, position, velocity, density and
**Signed pressure (Pa)**, including negative values.
The workbook metadata identifies the DEM clock and points to
`results/sph-frame-times.csv` for the fluid sample and position times.
Jet rows also include **Is inlet** to distinguish inlet particles from released particles.
Solid particles include position, velocity, quaternion orientation and
angular velocity, plus the sphere radius or level-set geometry name.

Contact and bond records identify both particles by instance name and
particle number. Contacts involving a sphere include direct torque, sliding
spring deformation and elastic energies for normal, sliding, rolling and
torsional motion. Contacts between two level-set particles include the area
assigned to each contact node, tangential spring deformation and energy.
Bond rows include the type, position, normal, force, torque about the bond
point, damage factor and energies for normal, shear, bending and torsional
deformation. Broken bonds remain in the sheet. A blank cell means the
value was unavailable.
A recorded elastic energy of zero appears as 0.

### Inspect contacts and bonds

Expand **Animation > Contacts** and select the two instance names.
**Property** shows the contact type. For two spheres, **Center-to-center
cylinder** joins the centers using the nearest periodic image. Contacts
involving a level-set particle always appear as disks centered at the
recorded contact points, perpendicular to the contact normals.

Under **Animation > Bonds**, choose **Bond cylinder**. Each cylinder is
centered on the recorded bond point. Its axis follows the bond normal
and its height equals the recorded equivalent length. **Display size**
and **Scale by value** affect only the radius. Choose **Point-normal disk**
for a disk perpendicular to the bond normal.

To restrict the visible objects, click **+** beside **Animation > Filter**
and choose **Clip** or **Threshold**. Select **Objects** from one category.
An empty selection has no effect. **Clip** tests particle centers and
contact or bond points against a plane. **Threshold** retains values within
a specified range. Filters affect the animation, frame images and videos.
Plots and data exports use their own selections.

### Plot recorded quantities

In **Results**, click **+** beside **Plot**. Choose **Time history**, **XY curve**,
**Scatter** or **Histogram** directly. For **Uniaxial compression** or
**Three-point bending**, open **Mechanical Tests**. Both tests let you set up
the first curve while creating the chart. All charts appear under **Plot**.

For a time history, choose the **Data source** when you create the plot.
Click **+** beside **Curves**. Under **Objects**, select at least one
object to measure. Choose a **Quantity**, a **Component** for vectors and
a **Reduction**.
For example, **Position**, **Z** and **Mean** give the average height
of the selected particles.

To create several curves together, choose **Add another** after each
curve except the last. Choose **Apply** to load all curves. **Cancel**
discards the pending changes.

Switch between **Data Table** and **Chart** to view the same samples.
Select cells and choose **Copy** or press **Ctrl+C** to copy their values.
When you reopen a project, FunDEMSPH restores the saved plot settings.
Choose **Reload** to load the saved plot or include newly recorded frames.
Playing the animation leaves the plot unchanged.

### Inspect and export a view

In any workspace, use **X-axis ruler**, **Y-axis ruler** and **Z-axis ruler**
on the Render View toolbar to show any combination of axes. Each ruler
measures signed distances in meters from the world origin. Tick spacing
adjusts as you zoom. Turn all three off to restore the lower-left orientation
triad. PNG images and MP4 videos include the same rulers or triad.

- Drag with the right mouse button to pan in any workspace. A right-click
  opens a menu only when a Results frame is displayed.
- Point at the area of interest and scroll to zoom. Choose **Fit All** (**F**)
  or **Fit Selection** (**Shift+F**) to frame the visible scene or the
  selected objects. Both commands respect active filters.
- Select one or more objects in the Work Tree. Turn on **Orbit Selection**
  in the Render View toolbar and drag with the left mouse button to rotate
  around the center of their combined visible bounds. The button highlights
  when active. With the button off or no visible selection, rotation uses
  the current view center. Standard views switch immediately.
- Choose **View > Saved Views > Save Current View...** and enter a name. To return to
  that view, select its name under **View > Saved Views**. Each workspace
  has its own list. Use **Manage Views...** to rename or delete a view.
- Open **View > Render Settings...**. Use **Lighting** for the
  direction and intensity of the light and **Image Quality** for ambient
  occlusion and anti-aliasing. **Reset Camera** restores the default direction,
  perspective and scene fit.
- Open **Results > Animation > Legend** and select a **Quantity**.
  Use **Current frame** for the visible values, **History** to compare frames
  on one scale, or **Custom** to enter fixed limits in SI units.
- Choose a **Color map** and **Orientation**. The default is a vertical
  Viridis bar on the right. Signed pressure in FunDEMSPH starts with Coolwarm.
  Turn off **Show legend** to hide just the scale. Choose **Custom** under
  **Color map** to edit the two endpoint colors.
- Drag a bar to move it. In a small view, click **+N** to bring a hidden
  quantity into view.
- **Advanced** starts collapsed. Click anywhere on the row to show or hide
  its controls. Change the length, thickness, tick count or significant
  digits, or use **Reset position**.
  Clear length or tick count for automatic sizing.
- Render View color legends in Simulation Plan and Results default to **SI**
  units (m/s, m, N, Pa, J). Under **Advanced > Unit scaling**, choose
  **Auto** for SI prefixes or **Scientific** for a shared power of ten.
  Saved choices are preserved. PNG and MP4 captures use the selected units
  and omit the **+N** control.
- In **Export > Frame Image (PNG)...**, choose the frame. Select **Custom** to
  enter a pixel width and height. Enable **Transparent background** to place
  the rendered objects and annotations on a different background.

### Edit several animation objects

Select rows in **Results > Animation** within **Particle Instances**, **Contacts** or
**Bonds**. Use Ctrl-click to toggle individual rows, Shift-click for a range,
or Ctrl+A with the tree focused to select the current category. A plain click
starts a new selection. Ctrl-click and Shift-click across categories leave the
previous selection intact.

**Information** shows the number of selected objects and their combined count
in the displayed frame. Select one object to export its workbook. **Display**
offers the options common to the selection. **Mixed** indicates different
values. Changing one field leaves each object's other settings intact. A single
**Undo** restores the previous values for all selected objects.

Use a category checkbox to show or hide all its objects. A partial check means
some are visible. Clicking it shows the whole category. A selected row's
checkbox applies to the selection. An unselected row's checkbox affects only
that row. Visibility stays independent of opacity and the other categories.

## Continue from a solver checkpoint

Use this workflow to create a separate project. To resume the same project,
see [Continue or start over](#continue-or-start-over).

Checkpoint import requires a build with HDF5 support. Keep the original
checkpoint files available until you save the new project.

1. Choose **Import > Solver Checkpoint (FSTART)...** and select the primary
   `.fstart` file, usually `restart.fstart`. For a coupled calculation,
   keep the matching SPH companion file in the same folder. Review the
   imported state in **Results**.
2. In **Simulation Plan**, add an event after the imported state. Enter
   **Steps** for the new event.
3. In **Run Preparation**, check the restored **Environment > Gravity Z (m/s²)**,
   boundary, time step and compute mode.
4. Save the new project. Choose **Add to Queue**, then **Run** if the queue
   is idle. The new recording begins at step and time zero.

The first save and each **Save Project As...** copy the checkpoint files
into the new project's `assets/` folder and verify their contents. Keep
this folder with the project. Older projects may refer to files elsewhere
until you use **Save Project As...**.

### Coupled checkpoint settings

The fluid settings, gravity, DEM bounds and time step remain fixed.
**Boundary mode** displays **From checkpoint**. The imported project keeps
its particle instances, fluid sources and bonds. You cannot add new ones
to this coupled continuation. Choose **CPU** or a supported **GPU**.

### Standalone DEM checkpoint settings

FunDEMGamma restores particle states, contact springs, bond history, boundary
coordinates and periodic axes. To preserve periodic contacts, keep the
original axes and bounds on those axes. Define the external loads and
prescribed motions required for the new event. The first frame shows the
contacts and forces recalculated at initialization.

### Resolve material or geometry conflicts

- A fixed wall and a moving solid may share a checkpoint material. If
  multiple definitions refer to the same material pair, use identical
  parameters within each contact family. Sphere-related and level-set
  definitions remain independent.
- For sphere–level-set contacts, the smallest **positive** signed distance
  on the six faces of each level-set grid must exceed the largest sphere
  radius in the project. If a bond uses a gap, check that the same distance
  also exceeds the gap plus the opposing sphere radius, if any.
