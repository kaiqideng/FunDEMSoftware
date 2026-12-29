# Numerical validation

FunDEM and FunDEMSPH use [FunDEMGamma](https://github.com/kaiqideng/FunDEMGamma) for simulation. The [validation directory](https://github.com/kaiqideng/FunDEMGamma/tree/main/validation) contains the models, parameters and reproduction instructions. Match the solver version, time step and execution mode when comparing results.

| Case | Quantities to compare |
| --- | --- |
| [Bonded cantilever](https://github.com/kaiqideng/FunDEMGamma/tree/main/validation/bondCantilever) | Free-end displacement of a bonded beam under a transverse load |
| [LAMMPS and PFC comparisons](https://github.com/kaiqideng/FunDEMGamma/tree/main/validation/externalComparison) | Particle motion and contact response against published LAMMPS data, plus restitution against the analytical PFC curve |
| [Circular jets](https://github.com/kaiqideng/FunDEMGamma/tree/main/validation/sphJet) | Emission times, free flight, wall reaction and restart behavior |
| [Surface tension](https://github.com/kaiqideng/FunDEMGamma/tree/main/validation/sphSurfaceTension) | Droplet pressure, oscillation and jet breakup |

The [solver revision used by these Windows packages](https://github.com/kaiqideng/FunDEMGamma/commit/e11e9d86ea7bda9cf4db3e8fe267a04b829240a3)
identifies the code behind FunDEM 2.0.1 and FunDEMSPH 0.1.0. The case
links above point to the current reproduction instructions. The
[comparison guide](https://github.com/kaiqideng/FunDEMGamma/tree/main/validation/externalComparison)
includes the reference data. You can run it without installing LAMMPS or PFC.

The [Breaking into 2027 demonstration](../README.md#breaking-into-2027) illustrates fracture and granular segregation. Use the cases above for quantitative comparisons.
