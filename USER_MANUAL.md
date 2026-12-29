# FunDEM 2.0.1 user manual

[Find a command](#find-a-command) ·
[Open and prepare a project](#open-and-prepare-a-project) ·
[Choose where to save files](#choose-where-to-save-files) ·
[Run events](#run-events) · [Inspect results](#inspect-results) ·
[Continue from a solver checkpoint](#continue-from-a-solver-checkpoint)

## Find a command

Choose **File > Open Project...** to open an existing `.fundem.json` project
and its results. Use **File > Built-in Examples** to choose an example.
Choose **Help > User Guide**
for instructions by topic or **Help > Keyboard Shortcuts** for the current bindings.

| Task | Where to go |
| --- | --- |
| Set the default project directory and execution settings | **Edit > Preferences...** |
| Set the name and location of a project | **File > New Project...** or **Save Project As...** |
| Change execution or recording interval | **Simulation Plan > Run Preparation** |
| Find the recording on disk | Open `results/` beside the project file. |
| Find objects using a material, geometry or Packing | Right-click the definition in **Model** and choose **References...** |
| Restore a hidden panel or reset panel sizes | **View > Panels** or **View > Restore Layout** |
| Show memory, disk and cache controls | Click **RAM**, **GPU** or **Files** on the status bar |
| Save or recall a named view | **View > Saved Views** |
| Set lighting and image quality | **View > Render Settings...** |
| Inspect particles in Results | Right-click the displayed frame in Render View |
| Open another project | **File > Open Project...** or **+** to create a new one |
| Switch projects in the same window | Select a tab beside **Run**, **Pause** or **Resume** in the second row |
| Close a project | Click **×** on its tab. Remove it from the queue or terminate its calculation first, then resolve any unsaved changes. |
| Change the order of waiting projects | Right-click a waiting project's tab |
| Import or export project data | Choose **Import** or **Export** after **Reset** in the third row |
| Toggle full screen | **View > Full Screen** or **F11** |
| Find the version, FunDEMGamma source and third-party notices | **Help > About FunDEM** |

**Edit > Undo** and **Redo** apply to the active editor, the project or the
separate Results history. Right-click a Work Tree selection and choose
**Delete...**, or press Delete while the tree has focus. In Results, only
editable analysis objects can be deleted this way.

## Open and prepare a project

Keep the deployed application folder together and launch `FunDEM.exe`. **File > New Project...** creates a DEM project. Open an existing DEM `.fundem.json` project. Keep its companion data files together. The application uses FunDEMGamma for geometry preprocessing and simulation.

Under **Model**, create **Particle Materials**, **Level-set Particle Geometries** and any reusable **Sphere Packings** or **Level-set Particle Packings**. Select a pair under **Sphere-related Contact Material Pairs** or **Level-set Contact Material Pairs**. Under **Property > Damping**, **Damping source** defaults to **From restitution**, with a restitution coefficient of 0.9. Choose **Custom dashpots** to enter explicit coefficients. Switching sources retains the values for both options.

For **Level-set Contact Material Pairs**, enter **Normal stiffness (N/m³)** and **Tangential stiffness (N/m³)** per unit contact area. Zero disables the corresponding spring. **Custom dashpots** uses **Normal damping (N·s/m)** and **Tangential damping (N·s/m)** for the whole pair. **Tangential friction** is dimensionless. Sphere-related pairs use **Sliding** for these fields and specify stiffness in N/m.

Under **Bond Materials**, set the numeric coefficients in **Property**. Open **Configuration** to switch on **Fracture** or **Stiffness softening**. Turning on softening also enables fracture. Turning off fracture clears softening.

Under **File > Built-in Examples**, choose **Small-scale Examples** (5),
**Medium-scale Examples** (5) or **Large-scale Examples** (4).
Start with **Sphere rebound** in
the small group or **Brazil nut segregation** in the medium group.
See the [example guide](EXAMPLE_GUIDE.md) for particle counts, event
timing and recording intervals.

## Choose where to save files

At startup and after you close the last project, the tab bar is empty.
Choose **File > Open Project...** to open a saved project. A tab appears
only after you open or create a project. Cancelling leaves the tabs unchanged.

To create a project, click **+** or choose **File > New Project...**.
Enter **Project name** and choose the
parent folder under **Location**. Type an absolute path or use **Browse...**.
Check **Project directory** and **Available space**, then choose **Create**.
For example, naming the project `Silo` creates `Silo/Silo.fundem.json`
under the selected location. Choose an unused project name in that folder.

**File > Save Project** updates the current project. **Save Project As...**
creates a new project folder without copying past runs. Keep the project file
and its companion data together. When importing a solver checkpoint, save
the continuation project before adding it to the queue.

**Edit > Preferences... > Projects** sets the **Default project directory**.
Both applications initially suggest `Documents/FunDEM Projects`. A saved
custom directory takes precedence. Use **Restore Defaults** and **Save**
to return to the initial location. Existing files stay in place.

**File > Built-in Examples** uses `Built-in/<example name>/` under the
default project directory. A new example starts from the packaged model.
Open the saved example to continue its work. To create a separate copy
without results, use **Save Project As...**.

In **Simulation Plan > Run Preparation**, check **Project directory**,
**Available space** and **Estimated storage**. The project folder holds
one `results/` directory and a separate `exports/` directory. Keep each
project in its own folder.

Older projects open with their saved time step. The first computing Event
supplies the recording interval if the project has none. For separate State
and Animation intervals, the smaller valid interval applies. **Save Project**
writes one interval under Run Preparation and drops the old output path.
Opening a file alone leaves the original file and its recordings intact.

## Run the project queue

The running or paused project appears first. Waiting projects follow in
queue order. The remaining tabs appear in the order you opened them.
Removing a project from the queue, finishing a run or terminating it
returns its tab to the unqueued group. The same project stays selected as tabs move.

1. Select a project tab. Click **Add to Queue** at the left of the third
   row. The app checks the plan and saves pending project edits before
   queueing. A queued project locks Model and Simulation Plan, including
   Run Preparation. Look for locks in the Work Tree's right column and
   corner badges on the sidebar icons. Right-click a waiting tab to change
   its queue position.
2. Click **Run** in the main window. The app prepares the first project
   and opens its recording before enabling **Terminate**. One project runs
   at a time. You can work on another project while it runs. Changing tabs
   leaves the queue order intact.
3. Use **Pause** to stop after a complete step. The next project waits.
   The same button becomes **Resume** and continues the paused project.
4. To end this project's turn early, choose **Terminate** on its own row
   and confirm. The solver saves a restart point at a completed step. A
   paused calculation stops at its current step. The next waiting project
   starts after the restart point is saved.
5. To withdraw a waiting entry, choose **Remove from Queue** in its row.
   This creates no new recording and preserves earlier progress.

### Continue or start over

Choose **File > Open Project...** and select the project's `.fundem.json` file.
You can also pass that file to `FunDEM.exe` at startup. Keep the `results/`
folder beside the project file. The app loads the first recorded frame in
**Results** when available. A recorded project stays outside the queue with
the model and completed Events locked.

Playback loads later frames as needed. To cache more frames, click **RAM**,
**GPU** or **Files** on the status bar and choose **Cache > Preload animation**.
Use **Import > Solver Checkpoint (FSTART)...** to start from a `.fstart` file.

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

**Reset permanently deletes the contents of this project's `results/`
folder**, including its recording and restart data. First remove a waiting
entry or terminate its calculation. Check the project name in the warning.
Choose **Cancel** to keep everything. Confirming clears progress and
unlocks the model and calculation settings for a new run from step zero.
The project definition, original input assets and files in `exports/`
are preserved.

## Run events

An older project may specify different output intervals in individual Events. When no project-wide value
exists, the first integration Event sets the shared interval. The Project log reports any conversion.
Review **Run Preparation** before saving. A zero-duration checkpoint does not select the interval.


In **Simulation Plan**, add an Event and add its particle instances. A Packing instance reuses the selected Packing. Choose **Single Level-set Particle...** to place a particle from a geometry and particle material. Set its position, orientation, initial velocity and initial angular velocity in the same form.

Configure external constraints on the Event that uses them. In **Add Event** or **Reconfigure Event**, set **Name** and **Steps**. The default is 100,000 steps.

Open **Simulation Plan → Run Preparation** to set the compute mode, **Time step (s)** and **Output interval (steps)** for the whole project. Set **CPU threads** for CPU or Hybrid execution. Projects without a saved thread count use one thread. GPU and Hybrid require a CUDA-enabled build and a compatible NVIDIA device.

In **Run Preparation > Boundary**, choose **Default** for a nonperiodic box based on the initial bounds of all particles, including particles introduced later. Choose **Custom** to enter the world-space minimum and maximum corners and enable periodicity independently on X, Y and Z. These settings apply to all Events. On each enabled axis, the period must exceed twice the maximum contact search reach. Use a nonperiodic domain for projects with Bonds. Add wall geometry to model a physical enclosure.

Each Event lasts **Steps** × **Time step (s)**. The default time step is 0.00001 s, so an Event with 100,000 steps lasts 1 s. Check **Time range (s)**, **Step range** and **Frame range** in the Event’s **Information** panel after changing the time step.

Review the Events in order. Click **Add to Queue**, then **Run** when
the queue is idle. See [Run the project queue](#run-the-project-queue)
for pause, termination, continuation and reset.

New recordings store each frame as indexed fields. Plot reads the fields
needed by the selected curves. Playback reads and checks the complete frame.
For older supported recordings, opening the saved project uses the original
stream reader.
Allow space for decoded data in memory and temporary files on disk.

Older projects with one common Event time step open with that value in
Run Preparation. If ordinary Events use different time steps, opening stops
with an error so that no Event duration changes silently. Existing recordings
retain their original timestamps.

A longer output interval reduces the number of frames saved. It leaves the
data in each frame unchanged.

FunDEM records Step 0 after the solver first initializes. Later frames are
recorded at cumulative step multiples of the output interval across all
Events. For example, an interval of 100 records steps 0, 100, 200 and so on.
The last recorded frame can precede the final integration step.

If validation fails, use the reported issues to locate and correct the
affected objects before adding the project to the queue again.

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
**Results → Animation → Bonds**. Existing contact-only recipes keep their
original selection until you reconfigure them.

## Inspect results

Open the saved project and select **Results**. Plot data stays at its
last loaded state until you choose **Reload**. Video, PNG and Excel exports
use the selection and recorded data accepted when the export starts.

Automatic **Resource Usage** updates follow the visible project tab.
While that tab follows a live run, it adds the byte counts of newly
committed frames and shared definitions from the verified index. The
totals include replaced boundary frames still stored on disk.
Use **Refresh** for a full disk measurement.

All Events and continuations use the same project directory. For a new
recording, the app writes the project snapshot, frame index and manifest
before publishing the results folder. If initialization fails, check
Console for the error and review the project before retrying.

```text
Silo/
├── Silo.fundem.json
├── assets/                  imported checkpoint and other inputs
├── results/
│   ├── run.json             recording manifest
│   ├── frame-index.jsonl    committed frame index
│   ├── project.json         snapshot of the recorded project
│   ├── definitions/        shared frame definitions
│   ├── frames/             recorded frames
│   ├── animation/           animation files when available
│   └── checkpoint/          solver restart data
└── exports/
    ├── animation/           MP4 videos and PNG scene images
    ├── plots/               CSV data and PNG, SVG or PDF figures
    └── state/               Frame Projects, instances and workbooks
```

Export folders are created as needed. When moving a project, keep the
whole project directory together.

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

### Choose an export

With **Results** active, use **Export** for recorded frames. Check
the recording and frame number or range before saving. These commands use
the recorded scene even when a Plot is visible.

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

All data, animation, image and figure exports use the same
dialog.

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

### Inspect contacts and plots

Expand **Animation → Contacts** and select the pair directly by its two instance names. Its Property shows the contact type. For sphere–sphere contacts, **Center-to-center cylinder** joins the two centers using the nearest periodic image. Sphere–Level-set and Level-set–Level-set contacts use disks centered at their recorded points and perpendicular to their normals.

Under **Animation → Bonds**, choose **Bond cylinder** to see each bond centered at its recorded point and aligned with its normalized normal. The full height is the recorded equivalent length (reference length). **Display size** and **Scale by value** affect only the cylinder radius. Choose **Point-normal disk** to see a disk perpendicular to the same normal.

In **Results**, click **+** beside **Plot**. Choose **Time history**, **XY curve**,
**Scatter** or **Histogram** directly. For **Uniaxial compression** or
**Three-point bending**, open **Mechanical Tests**. Both tests let you set up
the first curve while creating the chart. All charts appear under **Plot**.

To add several curves in one read, choose **Add another** after each definition except the last. Choose **Apply** to load the batch. **Cancel** discards the pending definitions.

Time histories for the same recording, objects and quantity can reuse previously calculated components and statistics. This in-memory cache is bounded and follows the recorded frame sequence. Use **Reload** to include newly committed frames.

Choose **Data Table** or **Chart** to switch the Plot view. **Copy** and
**Ctrl+C** copy selected table cells. **Reload** updates the accepted
samples from the recording.

The project restores the saved presentation for the same recording.
Use **Reload** to read the Plot data.

In any workspace, use **X-axis ruler**, **Y-axis ruler** and **Z-axis ruler** in the Render View toolbar to show any combination of axes. Each ruler measures signed distances in meters from the world origin. Tick spacing adjusts as you zoom. Turn all three off to restore the lower-left orientation triad.

Exported PNG images and MP4 videos include the same rulers or orientation triad.

### Inspect and export a view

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
- Render View color legends in Simulation and Results default to **SI**
  units (m/s, m, N, Pa, J). Under **Advanced > Unit scaling**, choose
  **Auto** for SI prefixes or **Scientific** for a shared power of ten.
  Saved choices are preserved. PNG and MP4 captures use the selected units
  and omit the **+N** control.
- In **Export > Frame Image (PNG)...**, choose the frame. Select **Custom** to
  enter a pixel width and height. Enable **Transparent background** to place
  the rendered objects and annotations on a different background.

### Edit several animation objects

Select rows in **Results → Animation** within **Particle Instances**, **Contacts** or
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

A fixed wall and a moving solid can refer to the same native checkpoint material. All aliases of the
same material pair must use identical parameters within each contact family. If a conflict is reported,
edit the conflicting pair before continuing. Sphere-related and Level-set parameters remain independent.
For sphere contact, the largest sphere radius must be smaller than the minimum positive signed distance
on the six faces of each participating Level-set grid. A padding count alone cannot establish clearance.


1. Choose **Import > Solver Checkpoint (FSTART)...** and select a `restart.fstart` checkpoint created by FunDEMGamma. The checkpoint opens in **Results**.
2. Switch to **Simulation Plan** and add an Event after the imported State. Set **Steps** for the new Event. Gravity defaults to the checkpoint value.
3. Review the time step, restored boundary and compute mode in **Run Preparation**.
4. Save the project. Select **Add to Queue**, then **Run** if the queue is idle.

The first save of an imported checkpoint and each **Save Project As** copy
and verify the native `.fstart` file in the new project's `assets/` folder.
Keep `assets/` with the project when moving it. Older projects retain their
external checkpoint references until you use **Save Project As**.

FunDEMGamma restores the saved boundary corners, periodic axes, particle state, contact springs and Bond history. The imported bounds and axes are available in **Run Preparation**. Keep the original periodic axes and bounds on those axes to continue the saved periodic contacts. Define any external load or motion callbacks needed for subsequent steps in the continuation Event. The continuation starts at step and time zero. Its first recorded frame contains the contacts and forces recalculated during initialization.
