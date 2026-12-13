# FunDEM 2.0 Examples

Open **File → Open Project → Examples → Sphere rebound** to try a complete
run with one sphere and one fixed floor. Each opening creates an independent,
editable copy. Use **File → Save Project As...** to keep the copy in a folder
you choose.

## Run Sphere rebound

1. In **Simulation → Run Preparation**, keep **CPU** with one thread or choose
   your preferred execution mode. Set the output directory if needed.
2. Select **Submit** on the **Drop** Event, then select **Run**. Run
   Preparation locks when execution starts.
3. In **Results**, play the animation. To plot the bounce, choose
   **Plot + → Time history**, select **Particle Instances** as the data source,
   and add the Plot.
4. Use **Curves +** under the new Plot. Select **Sphere** under **Objects**,
   **Position (m)** as the quantity, and **Z** as the component. Keep **Mean**
   for the single sphere and select **Add**.

The sphere starts from rest with its center at 0.500 m above a horizontal
floor at z = 0. It reaches the floor at about 0.32 s and rebounds to a
center height near 0.50 m at about 0.64 s. The reference CPU run records
0.49996 m at 0.640 s. The tutorial's soft linear contact spring allows visible
overlap with the floor during impact. The calculation runs for 3 s.

| Setting | Value |
| --- | ---: |
| Sphere radius | 0.005 m |
| Sphere density | 2,500 kg/m³ |
| Gravity along Z | −9.81 m/s² |
| Linear normal contact stiffness | 258.385639 N/m |
| Coefficient of restitution | 1 |
| Contact damping and friction | 0 |
| Integration step | 0.0001 s |
| Duration | 30,000 steps (3 s) |
| Output interval | 50 steps (0.005 s) |

## Other examples

The same **Run Preparation → Submit → Run** sequence applies to the
other built-in projects. For multi-Event projects, submit through the Event
you want to reach. The project-wide **Output interval (steps)** sets the
shared recording cadence across all Events. After Step 0, frames are
saved at positive cumulative step multiples of the interval. GPU and Hybrid require a
CUDA-enabled build and a compatible device.

| Example | Main feature |
| --- | --- |
| [Gömböc self-righting](#gömböc-self-righting) | A single level-set body settles under gravity |
| Interlocked chain | Contact between interlocking Level-set links with Global damping of 0.01 on the mobile links |
| [Cloth twist between two rods](#cloth-twist-between-two-rods) | A bonded sheet twists as one rod rotates |
| Brazil nut segregation | Particle segregation |
| Superellipsoid mixing drum | Mixing of nonspherical particles |
| [Uniaxial compression](#uniaxial-compression) | Bonded cylinder loaded between rigid platens |
| [Three-point bending](#three-point-bending) | Notched bonded beam on two support rollers |

## Cloth twist between two rods

A sheet of 41,600 bonded spheres is attached to two level-set rods. The
**Twist 2.01 turns** Event holds the left rod fixed and rotates the right
rod over 0.5 s. **Hold both rods** fixes the rods in their final poses
for another 2.5 s while the sheet responds. Submit both Events to run
the full 3 s. The time step is 50 µs and the project records a frame
every 500 steps (0.025 s), for 121 frames including step zero.

This project selects GPU execution. On a CPU-only build, select CPU in
**Run Preparation**. Use **Results** to inspect the sheet and its Bonds.

## Uniaxial compression

The built-in **Sphere Packings → Compacted specimen** generator creates a
24 mm diameter by 40 mm tall cylinder from spheres with radii of 1.75–2.25 mm.
The bottom platen is fixed. The top platen moves down at 1 mm/s for 3 s.
Both platens are individual rigid Level-set particles. The specimen uses
beam Bonds with fracture and stiffness softening enabled.

In **Results**, add a **Uniaxial compression** plot and a curve. Select
**Specimen**, **Upper platen**, and **Lower platen**. Set the loading axis
to Z, the initial height to 0.040 m, the nominal cross-sectional area to
0.000452389 m², and the time range to 0–3 s. Use the average of the two
platen reactions to plot nominal compressive stress against strain.

## Three-point bending

The same generator creates an 80 × 18 × 22 mm beam with a 5 mm wide ×
5.5 mm deep notch through the width at midspan. Two fixed support rollers
are spaced 60 mm apart. The loading roller moves down at 0.7 mm/s for
3 s. The Bond generator skips connections through the notch.

In **Results**, add a **Three-point bending** plot and a curve. Select
**Specimen**, **Loading roller**, **Left support**, and **Right support**.
Set the loading axis to Z and the time range to 0–3 s. The curve shows
the loading roller reaction against its travel relative to the supports.

Both tests use a 25 µs time step and save every 20 ms. Their material
parameters are intended for demonstration.

## Gömböc self-righting

The Level-set **Ceramic/Wall** Contact Material Pair governs the Gömböc
and floor. It transfers the MercuryDPM driver's linear contact parameters
to FunDEMGamma's level-set law. Its mesh, initial pose and `1 × 10⁻⁴ s` time step
are preserved. In the reference run, the first contact occurred at step 740
(0.074 s). One surface node was active, with area
`A_ref = 3.8971149895 × 10⁻⁵ m²`.

| Parameter | MercuryDPM | FunDEMGamma example |
| --- | ---: | ---: |
| Normal stiffness | 1.0 × 10⁶ N/m | 2.56 × 10¹⁰ N/m³ |
| Sliding stiffness | 5.0 × 10⁵ N/m | 1.28 × 10¹⁰ N/m³ |
| Normal dashpot | 30 N·s/m | 30 N·s/m |
| Sliding dashpot | 0 N·s/m | 30 N·s/m |
| Sliding friction coefficient | 0.6 | 0.6 |

The level-set stiffnesses approximate the source stiffnesses divided by
`A_ref`. The Ceramic/Wall pair stores a restitution coefficient of 0.6
and uses the two specified dashpot coefficients. The area conversion
uses the reference contact. The active-node area can change in later steps. Full-trajectory
agreement with MercuryDPM remains unverified.
[MercuryDPM Gömböc driver](https://bitbucket.org/mercurydpm/mercurydpm/src/02e8468643b2700c75f4048a0d649faa9c22df7e/Drivers/Clump/Gomboc/Gomboc.cpp#lines-127:142).
