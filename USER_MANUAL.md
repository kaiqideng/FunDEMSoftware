# FunDEM 2.0 user manual

## Open and prepare a project

Keep the deployed application folder together and launch `FunDEM.exe`. **File > New Project...** creates a DEM project. Open an existing DEM `.fundem.json` project. Keep its companion data files together. The application uses FunDEMGamma for geometry preprocessing and simulation.

Under **Setup**, create **Particle Materials**, **Level-set Particle Geometries** and any reusable **Sphere Packings** or **Level-set Particle Packings**. Select a pair under **Sphere-related Contact Material Pairs** or **Level-set Contact Material Pairs**. Under **Property > Damping**, **Damping source** defaults to **From restitution**, with a restitution coefficient of 0.9. Choose **Custom dashpots** to enter explicit coefficients. Switching sources retains the values for both options.

Under **Bond Materials**, set the numeric coefficients in **Property**. Open **Configuration** to switch on **Fracture** or **Stiffness softening**. Turning on softening also enables fracture. Turning off fracture clears softening.

## Run events

In **Simulation**, add an Event and add its particle instances. A Packing instance reuses the selected Packing. Choose **Single Level-set Particle...** to place a particle from a geometry and particle material. Set its position, orientation, initial velocity and initial angular velocity in the same form.

In a Bond recipe, select the particle instances and a Bond Material. Configure external constraints on the Event that uses them. Choose the time step and number of steps in the Event settings.

Open **Simulation → Run Preparation** to set the compute mode and project-wide **Output interval (steps)**. Type the output directory or select it with **Browse**. The default `results` folder sits beside the saved project. Save the project before using a relative path, or choose an absolute path. Set **CPU threads** for CPU or Hybrid execution. Projects without a saved thread count use one thread. GPU and Hybrid require a CUDA-enabled build and a compatible NVIDIA device.

In **Run Preparation > Boundary**, choose **Default** for a nonperiodic box based on the initial bounds of all particles, including particles introduced later. Choose **Custom** to enter the world-space minimum and maximum corners and enable periodicity independently on X, Y and Z. These settings apply to all Events. On each enabled axis, the period must exceed twice the maximum contact search reach. Use a nonperiodic domain for projects with Bonds. Add wall geometry to model a physical enclosure.

Submit the Events in order. Run Preparation stays editable after submission. Click **Run** to check and use the current settings. The settings lock when execution starts. **Pause** preserves progress within the session. **Reset** stops any active calculation, preserves saved results and unlocks Run Preparation.

FunDEM records Step 0 after the solver first initializes. Later frames are
recorded at cumulative step multiples of the output interval across all
Events. For example, an interval of 100 records steps 0, 100, 200 and so on.
The last recorded frame can precede the final integration step.

## Inspect results

Each run creates a separate folder inside the **Run Preparation** output directory.

```text
run-.../
├── results/             saved frames, input project, and run.json
└── exports/
    ├── animation/       MP4 videos and PNG scene images
    ├── plots/           CSV data and PNG, SVG, or PDF figures
    ├── state/           State projects, particle instances (DAT), and State workbooks (XLSX)
    └── settings/        analysis settings
```

In **File > Open Results...**, select the folder containing `run.json`. In an export dialog, enter the **File name** without its extension. FunDEM adds the extension for the selected format and creates the category folder as needed. Set the project's output directory in **Simulation > Run Preparation**. For a compatible flat archive, exports go to `exports/<archive-name>/` beside the recording folder. Keep the run folder together when moving its recordings and exports.

**Save Project As** and import commands still use file pickers. Exporting the State workbook for an authored Particle Instance in **Simulation** uses `exports/state/` under the project's configured output directory.

Use **Results** to play recorded frames and plot values from the same recording. Use **Go to…** to open **Go to Recorded Frame** and find the frame nearest a step or time. The dialog shows the matched frame, step and time. A tie selects the earlier recording. Select a Particle Instance, Contact pair or Bond and click **Export** in Information to save the current frame as `<frame number>-<object name>.xlsx` under the run’s `exports/state` directory. Particle numbers start at 0 within each instance.

Expand **Animation → Contacts** and select the pair directly by its two instance names. Its Property shows the contact type. Sphere–Level-set and Level-set–Level-set contacts use disks centered at their recorded points and perpendicular to their normals.

Use **File > Save Analysis Settings** or **Load Analysis Settings** to reuse a recording’s camera, display, legend, filters and Plot definitions. Use **Reload** to recalculate a restored Plot. The File menu exports **Video (MP4)**, **Image (PNG)**, **Particle Instance (DAT)** and **State Project**. In Simulation, a Particle Instance’s **Export** action saves its authored initial state with frame number 0.

In any workspace, turn on **World axes** in the Render View toolbar to replace the lower-left orientation triad with signed X, Y and Z axes graduated in meters. Turn it off to restore the triad.

Use **File > Export State Project...** to save one complete recorded frame, including every Particle Instance and its Contacts and Bonds. Choose the frame and enter the file name. **Export Particle Instance (DAT)** keeps its separate one-instance workflow.

The workbench opens Results archives and State projects saved in the current desktop format. Open a State project's `.fundem.json` file with **File > Open Project** to inspect its snapshot, and keep its companion data files together.

## Continue from a State

1. Choose **File > Import State** and select a `restart.fstart` checkpoint created by FunDEMGamma. The checkpoint opens in **Results**.
2. Switch to **Simulation** and add an Event after the imported State. Set how many steps to run. The time step and gravity default to the checkpoint values.
3. Review the restored boundary and choose a compute mode in **Run Preparation**. Submit the Event and click **Run**.

Exports from a State preview go to `exports/<preview-run-id>/` under the loaded project's configured output directory. A native checkpoint defaults to a folder named `<checkpoint-name>-results` beside the checkpoint. For a relative output path in an exported State project, FunDEM uses that project's folder as the base.

FunDEMGamma restores the saved boundary corners, periodic axes, particle state, contact springs and Bond history. The imported bounds and axes are available in **Run Preparation**. Keep the original periodic axes and bounds on those axes to continue the saved periodic contacts. Define any external load or motion callbacks needed for subsequent steps in the continuation Event. The continuation starts at step and time zero. Its first recorded frame contains the contacts and forces recalculated during initialization. Keep the original `.fstart` file at its recorded location if you save and reopen the project.
