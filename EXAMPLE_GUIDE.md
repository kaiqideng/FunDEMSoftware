# FunDEM 2.0.1 example guide

[Run Sphere rebound](#run-sphere-rebound) ·
[Small-scale projects](#small-scale-examples) ·
[Medium-scale projects](#medium-scale-examples) ·
[Large-scale projects](#large-scale-examples)

FunDEM includes 14 examples. Start with **Sphere rebound** for a first run,
**Interlocked chain** for irregular shapes, or **Brazil nut segregation**
for a mix of particle sizes. The durations in this guide refer to simulated
time. Actual run times depend on the model and your hardware.

Choose **File > Built-in Examples** and select a project. The first time
you do this, FunDEM creates a working copy in `Built-in/<example name>/`
under the default project directory, initially `Documents/FunDEM Projects`.
Choosing the same example again reopens your saved copy and its results.
Use **File > Save Project As...** to try different settings without copying
the recording. Each project stores its recording in `results/` and saves
manual exports in `exports/` by default.

The values below describe the supplied models. **Edit > Preferences...**
can override the compute mode, device and CPU thread count when the
working copy is first created.

## Run Sphere rebound

1. Choose **File > Built-in Examples > Small-scale Examples > Sphere rebound**.
   In **Simulation Plan > Run Preparation**, check **Compute mode**. The model
   defaults to one CPU thread. Keep **Time step (s)** at 0.0001.
2. Choose **Add to Queue**, then **Run** if the queue is idle.
3. After **Drop** finishes, **Results** opens the **Kinetic energy** plot.
   Select **Animation** for playback.
4. To plot height, click **+** beside **Plot** and choose **Time history**.
   Set **Data source** to **Particle Instances** and choose **Add**.
5. Expand the new plot and click **+** beside **Curves**. Select **Sphere**
   under **Objects**, **Position** under **Quantity**, **Z** under **Component**
   and **Mean** under **Reduction**. Choose **Add**.

The sphere starts from rest with its center 0.500 m above the floor.
It reaches the floor at about 0.32 s and rebounds to nearly its starting
height at about 0.64 s. The linear contact spring allows the sphere to
overlap the floor briefly during impact.

The height curve uses the 41 recorded frames, one every 0.05 s including
step zero. The actual impact and peak can fall between frames. This example
also records kinetic energy at every integration step, for 20,001 samples
including step zero. Use that plot to see the short impact in more detail.

| Setting | Value |
| --- | ---: |
| Sphere radius | 0.005 m |
| Sphere density | 2,500 kg/m³ |
| Gravity along Z | −9.81 m/s² |
| Linear normal contact stiffness | 258.385639 N/m |
| Coefficient of restitution | 1 |
| Contact damping and friction | 0 |
| Integration step | 0.0001 s |
| Duration | 20,000 steps (2 s) |
| Replay output interval | 500 steps (0.05 s) |
| Kinetic energy interval | 1 step (0.0001 s) |

## Small-scale examples

Open these five projects from **File > Built-in Examples > Small-scale Examples**.
Review **Simulation Plan > Run Preparation**. Choose **Add to Queue**,
then **Run** when the queue is idle.

| Example | Duration | Time step (s) | Output interval (steps) |
| --- | ---: | ---: | ---: |
| Sphere rebound | 2 s | 0.0001 | 500 |
| [Gömböc self-righting](#gömböc-self-righting) | 60 s | 0.0001 | 500 |
| [Interlocked chain](#interlocked-chain) | 3 s | 0.00002 | 2,500 |
| [Blocks on three inclines](#blocks-on-three-inclines) | 1.5 s | 0.00005 | 200 |
| [Newton's cradle](#newtons-cradle) | 3 s | 0.00001 | 1,000 |

### Gömböc self-righting

Watch the body rock toward its stable orientation. The level-set
**Ceramic/Wall** pair uses a restitution coefficient of 0.6
to determine contact damping. The body starts at orientation
`(125°, 65°, 0°)` with its center at `(0, 0, 0.0648492465166) m` and zero
linear and angular velocities. The lowest surface node touches the floor.

| Setting | Value |
| --- | ---: |
| Normal stiffness per unit area | 2.56 × 10¹⁰ N/m³ |
| Tangential stiffness per unit area | 1.28 × 10¹⁰ N/m³ |
| Tangential friction coefficient | 0.6 |
| Restitution coefficient | 0.6 |
| Integration step | 0.0001 s |
| Duration | 600,000 steps (60 s) |
| Output interval | 500 steps (0.05 s) |

The example adapts the stiffnesses from the
[MercuryDPM Gömböc reference](https://bitbucket.org/mercurydpm/mercurydpm/src/02e8468643b2700c75f4048a0d649faa9c22df7e/Drivers/Clump/Gomboc/Gomboc.cpp#lines-127:142).
FunDEM specifies Level-set stiffness per unit area. The active contact
area changes as the body rocks, so matching the reference trajectory
requires a separate comparison.

### Interlocked chain

Two fixed end links support nine moving Level-set links in alternating
orientations. Inspect the middle link's Z position as the chain settles
with Global damping of 0.01 on the moving links.

### Blocks on three inclines

Three identical level-set blocks start at rest, each 0.12 m from the high
end of its ramp, measured along the slope. The blue, green and orange
blocks share the same geometry and material. Only the slope angle differs.

The tangential friction coefficient of 0.30 gives an ideal Coulomb threshold
of about 16.7°. The 12° block should stay near its starting point. The
18° block should slide more slowly than the 20° block. In **Results**,
compare each slider's displacement from its own starting position.
The initial world positions differ because each ramp has a different tilt.

### Newton's cradle

Five equal steel spheres have a 12.5 mm radius and hang from fixed pivots.
The 300 mm suspension Bonds carry axial force with stiffness 10,000 N/m.
The left sphere starts at rest 15° away from vertical. In **Results**,
show the suspension bonds under **Animation > Bonds**. Compare the X
velocities of the leftmost and rightmost spheres to see how the motion
transfers at impact. An ideal pendulum of this length has a period of
about 1.10 s.

## Medium-scale examples

Open these five cases from **File > Built-in Examples > Medium-scale Examples**.
Check **Compute mode** in **Simulation Plan > Run Preparation**. The
supplied models use **GPU** on device 0. Choose **CPU** if a compatible GPU
is unavailable. All five cases record a frame every 0.05 s. Choose 20 fps
and 1× speed in **Export > Animation (MP4)...** for real-time playback.

| Example | Duration | Time step | Steps per frame | Frames including step zero |
| --- | ---: | ---: | ---: | ---: |
| [Dry granular column collapse](#dry-granular-column-collapse) | 3 s | 20 µs | 2,500 | 61 |
| [Sphere–cylinder drum mixing](#spherecylinder-drum-mixing) | 30 s | 10 µs | 5,000 | 601 |
| [Steel–wood drum segregation](#steelwood-drum-segregation) | 18 s | 25 µs | 2,000 | 361 |
| [Elastic sheet twisting (720°)](#elastic-sheet-twisting) | 9 s | 10 µs | 5,000 | 181 |
| [Brazil nut segregation](#brazil-nut-segregation) | 8 s | 10 µs | 5,000 | 161 |

### Dry granular column collapse

The model uses 29,335 mobile glass spheres of
5 mm diameter, fixed rough-bed spheres and an upward-moving gate.
The bed settles for 1 s. The gate then rises and the column collapses
over the next 2 s. To compare runout with the experiment, measure time
from the start of gate motion and track the front 5 mm above the
rough bed. [Sarlin et al., 2021](https://doi.org/10.1103/PhysRevE.104.064904)

### Sphere–cylinder drum mixing

The model combines 11,000 spheres and 11,000 level-set cylinders.
Each cylinder has an aspect ratio of 1 and 642 surface nodes. The 700 mm drum
rotates at 45 rpm for 30 s. For comparison with Figure 9, use a 36 mm
sampling grid and the count-weighted Lacey index described in the paper.
[Jiang et al., 2023](https://doi.org/10.1016/j.powtec.2023.118653)

### Steel–wood drum segregation

The loading and rotation stages follow
[Maione et al., Test A](https://doi.org/10.1016/j.powtec.2016.10.073).
The closed drum has a 120 mm bore and a 135 mm internal length.
The drum stays fixed while 520 wood pellets settle for 1 s. At 1 s the
project adds 1,516 steel spheres above the wood and allows another 1 s
for settling. Both durations are modeling choices.
The wood pellets are 6 mm in diameter and 12 mm long. Each uses one
Level-set geometry in place of the paper's three-sphere model. The steel
spheres are 5.4 mm in diameter. The wood pellets have a total mass of about
0.2 kg and the steel spheres a total mass of about 1 kg.
At 2 s the drum starts rotating at 30 rpm for 16 s (eight turns).
The time step is 25 µs. The example records 20 frames per simulated
second and uses eight threads in CPU mode.
Project times 2, 3, 4 and 18 s correspond to 0, 1, 2 and 16 s of rotation.
Compare the bottom and end views at those times and the final top view with
[Figures 2.22–2.23](https://docnum.univ-lorraine.fr/public/DDOC_T_2017_0088_MAIONE.pdf#page=115).
Look for wood near both ends and steel near the center. The initial
positions and Level-set contact stiffnesses are model approximations.

### Elastic sheet twisting

Choose **Elastic sheet twisting (720°)** to see a sheet fold against
itself. The sheet consists of 371 × 186 spheres, each 2 mm in diameter,
arranged on a square lattice between two rigid level-set rods. The left
rod stays fixed. The right rod moves in three stages.

| Event | Time (s) | Motion of the right rod |
| --- | ---: | --- |
| Pre-stretch 10% | 0–0.5 | Move 74 mm along X |
| Twist 720 deg | 0.5–8.5 | Rotate twice about X at 90°/s |
| Hold both rods | 8.5–9 | Stay fixed |

Run through **Hold both rods** to complete all 900,000 steps at 10 µs per
step. The 5,000-step interval gives 181 frames including step zero.
In **Results**, look along the X axis. Pause at 2.5, 4.5, 6.5 and 8.5 s
for 180°, 360°, 540° and 720°. Step through the frames near 5.2 s to
see the stacked layers bend into a second fold. Allow several gigabytes of
disk space for a full recording.

### Brazil nut segregation

Queue **Brazil nut segregation** and run through **Shake**. The first
three Events add the lower bed, the nut and the upper bed. At 1.2 s the box
starts vibrating vertically at 20 Hz with a 4 mm displacement amplitude.
The run ends at 8 s. The 10 µs time step and 5,000-step output interval
give 161 frames including step zero.

In **Results**, plot the Z position of **Nut** and the mean Z position
of **Upper bed**. The recording samples the same phase of each vibration
cycle. To resolve the box motion within a cycle, reduce the output interval
before running.

## Large-scale examples

Choose **File > Built-in Examples > Large-scale Examples**. Save the working
copy on a drive with space for the recording. All four projects default to **GPU** on device 0.
Check the device in **Simulation Plan > Run Preparation**. A saved execution
preference can override the default. A CPU-only build uses **CPU**. Choose **Add to Queue** and **Run**.
Use **Pause** for a temporary stop after a complete step.
The first recorded frame is at step zero. The next scheduled frame appears
after the interval below.

| Project | Moving particles | Duration | Time step | Steps per frame | Frames including step zero |
| --- | ---: | ---: | ---: | ---: | ---: |
| Silo discharge | 300,000 | 2 s | 4 µs | 12,500 | 41 |
| Irregular sand packing | 100,000 | 3 s | 100 µs | 500 | 61 |
| Rock avalanche | 50,000 | 4 s | 25 µs | 2,000 | 81 |
| Pellet percolation in a coke bed | 67,405 | 11 s | 10 µs | 5,000 | 221 |

Particle counts exclude walls and actuators. Each project records 20 frames
per simulated second. Contact counts and memory use can rise significantly
as particles settle. In Results, adjust wall opacity to see the interior.

### Silo discharge

Six colored layers of 50,000 spheres settle for 0.25 s. The slide gate
opens over 0.05 s. Watch which layers reach the receiving bin first over
the next 1.7 s. The adapted benchmark uses a 125 mm barrel diameter and
200 mm overall silo height, half the corresponding dimensions in
[Berger, Section 11.2, Table 11.3](https://rbberger.github.io/assets/files/phd_dissertation.pdf#page=156).
The outlet remains 40 mm across and the grains are 1.4 mm in diameter.
The population and integration step differ from the original benchmark.

### Irregular sand packing

One grain geometry supplies 200 surface nodes per particle. The model
uses a reconstructed initial packing and the sand geometry from the
[GeoTaichi granular assembly example](https://github.com/Yihao-Shi/GeoTaichi/tree/6cae5a6998c4f0be9f59b5615bf2e26857df824f/examples/dem/LevelSet/GranularAssemble/test2).
The six wall planes enclose a 15 × 7.5 × 30 m volume. Plot mean vertical
position and kinetic energy over the settling interval. The imported
grains and wall fields are included with the project.

### Rock avalanche

Ten bands of 5,000 irregular particles descend a 45° chute onto a 6.5 m
horizontal bed. Each band has its own shape and initial color. Each particle
has 200 surface nodes. Follow the bands' order at the slope transition and the final spread along X. This
idealized channel illustrates gravity-driven motion on a change of slope.

### Pellet percolation in a coke bed

First settle 1,111 irregular coke particles in nine shapes for 0.5 s.
The second Event adds 66,294 spherical pellets, 3 mm in diameter, and
allows another 0.5 s of settling. The bottom plate and end wall then
move 200 mm over 10 s. Follow the pellets near the moving wall. The
20 mm/s speed accelerates this demonstration relative to the 1, 2 and
4 mm/s cases in [Yu and Saxén (2012)](https://doi.org/10.2355/isijinternational.52.788).
The full sequence takes 1,100,000 steps. Allow for a long calculation even on a GPU.
