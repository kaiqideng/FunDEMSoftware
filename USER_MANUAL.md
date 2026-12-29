# FunDEM 2.0.1 user manual

FunDEM simulates how spherical and irregular particles move, come into
contact and break their bonds. Each project has three workspaces.
**Model** defines the particles and materials. **Simulation Plan** controls
when particles enter and how the calculation runs. **Results** shows the
recorded motion, forces and other quantities.

For a first run, choose **File > Built-in Examples > Small-scale Examples > Sphere rebound**.
Select **Add to Queue**, then **Run** if the queue is idle. See the
[example guide](EXAMPLE_GUIDE.md#run-sphere-rebound) to plot the bounce.

[Find a command](#find-a-command) · [Set up a model](#open-and-prepare-a-project) ·
[Project folders](#choose-where-to-save-files) · [Events and bonds](#run-events) ·
[Run the queue](#run-the-project-queue) · [Resume or reset](#continue-or-start-over) ·
[Inspect results](#inspect-results) · [Export](#choose-an-export) ·
[Import a checkpoint](#continue-from-a-solver-checkpoint)

## Find a command

Use **Help > User Guide** for instructions by topic and **Help > Keyboard
Shortcuts** for the current key bindings.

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
| Reopen a project with its results | **File > Open Project...** and select the `.fundem.json` file |
| Switch projects in the same window | Select a tab beside **Run**, **Pause** or **Resume** in the second row |
| Close a project | Click **×** on its tab. Remove it from the queue or terminate its calculation first, then resolve any unsaved changes. |
| Change the order of waiting projects | Right-click a waiting project's tab |
| Import or export project data | Use **Import** or **Export** beside **Reset** on the active project's toolbar. **Export** requires a recorded frame in **Results**. |
| Toggle full screen | **View > Full Screen** or **F11** |
| Find the version, FunDEMGamma source and third-party notices | **Help > About FunDEM** |

**Edit > Undo** and **Redo** apply to the active editor, the project or the
separate Results history. Right-click a Work Tree selection and choose
**Delete...**, or press Delete while the tree has focus. In Results, only
editable analysis objects can be deleted this way.

## Open and prepare a project

If you installed FunDEM from the Microsoft Store, open it from the Start
menu. For a portable installation, extract the entire ZIP and open
`Windows/FunDEM.exe`. Keep the DLLs, plugins and data folders with the
executable. The CPU package runs without CUDA. The CUDA package also
supports GPU and Hybrid execution with a compatible NVIDIA GPU and driver.

Choose **File > New Project...** and [select a location](#choose-where-to-save-files).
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

In models with spheres, leave enough padding around each level-set surface.
The smallest positive signed distance on the six grid faces must exceed the
largest sphere radius in the project.

Select a pair and open **Property > Damping**. **Damping source** defaults
to **From restitution** with a coefficient of 0.9. Choose **Custom dashpots**
to specify damping coefficients directly. For Level-set pairs, normal and
tangential damping are in N·s/m for the whole contact. Switching sources
preserves both sets of inputs.

For bonded particles, create a material under **Bond Materials** and
enter its properties in **Property**.
Open **Configuration** to enable **Fracture** or **Stiffness softening**.
Enabling softening also enables fracture. Disabling fracture clears softening.

## Choose where to save files

Each tab represents one project. When you start FunDEM or close the last
project, the tab bar is empty. Choose **File > Open Project...** to open
an existing project.

To create a project, click **+** or choose **File > New Project...**.
Enter **Project name** and choose the parent folder under **Location**.
Type an absolute path or use **Browse...**.
Check **Project directory** and **Available space**, then choose **Create**.
For example, naming the project `Silo` creates `Silo/Silo.fundem.json`
under the selected location. Choose an unused project name in that folder.

**File > Save Project** updates the current project. **Save Project As...**
creates a new project folder without copying past runs. Keep the project file
and its companion data together. When importing a solver checkpoint, save
the continuation project before adding it to the queue.

**Edit > Preferences... > Projects** sets the **Default project directory**.
FunDEM initially suggests `Documents/FunDEM Projects`. A saved
custom directory takes precedence. Use **Restore Defaults** and **Save**
to return to the initial location. Existing files stay in place.

The first time you select an example from **File > Built-in Examples**,
FunDEM creates a working copy in `Built-in/<example name>/` under the
default project directory. Selecting the same example again opens that copy,
including saved edits and results. To try different settings while keeping
the original recording, use **File > Save Project As...**.

In **Simulation Plan > Run Preparation**, check **Project directory**,
**Available space** and **Estimated storage**. Each project has
one `results/` directory and a separate `exports/` directory. Keep each
project in its own folder.

### Opening an older project

For older projects with a common time step, FunDEM uses that value in
**Run Preparation**. If events use different time steps, FunDEM reports a
conflict to prevent unintended changes to their durations. If a project
lacks a shared recording interval, FunDEM uses the interval from the first
event that advances the simulation. Where separate State and Animation
intervals are present, it uses the smaller valid interval.

**Save Project** saves the shared interval and removes the previous output
path from the project settings. Existing recordings keep their original
timestamps.

## Run events

An event is a stage of the calculation. For example, use one event to let
particles settle and a second to open a gate.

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

FunDEM records step 0 after initialization. It then counts steps across
all events, recording a frame at each multiple of the output interval.
For example, an interval of 100 records steps 0, 100, 200 and so on.
If one event ends at step 150, the next frame is still at step 200.
Changing events or finishing a run does not add an extra frame.

For an unbonded model, [run the project queue](#run-the-project-queue).
To connect particles before running, define the bonds below.

### Connecting particles across a gap

Under the event, click **+** beside **Bonds**. A bond connects a selected
pair of particles and can transmit forces across a gap.

1. Choose **Particle instance 1**, **Particle instance 2** and a bond
   material. Select the same packing instance twice to connect grains
   within it. Set **Max. gap (m)** to the greatest surface separation
   to include. Zero includes touching and overlapping surfaces.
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
4. Select **Custom** stiffness to enter four stiffnesses in **Property**, or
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

For two level-set particles, **Surface patch** finds the largest connected
region within **Max. gap** and sums the node areas separately on each side.
For example, if the two sides cover 4 and 10 mm², the Bond area is
4 mm² in either normal mode. This mode needs no area input. Changing the
gap or mesh resolution can affect the estimate. Each Bond keeps its initial
area.

With **Surface patch** and **Surface to surface**, FunDEM uses the
area-weighted midpoints and normals on the 4 mm² side. A midpoint lies halfway between a node and its
projection on the other surface. Equal sums within rounding error use
both sides for placement. A single sampled side supplies the area, point
and normal. **Radius factor** and **Custom** area use both sides for
surface placement when available. **Center to center** always uses the
two rays for placement.

The gap setting affects which bonds form. Separated particles can transmit
load through a bond without making contact. After running, inspect the count
and shape in **Results > Animation > Bonds**. Older contact-only definitions
keep their original selection rule until you reconfigure them.

## Run the project queue

FunDEM runs one project at a time. **Run**, **Pause** and **Resume** control
the queue, even when you select a different tab. The toolbar below the tabs
controls the selected project.

1. Select a project and click **Add to Queue**. FunDEM saves pending edits
   and checks the plan. If the check fails, correct the reported issues and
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
You can also pass that file to `FunDEM.exe` at startup. Keep the `results/`
folder beside the project file. The app loads the first recorded frame in
**Results** when available. Opening a recorded project leaves it outside
the queue. The model, run settings and completed events remain locked.

**Add to Queue** continues unfinished work from a valid saved restart
point. Click **Run** if the queue is idle. The continuation appends to
the same recording and retains its existing frames. When a project finishes, you
can add more events and queue it again. Completed events stay locked and
their calculations are preserved.

The latest restart step can be later than the last visible frame. With
an interval of 100, termination at step 4,285 leaves a frame at 4,200.
The next calculation step is 4,286 and the next frame is at 4,300. If
the restart data is missing or incompatible, use any readable frames
for inspection. They cannot substitute for the restart data.

To start a separate simulation from a FunDEMGamma `.fstart` file,
[import a solver checkpoint](#continue-from-a-solver-checkpoint).

**Reset permanently deletes all files in this project's `results/` folder**,
including its recording and restart data. Remove the project from
the queue or terminate its calculation first. Check the project name and
folder in the warning. Choose **Cancel** to keep everything or **Reset and
Delete Results** to unlock the settings and start again from step zero.
FunDEM preserves the model, events, original inputs and files in `exports/`.

## Inspect results

In **Results**, open **Animation** for playback or **Plot** for analysis.
If the project is closed, choose **File > Open Project...** and select
its `.fundem.json` file.

To check memory and disk use for the selected project, click **RAM**,
**GPU** or **Files** on the status bar. During a run, **Resource Usage**
estimates the recording size from newly saved frames and shared data.
Choose **Refresh** to measure disk use directly. Playback loads frames
as needed. To cache more frames, choose **Cache > Preload animation**.

All events and continuations share one recording. If initialization fails,
check the **Console** for details before retrying.

```text
Silo/
├── Silo.fundem.json
├── data-*.fundem-data       companion data, when required
├── assets/                  imported checkpoint, when present
├── results/
│   ├── run.json             recording manifest
│   ├── frame-index.jsonl    committed frame index
│   ├── project.json         snapshot of the recorded project
│   ├── definitions/         shared frame definitions
│   ├── frames/              recorded frames for Animation and Plot
│   ├── analysis.json        saved analysis settings, when available
│   ├── kinetic-energy.csv   optional per-step history in Sphere rebound
│   └── checkpoint/          restart data, when available
└── exports/
    ├── animation/           MP4 videos and PNG scene images
    ├── plots/               CSV data and PNG, SVG or PDF figures
    └── state/               Frame Projects, instances and workbooks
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

A hidden or absent particle appears as unavailable.

### Choose an export

In **Results**, choose **Export** for videos, images, particle data or
a frame project. These commands use the recorded scene even when a plot is
visible. To export a chart or its data, use the plot toolbar.

| Output | Command | Selection |
| --- | --- | --- |
| MP4 video | **Animation (MP4)...** | First and last frames, inclusive. Choose 20, 30 (default) or 60 fps. |
| PNG image | **Frame Image (PNG)...** | One recorded frame |
| Reusable solid instance | **Particle Instance (DAT)...** | One solid instance at the chosen frame |
| Project for inspection | **Frame Project...** | One complete DEM frame with its Contacts and Bonds |
| Excel workbook | **Property > Information > Export** | One Particle Instance, Contact pair or Bond recipe at the displayed frame |
| CSV data | Plot toolbar **Export Data (CSV)...** | All curves in Chart or the filtered rows in Data Table |
| PNG, SVG or PDF chart | Plot toolbar **Export Figure...** | Chart of the accepted samples, available in either view |

Use **Import > Particle Instance (DAT)...** for an exported solid
instance. Open a Frame Project with **File > Open Project...** and keep its
data files alongside it. The project supports inspection. To continue, reopen
the original project or import a native checkpoint into a separate project.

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

1. In **Results > Animation**, select one Particle Instance, Contact pair or Bond recipe
   and choose **Property > Information > Export**. The button is disabled
   when the object has no records in the displayed frame.
2. The dialog keeps the frame you selected even while the calculation
   continues. Edit the suggested `<frame number>-<object name>` or leave it
   unchanged. The application adds `.xlsx`.
3. Choose the directory, then **Export** or **Replace**.

This action is available only in Results. The workbook includes all records
for the selected object, including hidden ones. Particle numbers start at 0
within each instance. The default workbook directory is `exports/state/`.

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

### Filter the animation

Click **+** beside **Animation > Filter**, choose **Clip** or **Threshold**
and select **Objects** from one category. An empty selection has no effect.
Select the new filter to edit its settings in **Property**.

- **Clip** keeps the side of the plane that the normal points toward. It
  checks particle centers and contact or bond points, hiding whole objects.
- **Threshold** keeps values within a range. Select a quantity and, for
  vectors, a component or magnitude.

Filters affect the animation, frame images and videos. Plots and data
exports use their own selections.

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
When you reopen a project, FunDEM restores the saved plot settings.
Choose **Reload** to read the data or include newly recorded frames.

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
  Viridis bar on the right.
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
checkpoint available until you save the new project.

1. Choose **Import > Solver Checkpoint (FSTART)...** and select the
   FunDEMGamma `.fstart` file. The checkpoint opens in **Results**.
2. Switch to **Simulation Plan** and add an event after **Imported State**.
   Set **Steps**. Gravity defaults to the value stored in the checkpoint.
3. Review the time step, restored boundary and compute mode in **Run Preparation**.
   Define external loads and prescribed motions for the new event.
4. Save the project. Select **Add to Queue**, then **Run** if the queue is idle.

The first save of an imported checkpoint and each **Save Project As** copy
and verify the native `.fstart` file in the new project's `assets/` folder.
Keep `assets/` with the project when moving it. Older projects retain their
external checkpoint references until you use **Save Project As**.

FunDEMGamma restores the domain bounds, periodic axes, particle states,
contact springs and bond history. Preserve the original periodic axes and
bounds along those axes to continue the saved periodic contacts. Time and
step numbering restart at zero. The first frame shows the contacts and
forces recalculated during initialization.

### Resolving import issues

- A fixed wall and a moving solid may share a checkpoint material. If
  multiple definitions refer to the same material pair, use identical
  parameters within each contact family. Sphere-related and level-set
  definitions remain independent.
- For sphere–level-set contacts, the smallest **positive** signed distance
  on the six faces of each level-set grid must exceed the largest sphere
  radius in the project. If a bond uses a gap, check that the same distance
  also exceeds the gap plus the opposing sphere radius, if any.
