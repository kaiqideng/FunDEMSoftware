# FunDEMSPH examples

Open **File > Built-in Examples** and choose a project.
Each example uses `Built-in/<example name>/` directly under **Default project
directory**. The initial location is `Documents/FunDEM Projects`.
Each example records to `results/` inside its project folder when the run
starts. Open the saved project to inspect its frames or continue from a
matching checkpoint. Use **Save Project As** for an independent copy.
Manual exports default to the sibling `exports/` directory.

In **Simulation Plan > Run Preparation**, keep **CPU** or choose **GPU** and
select a compatible NVIDIA device. The Windows x64 release includes both
modes. For a first run, keep the supplied time step, output interval and
boundary settings.

Choose **Add to Queue**, then **Run**. Open **Results > Animation** to
inspect the recording.

| Example | What to look for | Run length | Output spacing |
| --- | --- | ---: | ---: |
| Water impact on a square column | Wave front splitting around the column | 3 s | 0.05 s |
| L-shaped block settling | Release at 1 s, followed by 3 s of free motion | 4 s | 0.05 s |
| Water jet impact on a plate | A circular stream striking a fixed surface | 3 s | 0.02 s |
| Opposing water jets | Two oblique streams meeting in free space | 3 s | 0.02 s |

## Water jet impact on a plate

A vertical stream starts 80 mm above a rigid plate. Look from the side to
see the first impact, then use the top view to inspect radial spreading.
The plate is 200 × 200 × 30 mm with its top at Z = 0. The fluid boundary
is the fixed Level-set instance **Plate**. The run's
`results/sph-wall-reactions.csv` contains its force and torque history.

## Opposing water jets

Two jets start at X = −80 mm and +80 mm with Y = 0 and Z = 80 mm.
Both point down toward the center. Their axes intersect at (0, 0, 20 mm).
The blue and orange streams identify the two sources. Look
along Y to see both outlets and along X to see the transverse spread.
Select **Left jet** or **Right jet** in Results to inspect it independently.

## Jet supply and timing

Both examples use a 36 mm outlet radius, 10 mm particle spacing, 0.1 m/s
speed and zero gravity. Each outlet emits from 0 to 2.6 s. The remaining
0.4 s shows motion after shutdown. At the supplied settings, each outlet
has 37 particles per layer, 26 complete layers and 962 particles in total.
The 1,000 kg/m³ density gives 0.001 kg per particle and 0.962 kg per
outlet. Inlet particles count toward the total before they cross the
outlet. **Released mass (kg)** counts only the particles that have crossed.

The time step is 0.0025 s. The 1,200 integration steps and output interval
of 8 steps schedule 151 frames at 0.02 s intervals, including step zero.
Both cases are small demonstrations of the inlet and recording controls.

## Water impact on a square column

Five Fluid Blocks contain 80,376 water particles. The tank and column are
fixed fluid boundaries. The column is 120 mm square. Watch the wave split,
then meet downstream. Color the fluid by speed or pressure to examine the
flow near the column.

## L-shaped block settling

The block is held at rest for the first 100,000 steps. With a 0.00001 s
step, that places release at 1 s. Compare its position and orientation before
and after release. The 538,240-particle water volume makes this the largest
of the four examples.
