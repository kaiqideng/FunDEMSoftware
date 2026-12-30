# Numerical validation

FunDEM and FunDEMSPH use [FunDEMGamma](https://github.com/kaiqideng/FunDEMGamma) for simulation. The [validation directory](https://github.com/kaiqideng/FunDEMGamma/tree/main/validation) contains the models, parameters and reproduction instructions. Match the solver version, time step and execution mode when comparing results.

| Benchmark | Reference quantities and scope |
| --- | --- |
| [Bonded cantilever](https://github.com/kaiqideng/FunDEMGamma/tree/main/validation/bondCantilever) | Final transverse tip displacement of a bonded beam compared with the static Euler–Bernoulli solution |
| [LAMMPS and PFC comparisons](https://github.com/kaiqideng/FunDEMGamma/tree/main/validation/externalComparison) | Particle motion and contact response against published LAMMPS data, plus restitution against the analytical PFC curve |
| [Circular jets](https://github.com/kaiqideng/FunDEMGamma/tree/main/validation/sphJet) | Emission times, free-flight trajectories, wall reaction and agreement between continuous and restarted calculations |
| [Surface tension](https://github.com/kaiqideng/FunDEMGamma/tree/main/validation/sphSurfaceTension) | Droplet pressure difference and oscillation period. The finite liquid column provides a qualitative comparison of capillary breakup. |

The [solver revision used by these Windows packages](https://github.com/kaiqideng/FunDEMGamma/commit/5868a374d366aff37c7f71b1b6b8377dbaa1289d)
identifies the code behind FunDEM 2.0.1 and FunDEMSPH 0.1.0. The case
links above point to the current reproduction instructions. The
[comparison guide](https://github.com/kaiqideng/FunDEMGamma/tree/main/validation/externalComparison)
includes the reference data. Reproducing these comparisons does not require a local installation of LAMMPS or PFC.

The [Breaking into 2027 demonstration](../README.md#breaking-into-2027) illustrates fracture and granular segregation. The quantitative benchmarks above address individual model responses. They do not establish the accuracy of a separate application model.
