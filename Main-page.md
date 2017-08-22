List of differences between native QE and SIRIUS implementations:
 - SIRIUS is using spline interpolation and integration everywhere; QE is using Simpson's integration and some sort of cubic interpolation for radial integrals (see, for example, lines 138-150 in qvan2.f90)
 - for real functions such as density and magnetization SIRIUS is always storing half of the plane-wave coefficients (due to the symmetry rho(G) = rho^{*}(-G)); QE does this trick only for Gamma-point calculation 
