GRModified uses a lot of the features and follows a similar design philosophy to [GRChombo](https://github.com/GRChombo/GRChombo/wiki). The key difference is that it includes the contributions to the Einstein Equations coming from certain modified gravity theories, in particular, the Four-Derivative Scalar-Tensor theory of gravity ($4\partial ST$). For this class of modified gravity the $3+1$ formulation used in GRChombo is not well-posed, hence the implementation of a modified puncture formalism.

## Current key features in the public code

* Modified puncture gauge - The equations are written in a formalism that differs from the standard BSSN or CCZ4 approach by adding extra functions $a(x)$ and $b(x)$ (depending on the coordinates), which modify the speed of propagation of the gauge modes and ensure well-posedness when adding the modified gravity contributions.

* Matrix inversion - For $4\partial ST$ (and other modified gravity theories) the additional terms that add up to the right hand side (rhs) of the $3+1$ variables include terms which depend (linearly) on the time derivative of those variables. Therefore, in order to solve the full non-linear equations one needs to express the rhs of those variables as a linear system. The function that computes the matrix on the lhs and solves the linear system is written in the class EsGB (using the library LAPACK) and is called in the class ModifiedCCZ4.

* Coupling and potential - The EsGB class is templated over the coupling to the modified gravity terms and the potential of the scalar field, which computes the following quantities:
    - dfdphi: the derivative of the coupling to the Gauss-Bonnet curvature $f(\phi)$ with respect to $\phi$.
    - df2dphi2: the second derivative of the coupling $f(\phi)$ with respect to $\phi$.
    - g2: the coupling to the square of the kinetic term of the scalar field $g_2$.
    - V_of_phi: the potential of the scalar field.
    - dVdphi: the derivative of the potential respect to $\phi$.

* Excision - In the puncture approach the excision of the region inside the apparent horizon is not needed (in contrast to Generalised Harmonic Coordinates). However, the equations can be changed in this region without affecting the rest of the spacetime. Therefore, in order to avoid possible issues near the singularity with the extra terms coming from modified gravity we slightly modify the coupling $f(\phi)$ so that it vanishes in the singularity and then smoothly transitions to its value before reaching the apparent horizon. This has been implemented in two ways,
    - with the radial coordinate $r$ that measures the distance to the black hole: $f(\phi)\to\frac{f(\phi)}{1+e^{-\tau(r-r_0)}}$, or
    - With the conformal factor $\chi$: $f(\phi)\to\frac{f(\phi)}{1+e^{-\tau(\chi-\chi_0)}}$,

where $\tau$, $r_0$ and $\chi_0$ have to be chosen so that the function is smooth enough and this only affect the region inside the apparent horizon.


## Forthcoming features

The following are things for which we know code exists in some form with some member(s) of the collaboration. Our goal is always to add code to the public repository after a reasonable period of testing (usually after a research article using the code has been accepted for publication). However, there is sometimes a lag in this happening since we have higher standards for public code that often necessitate a rewrite of even working and well-tested code. If you plan to develop one of these features we suggest you [Contact us](https://github.com/GRChombo/GRChombo/wiki/Contact-us) to see if we already have code that we can share with you (at your own risk!).

* EsGB initial conditions - The CTTK approach has been adapted for EsGB. (GRChombo responsible members: S Brady/K Clough)

* Cubic Horndeski gravity - The equations for cubic Horndeski gravity have been implemented and should be added to GRModified. (GRChombo responsible members: T França/P Figueras)

* High dimensional Gauss-Bonnet gravity - The equations for Einstein-Gauss-Bonnet theory in 4+1 dimensions have been implemented as in GRModified using the Cartoon formalism. (GRChombo responsible members: S Yao/P Figueras)
