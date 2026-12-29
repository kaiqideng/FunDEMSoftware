# FunDEMSPH example guide

## Run an example

1. Choose **File > Built-in Examples** and select a project. For a short
   first run, try **Water jet impact on a plate** or **Opposing water jets**.
2. In **Simulation Plan > Run Preparation > Execution**, set **Compute mode**
   to **CPU** or **GPU**. For GPU execution, select a compatible NVIDIA
   device. Keep the supplied time step, output interval and boundary settings.
3. Choose **Add to Queue**, then **Run**. Open **Results > Animation** to
   inspect the recording.

Each example has its own folder under `Built-in/` in the default project
directory, initially `Documents/FunDEM Projects`. Choose **File > Open Project...**
to reopen the saved project and its results. **Save Project As...** creates
a separate copy without the recording.

## Simulation settings

The following frame counts include step zero and assume a complete run
with the supplied output interval.

| Example | Time step (s) | Steps | Duration (s) | Output interval (steps) | Frames |
| --- | ---: | ---: | ---: | ---: | ---: |
| [Water impact on a square column](#water-impact-on-a-square-column) | 0.00002 | 150,000 | 3 | 2,500 | 61 |
| [L-shaped block settling](#l-shaped-block-settling) | 0.00001 | 400,000 | 4 | 5,000 | 81 |
| [Water jet impact on a plate](#water-jet-impact-on-a-plate) | 0.0025 | 1,200 | 3 | 8 | 151 |
| [Opposing water jets](#opposing-water-jets) | 0.0025 | 1,200 | 3 | 8 | 151 |

The jet examples record every 0.02 s. The column and block examples record
every 0.05 s. See [the user manual](USER_MANUAL.md#coupled-sphdem) for
the difference between the frame time and the fluid sample time.

## Water jet impact on a plate

A vertical jet strikes a fixed 200 × 200 × 30 mm plate. The outlet is
80 mm above the top surface of the plate at Z = 0. Use a side view to
inspect the first impact, then switch to **Top** to observe the radial
spread. The file `results/sph-wall-reactions.csv` records the force and
torque on **Plate**.

## Opposing water jets

The outlets are at (−80, 0, 80) mm and (80, 0, 80) mm. The two jet axes
intersect at (0, 0, 20) mm. View the jets along the Y axis to see both
outlets, then along the X axis to examine the transverse spread. The blue
and orange colors distinguish the two sources. Select **Left jet** or
**Right jet** in **Results** to inspect each source separately.

### Inlet settings for both jet examples

Both examples use a 36 mm outlet radius, 10 mm particle spacing, 0.1 m/s
speed and zero gravity. Each outlet emits from 0 to 2.6 s. The remaining
0.4 s shows motion after shutdown. At the supplied settings, each outlet
has 37 particles per layer, 26 complete layers and 962 particles in total.
The 1,000 kg/m³ density gives 0.001 kg per particle and 0.962 kg per
outlet. Inlet particles count toward the total before they cross the
outlet. **Released mass (kg)** counts only the particles that have crossed.

## Water impact on a square column

Five fluid blocks contain 80,376 water particles. The tank and the
120 × 120 mm square column are fixed. Observe how the flow separates
around the column and rejoins downstream. Color the fluid by speed or
pressure to examine the flow near the column.

## L-shaped block settling

The block remains stationary for 100,000 steps (1 s), then moves freely
for 3 s. Compare its position and orientation immediately before release
and during settling. This example contains 538,240 water particles, the
largest fluid population of the four examples.
