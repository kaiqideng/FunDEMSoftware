# FunDEMSPH user manual

FunDEMSPH simulates fluid flow and its interaction with solid particles.
It couples smoothed particle hydrodynamics (SPH) with the discrete element
method (DEM). For a first run, choose **File > Built-in Examples > Water jet
impact on a plate**, select **Add to Queue**, then **Run**. Open **Results >
Animation** to play the recording. The [example guide](EXAMPLE_GUIDE.md)
describes all four built-in projects.

| I want to… | Start here |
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
Shortcuts** for the current bindings.

| Task | Where to go |
| --- | --- |
| Set the default project directory and execution settings | **Edit > Preferences...** |
| Set the name and location of a project | **File > New Project...** or **Save Project As...** |
| Change compute mode, time step, boundary or recording interval | **Simulation Plan > Run Preparation** |
| Find the recording on disk | Open `results/` beside the project file. |
| Find objects using a material, geometry or Packing | Right-click the definition in **Model** and choose **References...** |
| Restore a hidden panel or reset panel sizes | **View > Panels** or **View > Restore Layout** |
| Show memory, disk and cache controls | Click **RAM**, **GPU** or **Files** on the status bar |
| Save or recall a named view | **View > Saved Views** |
| Set lighting and image quality | **View > Render Settings...** |
| Inspect particles in Results | Right-click the displayed frame in Render View |
| Create a project in a new tab | Click **+** next to the project tabs or choose **File > New Project...** |
| Switch projects in the same window | Select a tab beside **Run**, **Pause** or **Resume** in the second row |
| Close a project | Click **×** on its tab. Remove it from the queue or terminate its calculation first, then resolve any unsaved changes. |
| Change the order of waiting projects | Right-click a waiting project's tab |
| Import or export project data | Use **Import** or **Export** beside **Reset** on the active project’s toolbar. **Export** requires a recorded frame in **Results**. |
| Toggle full screen | **View > Full Screen** or **F11** |
| Find the version, FunDEMGamma source and third-party notices | **Help > About FunDEMSPH** |

**Edit > Undo** and **Redo** apply to the active editor, the project or the
separate Results history. Right-click a Work Tree selection and choose
**Delete...**, or press Delete while the tree has focus. In Results, only
editable analysis objects can be deleted this way.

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
**Save Project As...** to try different settings without losing the original run.

In **Simulation Plan > Run Preparation**, check **Project directory**,
**Available space** and **Estimated storage**. The project folder holds
one `results/` directory and a separate `exports/` directory. Keep each
project in its own folder.

### Opening an older project

Older projects with one common Event time step use that value in Run
Preparation. If Events specify different time steps, FunDEMSPH cannot open
the project with a single time step. If a project has no shared
output interval, FunDEMSPH uses the interval from the first Event that
advances the simulation. If the Event specifies separate State and
Animation intervals, FunDEMSPH uses the shorter valid interval.
**Save Project** stores this interval under Run Preparation. Opening the
project leaves the original file and recordings unchanged.

## Choose CPU or GPU

Extract the entire Windows x64 archive, then open `Windows/FunDEMSPH.exe`.
The same executable supports both CPU and GPU calculations. The package
includes the runtime libraries. You can run it without installing the CUDA
Toolkit.

Before choosing **Add to Queue**, open **Simulation Plan > Run Preparation**.
Under **Execution**, set **Compute mode**.

- **CPU** is the default. Set **CPU threads** to the number of threads to use.
- **GPU** advances the fluid and Level-set solids on one NVIDIA GPU. Select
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
Event, nonperiodic boundaries and at least one Fluid Block or Fluid Jet.
Solids are optional. A jet can run without an initial block of fluid.

### Set the fluid properties

Under **Simulation Plan > SPH Settings**, all Fluid Blocks and Fluid Jets
share the same fluid properties and wall sampling settings.

| Setting | What it controls |
| --- | --- |
| **Fluid sample spacing (m)** | Distance between adjacent particle centers in a block or jet layer. |
| **Smoothing length (m)** | The fluid kernel includes neighbors within twice this length. |
| **Reference density (kg/m³)** | Initial particle mass equals reference density times the cube of the fluid sample spacing. |
| **Dynamic viscosity (Pa·s)** | Viscous forces. Zero disables physical viscosity. Numerical dissipation can still occur. |
| **Surface tension (N/m)** | Free-surface tension. The default of 0 skips the calculation. |
| **Artificial speed of sound (m/s)** | Fluid compressibility and the acoustic time step. Use at least ten times the expected maximum flow speed. |
| **Reference velocity (m/s)** | Speed used to choose the fluid advection time step. |
| **Wall sample spacing (m)** | Distance between samples on solid boundaries. Check this under **Wall sampling** when changing fluid resolution. |

Click **Lock** before adding fluid sources. **Unlock removes all Fluid Blocks
and Fluid Jets.** Solid instances stay in the project. To keep the current
setup while trying different fluid properties, save a separate copy first.

### Add the Event and fluid sources

Click **+** beside **Events** and enter the **Name** and **Steps**. Select
the Event to set **Simulation > Gravity Z (m/s²)** in Property. The default
is −9.81 m/s². Both jet examples use zero gravity.

Click **+** beside the Event's **Particle Instances** and choose a source.

- **Fluid Block...** Enter **Minimum corner XYZ (m)** in world coordinates
  and a positive integer for each **Particle count XYZ**. The block starts
  at rest. Each side length equals the count along that axis times the
  spacing. The first particle center is half a spacing inside the block
  along each axis. Blocks may share a face but cannot overlap.
- **Fluid Jet...** Under **Geometry**, set **Outlet center XYZ (m)**,
  **Direction XYZ** and **Radius (m)**. Use a nonzero direction pointing
  downstream. The solver normalizes it. Under **Injection**, set **Speed (m/s)**,
  **Start time (s)** from the start of the Event and **Duration (s)**.
  The interval between layers is the fluid sample spacing divided by speed.
  Set the duration long enough to supply at least one complete layer.

The jet preview shows one circular layer at the outlet. Select the jet
and check **Information** for the particles per layer, total layers,
total particle count, mass flow rate, total mass and end time. Use
**Reconfigure** to change the geometry or injection schedule. To see the
full release, run the Event at least until the latest jet end time.

### Couple solids to the fluid

Define a **Particle Material** and **Level-set Particle Geometry** in
**Model**. Under the Event's **Particle Instances**, use **Single Level-set
Particle...** or **From Packing...** for a Level-set packing. Enable **Fluid
boundary** on each instance that exchanges forces and torques with the
fluid. This option applies only to Level-set particles.

Use solid wall geometry with negative signed distance inside the solid and
positive distance on the fluid side. Several wall slabs can form a tank.
A coupled solid can stay fixed, follow prescribed motion or move in response
to the fluid. The simulation bounds alone do not create physical walls.

For prescribed motion, **Duration (steps)** counts from the start of the
Event. Zero keeps the constraint active throughout. A positive value N
releases the body after step N. **L-shaped block settling** holds the block
for 100,000 steps (1 s), then releases it.

### Set the duration and recording interval

In **Simulation Plan > Run Preparation**, review the three groups.

1. **Execution**. [Choose CPU or GPU](#choose-cpu-or-gpu) and set **Time
   step (s)**. Event duration equals **Steps** times the time step. For
   example, 100,000 steps at 0.00001 s per step simulate 1 s.
2. **Boundary**. With **Default**, the solver estimates the fluid domain
   from the solids, fluid blocks and expected jet paths. With **Custom**,
   allow space for the outlets, upstream inlet layers and downstream flow.
3. **Output**. Set **Output interval (steps)**. The interval controls the
   number of frames saved for playback, plots and exports. It does not
   change the integration time step.

Check the Event's **Information** panel for the time, step and frame ranges.
Choose **Add to Queue**, then **Run** if the queue is idle. Run Preparation
locks when the project enters the queue.

### Read fluid and solid results

In **Results**, replay the motion of the fluid and solids together or plot
fluid density, pressure and velocity. FunDEMSPH records step zero and each
subsequent multiple of the output interval.

The timeline, time-history plots and **Time (s)** on the Excel workbook's
**Frame** sheet show the DEM frame time.
Each frame contains the most recent fluid sample. Because the fluid and
solid solvers advance at different intervals, successive frames can show the
same fluid positions.

To check the time of a fluid sample, open `results/sph-frame-times.csv`.
Match `step` with **Total step** on the **Frame** sheet. The file contains one row
per recorded frame, including step zero. All times are in seconds.

| Column | Meaning |
| --- | --- |
| `dem_time_s` | Time shown in Results and used on plot axes |
| `native_dem_endpoint_time_s` | DEM endpoint passed to the coupling solver |
| `sph_accepted_time_s` | Time of the latest fluid sample |
| `sph_position_commit_time_s` | Time of the last update to the recorded fluid positions |

FunDEMSPH displays each fluid sample at the recorded position without
interpolation. Older recordings may omit the sample time file.

For solids with **Fluid boundary** enabled, `results/sph-wall-reactions.csv`
records the fluid force and torque on each coupled solid. Match
`instance_id` to **Particle instance ID** on the workbook's **Frame** sheet.
The `local_index` is the particle number within that instance, starting at 0.
The CSV also gives the torque reference point, the fluid load sample time
and the wall motion time.

After the calculation finishes, check for `results/animation/coupling.pvsm`.
If present, open ParaView 6.1 and choose **File > Load State** to load this
file and play the synchronized fluid and solid sequences. Keep the files
in `animation/` together. This export requires a build with HDF5 support.

The checkpoint in `results/checkpoint/` represents the state at the last
completed step, which may fall between frames. Select `restart.fstart` for
a separate import. Keep its matching SPH companion file in the same folder. [Resume the project](#continue-or-start-over)
to keep the original simulation time or [import the checkpoint](#continue-from-a-solver-checkpoint)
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
clear **Show inlet particles** to
see only the released fluid. On particles and surfaces, **Pressure** clips
negative readings to zero, while **Signed pressure** retains the recorded
sign. These controls affect rendering and captures only. The envelope is an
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

Windows FunDEMSPH can write results and reopen checkpoints on WSL
shares. Windows ParaView uses file locks when it opens those HDF5 frames.
For direct playback with standard ParaView settings, choose a local Windows
project folder. To view a completed WSL run in Windows ParaView, start a
separate read-only viewing session from a new PowerShell window.

```powershell
$env:HDF5_USE_FILE_LOCKING = "FALSE"
& "C:\Program Files\ParaView 6.1.1\bin\paraview.exe"
```

Then load `results/animation/coupling.pvsm`. The environment setting applies
to that PowerShell session and its child processes.

## Open and prepare a standalone DEM project

Choose **File > Open Project...** and select an existing standalone DEM
`.fundem.json` file. Keep any companion files in the same folder. A standalone
DEM project supports spheres, Level-set particles and mixed systems. For a
new fluid simulation, [create a coupled project](#coupled-sphdem).

In **Model**, click **+** beside a category to add a definition.

- Define **Particle Materials** and any **Level-set Particle Geometries**.
- Create reusable **Sphere Packings** or **Level-set Particle Packings** for
  groups of particles. A packing describes a group in its own local coordinates.
  To place that group in the simulation, [add an instance to an event](#run-events).
  A single level-set particle can use a geometry and material directly.
- Define the contact properties for each pair of materials. A model containing
  both particle types can use both contact families for the same materials.

| Contact | Definition in Model | Stiffness |
| --- | --- | --- |
| Sphere–sphere or sphere–Level-set | **Sphere-related Contact Material Pairs** | **From materials** uses Hertz–Mindlin stiffness. **Custom linear** takes normal, sliding, rolling and torsional stiffnesses in N/m. |
| Level-set–Level-set | **Level-set Contact Material Pairs** | Enter normal and tangential stiffnesses per unit contact area in N/m³. Zero disables the corresponding spring. |

Select a pair and open **Property > Damping**. **Damping source** defaults
to **From restitution** with a coefficient of 0.9. Choose **Custom dashpots**
to specify damping coefficients directly. For Level-set pairs, normal and
tangential damping are in N·s/m for the whole contact. Switching sources
preserves both sets of inputs.

Under **Bond Materials**, set the numeric coefficients in **Property**.
Open **Configuration** to enable **Fracture** or **Stiffness softening**.
Enabling softening also enables fracture. Disabling fracture clears softening.

## Run events

These instructions apply to standalone DEM projects. [Coupled projects](#coupled-sphdem)
use one simulation Event, nonperiodic boundaries and CPU or GPU execution.

1. In **Simulation Plan**, click **+** beside **Events**. Enter **Name** and
   **Steps**. A new event defaults to 100,000 steps.
2. Expand the event and click **+** beside **Particle Instances**.
   Choose **From Packing...** for a group or **Single Level-set Particle...**
   for one particle defined by a geometry and a material.
3. Set the initial position, orientation, velocity and angular velocity.
   Existing particles keep their calculated state across events. Add an
   instance only in the event where it enters the simulation.
4. Add **Bonds** if needed. Under **Particle External Constraints**, set
   the loads and motions that apply during this event.

### Set the time step and recording interval

Open **Simulation Plan > Run Preparation** before queueing the project.

- Under **Execution**, choose **Compute mode** and set **Time step (s)**.
  These settings apply to all Events. CPU and Hybrid use **CPU threads**.
  GPU and Hybrid use the selected **GPU device**.
- Under **Output**, set **Output interval (steps)**. The default is
  1,000 steps. The output interval affects recording frequency and disk use.
  It leaves the integration step unchanged.
- Hybrid integrates spheres on the GPU and Level-set particles on the CPU.
  Contacts and bonds involving a sphere run on the GPU. Interactions between
  two Level-set particles run on the CPU.

In **Run Preparation > Boundary**, select **Default** for a nonperiodic
domain based on the initial bounds of all particles, including those added
in later events. Select **Custom** to enter the minimum and maximum corners
and enable periodicity along X, Y or Z. On each periodic axis, the domain
length must exceed twice the maximum contact search distance. Use a
nonperiodic domain for bonded particles. To confine particles physically,
add wall geometry.

Event duration equals **Steps** × **Time step (s)**. At the default time step
of 0.00001 s, 100,000 steps represent 1 s. After changing the time step,
check **Time range (s)**, **Step range** and **Frame range** in the
event's **Information** panel.

FunDEMSPH records step 0 after initialization. It then counts steps across
all events, recording a frame at each multiple of the output interval. For example, an interval of 100 records steps 0, 100, 200 and so on.
If one event ends at step 150, the next frame is still at step 200.
Changing events or finishing a run does not add an extra frame.

For an unbonded model, [run the project queue](#run-the-project-queue).
To connect particles before running, define the bonds below.

### Connecting particles across a gap

1. In the Bond configuration, select the two solid Particle Instances and
   a Bond Material. Select the same Packing instance twice to connect grains
   inside it. Use **Max. gap (m)** for spheres, mixed pairs and Level-set pairs.
   Zero includes touching and overlapping surfaces.
2. If either particle is a Level-set particle, choose **Normal mode**.
   **Surface to surface** uses the local surface geometry by default.
   **Center to center** points from slave to master and places the Bond
   halfway between the facing surface intersections on the center line.
   Two spheres always use **Center to center**.
3. Choose **Length mode** and **Area mode** independently of placement.
   New Bonds between two spheres default to **Center distance**, the
   distance between particle origins at creation. Pairs with a Level-set
   particle default to **Custom** length. **Equivalent length (m)** starts
   at 0 in Property. Enter a positive length for beam stiffness.
   Opening an existing project preserves its saved settings.
   **Surface patch** is the default area mode for two Level-set particles.
   **Radius factor** is the default for pairs with a sphere. It scales the
   smaller positive radius to obtain the Bond radius.
   A Level-set particle uses the distance from its local origin to its
   farthest surface node for this calculation. **Custom** lets you enter
   **Equivalent length (m)** or **Bond area (m²)** in Property.
4. Select **Custom** stiffness to enter four stiffnesses in Property, or
   **Euler–Bernoulli beam** to derive them from the material and Bond geometry.
   A beam needs positive length and area. Fracture also needs positive area.

For example, to connect grains up to 0.5 mm apart, enter **0.0005**.
Choose a custom length if you want to model a short neck independently of
the grain centers. Increase Level-set grid padding if the search band reaches
the grid boundary. Mixed pairs need room for the sphere radius plus the gap.

The first matching recipe creates at most one Bond per particle pair.
**Center to center** casts a ray from each particle center toward the
other and uses the outermost forward hit on each Level-set mesh. If a ray
misses the mesh, use **Surface to surface**. For coincident centers with
a Level-set particle, also select **Custom** length.

For two Level-set particles, **Surface patch** sums the node areas
on each side of the largest connected region within **Max. gap**.
For example, if the two sides cover 4 and 10 mm², the Bond area is
4 mm² in either normal mode. This mode needs no area input. Changing the
gap or mesh resolution can affect the estimate. Each Bond keeps its initial
area.

With **Surface to surface**, the 4 mm² side supplies the area-weighted
midpoints and normals. A midpoint lies halfway between a node and its
projection on the other surface. Equal sums within rounding error use
both sides for placement. A single sampled side supplies the area, point
and normal. **Radius factor** and **Custom** area use both sides for
surface placement when available. **Center to center** always uses the
two rays for placement.

The search creates no contact force between separated particles. A Bond has
its own force law. Inspect the count and shape in
**Results > Animation > Bonds**. Existing contact-only recipes keep their
original selection until you reconfigure them.

## Run the project queue

FunDEMSPH runs one project at a time. **Run**, **Pause** and **Resume** control
the queue, even when you select a different tab. The toolbar below the tabs
controls the selected project.

1. Select a project and click **Add to Queue**. FunDEMSPH checks the plan and
   saves pending edits. If the check fails, correct the reported issues and
   try again. While queued, **Model** and **Simulation Plan** are read-only.
2. Repeat for any other projects. The running or paused project appears
   first, followed by the waiting projects. Right-click a waiting tab and
   choose **Move Up in Queue** or **Move Down in Queue** to change its turn.
3. If the queue is idle, click **Run**. You can work on another project
   while the queue runs. Switching tabs leaves the running project unchanged.

| What you want to do | Action and effect |
| --- | --- |
| Take a break | **Pause** holds the queue at the next complete step. **Resume** continues the same project. |
| Stop the current calculation and let the next project run | Select the running tab, click **Terminate** and confirm. The solver saves progress at a complete step. A paused calculation stops at its current step. |
| Withdraw a waiting project | Select its tab and click **Remove from Queue**. Earlier progress is preserved and no new recording is created. |

**Terminate** becomes available once the solver can save a restart point.
Finished, terminated and withdrawn projects return to the unqueued group.

### Continue or start over

Choose **File > Open Project...** and select the project's `.fundem.json` file.
You can also pass that file to `FunDEMSPH.exe` at startup. Keep the `results/`
folder beside the project file. The app loads the first recorded frame in
**Results** when available. A recorded project stays outside the queue with
the model and completed Events locked.

**Add to Queue** continues unfinished work from a valid saved restart
point. Click **Run** if the queue is idle. The continuation appends to
the same recording and retains its existing frames. After a standalone
DEM project finishes, you can add more Events and queue it again.
Completed Events stay locked and their calculations are preserved.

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
its `.fundem.json` file. Click **Reload** to include frames recorded after you loaded a plot.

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
accepts a one-based frame number, a step or a time. For a step or time it
finds the nearest recorded frame, choosing the earlier frame on a tie.
The playback speed leaves the saved times and the solver time step unchanged.

With a frame open in **Results**, right-click the scene to see the
inspection tools. Left-click a visible particle to
inspect it. While a tool is active, the right-click menu also offers
**Stop Inspection**. Press **Esc** to stop from the viewport. The Work Tree
selection stays in place.

| Tool | Action |
| --- | --- |
| Probe Particle | Read the source, zero-based particle number, position and velocity. |
| Measure Distance | Pick two particle centers. The distance in meters updates as you play. A third pick starts a new pair. |
| Follow Particle | Keep the selected particle at the center of the view. |
| Follow Instance | Track the center of the visible bounds of its instance. |

If the tracked particle is absent or hidden, the tool reports it as unavailable.
A pick on a free surface refers to a recorded particle near the click. Fluid
probes also show the recorded density and pressure, including negative values.

### Choose an export

With **Results** active, use **Export** for recorded frames. Check
the recording and frame number or range before saving. These commands use
the recorded scene even when a Plot is visible.

| Output | Command | Selection |
| --- | --- | --- |
| MP4 video | **Animation (MP4)...** | First and last frames, inclusive. Choose 20, 30 (default) or 60 fps. |
| PNG image | **Frame Image (PNG)...** | One recorded frame |
| Reusable solid instance | **Particle Instance (DAT)...** | One solid instance at the chosen frame |
| Project for inspection | **Frame Project...** | One standalone DEM frame with its Contacts and Bonds |
| Excel workbook | **Property > Information > Export** | One Particle Instance, Contact pair or Bond recipe at the displayed frame |
| CSV data | Plot toolbar **Export Data (CSV)...** | All curves in Chart or the filtered rows in Data Table |
| PNG, SVG or PDF chart | Plot toolbar **Export Figure...** | Chart of the loaded samples, available in either view |

Use **Import > Particle Instance (DAT)...** for an exported solid
instance. Open a Frame Project with **File > Open Project...** and keep its
data files alongside it. The project supports inspection. To continue, reopen
the original project or import a native checkpoint into a separate project.
For coupled recordings, **Frame Project...** is unavailable. Reopen the project
to inspect the recording. Coupled continuation requires both checkpoint files.

### Use the export dialog

All exports use the same dialog. The video frame rate controls how the
recorded frames are sampled for playback. For more detail during a rapid
impact, reduce **Output interval (steps)** before running the simulation.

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

1. In **Results > Animation**, select one Particle Instance, fluid source, Contact pair or Bond recipe
   and choose **Property > Information > Export**. The button is disabled
   when the object has no records in the displayed frame.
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
angular velocity, plus the sphere radius or Level-set geometry name.

Contact and Bond endpoints use instance names and zero-based particle
numbers. Sphere-related Contacts include direct torque, sliding spring
deformation, and normal, sliding, rolling and torsional elastic energy.
Level-set–level-set Contacts include tributary contact area and tangential
spring deformation and energy. Bond rows also contain type, point, normal,
force, Bond-point torque, damage factor and the four mode energies.
Broken Bonds remain in the sheet. A blank cell means the value was unavailable.
A recorded elastic energy of zero appears as 0.

### Inspect contacts and bonds

Expand **Animation > Contacts** and select the pair directly by its two instance names. Its Property shows the contact type. For sphere–sphere contacts, **Center-to-center cylinder** joins the two centers using the nearest periodic image. Sphere–Level-set and Level-set–Level-set contacts use disks centered at their recorded points and perpendicular to their normals.

Under **Animation > Bonds**, choose **Bond cylinder** to see each bond centered at its recorded point and aligned with the bond normal. The full height is the recorded equivalent length (reference length). **Display size** and **Scale by value** affect only the cylinder radius. Choose **Point-normal disk** to see a disk perpendicular to the same normal.

### Plot recorded quantities

In **Results**, click **+** beside **Plot**. Choose **Time history**, **XY curve**,
**Scatter** or **Histogram** directly. For **Uniaxial compression** or
**Three-point bending**, open **Mechanical Tests**. Both tests let you set up
the first curve while creating the chart. All charts appear under **Plot**.

For a time history, choose the **Data source** when you create the plot.
Click **+** beside **Curves** and select the **Objects** to measure.
Choose a **Quantity**, a **Component** for vectors and a **Reduction**.
For example, **Position**, **Z** and **Mean** give the average height
of the selected particles.

To create several curves together, choose **Add another** after each
curve except the last. Choose **Apply** to load all curves. **Cancel**
discards the pending changes.

Switch between **Data Table** and **Chart** to view the same samples.
Select cells and choose **Copy** or press **Ctrl+C** to copy their values.
When you reopen a project, FunDEMSPH restores the saved plot settings.
Choose **Reload** to read the data or include newly recorded frames.

### Inspect and export a view

In any workspace, use **X-axis ruler**, **Y-axis ruler** and **Z-axis ruler** in the Render View toolbar to show any combination of axes. Each ruler measures signed distances in meters from the world origin. Tick spacing adjusts as you zoom. Turn all three off to restore the lower-left orientation triad.

Exported PNG images and MP4 videos include the same rulers or orientation triad.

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

1. Choose **Import > Solver Checkpoint (FSTART)...** and select the primary
   `.fstart` file, usually `restart.fstart`. For a coupled calculation,
   keep the matching SPH companion file in the same folder. Review the
   imported state in **Results**.
2. In **Simulation Plan**, add an Event after the imported state. Enter
   **Steps** for the new Event. The initial gravity setting comes from the
   checkpoint.
3. In **Run Preparation**, review the restored boundary, time step and
   compute mode.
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
prescribed motions required for the new Event. The first frame shows the
contacts and forces recalculated at initialization.

### Resolve material or geometry conflicts

- If a fixed wall and a moving solid share a material in the checkpoint,
  check that their definitions of the same contact material pair agree
  within each family. Sphere-related and Level-set pairs can use different
  parameters.
- For sphere–Level-set contact, the largest participating sphere radius must
  be smaller than the minimum positive signed distance on all six faces of
  the Level-set grid. Check the physical clearance as well as the number of
  padding cells.
