# FunDEMSPH example guide

## Run an example

1. Choose **File > Built-in Examples**. Start with **Water jet impact on a plate**
   to see a fluid strike a fixed solid, or **Opposing water jets** to study
   fluid flow without any solids.
2. In **Simulation Plan > Run Preparation > Execution**, set **Compute mode**
   to **CPU** or **GPU**. For GPU execution, select a compatible NVIDIA
   device. Keep the supplied time step, output interval and boundary settings.
3. Choose **Add to Queue**, then **Run** if the queue is idle. In
   **Results > Animation**, press **Play** to view the recording.

The first time you open an example, FunDEMSPH saves a working copy under
`Built-in/<example name>/` in the default project directory, initially
`Documents/FunDEM Projects`. Choosing the same example again opens that
copy with your changes and results. Use **File > Save Project As...** to
try different settings in a separate project without copying the recording.

## Simulation settings

Duration is simulated time. Frame counts include step zero and assume a
complete run with the supplied output interval.

| Example | Time step (s) | Steps | Duration (s) | Output interval (steps) | Frames |
| --- | ---: | ---: | ---: | ---: | ---: |
| [Water jet impact on a plate](#water-jet-impact-on-a-plate) | 0.0025 | 1,200 | 3 | 8 | 151 |
| [Opposing water jets](#opposing-water-jets) | 0.0025 | 1,200 | 3 | 8 | 151 |
| [Water impact on a square column](#water-impact-on-a-square-column) | 0.00002 | 150,000 | 3 | 2,500 | 61 |
| [L-shaped block settling](#l-shaped-block-settling) | 0.00001 | 400,000 | 4 | 5,000 | 81 |

The jets record every 0.02 s. The column and block examples record every
0.05 s. Each frame shows the latest available fluid sample. For the exact
sample times, match the frame's step to `step` in `results/sph-frame-times.csv`.
See **Read fluid and solid results** in the FunDEMSPH user manual.

## Water jet impact on a plate

A vertical jet strikes a fixed 200 × 200 × 30 mm plate. The outlet is
80 mm above the top surface of the plate at Z = 0. Use a side view to
inspect the first impact, then switch to **Top** to observe the radial
spread. To examine the vertical force on the plate, open
`results/sph-wall-reactions.csv` and plot `reaction_force_z_N` against
`dem_time_s`. The plate is the only coupled solid in this example.

## Opposing water jets

The outlets are at (−80, 0, 80) mm and (80, 0, 80) mm. The two jet axes
intersect at (0, 0, 20) mm. View the jets along the Y axis to see both
outlets, then along the X axis to examine the transverse spread. The blue
and orange colors distinguish the two sources. In **Results > Animation >
Particle Instances**, select **Left jet** or **Right jet** to inspect each
source separately.

### Inlet settings for both jet examples

Both examples use a 36 mm outlet radius, 10 mm particle spacing, 0.1 m/s
speed and zero gravity. Each outlet emits from 0 to 2.6 s. The remaining
0.4 s shows motion after shutdown. Each outlet supplies 37 particles per
layer and 26 complete layers, for a total of 962 particles. At a density
of 1,000 kg/m³, that gives 0.001 kg per particle and 0.962 kg per outlet.

**Particle count** includes particles waiting in the inlet. **Released mass (kg)**
counts only particles that have crossed the outlet. Clear **Show inlet particles**
to display just the released water.

## Water impact on a square column

Five fluid blocks contain 80,376 water particles. The tank and the
120 × 120 mm square column are fixed. Observe how the flow separates
around the column and rejoins downstream. Color the fluid by speed or
pressure to examine the flow near the column.

## L-shaped block settling

The **Hold for 1 s** constraint keeps the acrylic block stationary for
100,000 steps. The block then moves freely for 3 s. In **Results**, use
**Go to...** to compare the release at 1 s (frame 21) with the end of
the run at 4 s (frame 81). Track the block's position and orientation in
both frames. This example contains 538,240 water particles, the largest
fluid population of the four examples.
