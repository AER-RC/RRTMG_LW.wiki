Key differences between RRTMG_LW and RRTM_LW are:

* RRTMG_LW uses reduced set of *g*-intervals (140) for integration over absorption in each band relative to full set of *g*-intervals used in RRTM_LW (256).
* RRTMG_LW includes McICA (Monte-Carlo Independant Column Approximation) capability to represent sub-grid cloud variability with random, maximum-random and maximum options for cloud overlap; References: Barker et al. (2003), Pincus et al., *JGR*, (2003); RRTM_LW does not have McICA, but it does include representations for random and maximum-random cloud overlap.
* RRTMG_LW performs radiative transfer only for a single (diffusivity) angle (angle = 53 deg; secant angle = 1.66) and varies this angle to improve accuracy in profiles with high water; RRTM_LW can use multiple angles for radiative transfer
* RRTMG_LW coding has been reformatted to use many `FORTRAN90` features.
* RRTMG_LW includes aerosol absorption capability.
* RRTMG_LW can be used as a callable subroutine and adapted for use within global or regional models.
* RRTMG_LW can optionally read the required input data either from a netCDF file or from the original RRTM_LW source data statements.
* RRTMG_LW can provide the change in upward flux with respect to surface temperature, dF/dT, by layer for total sky and clear sky.