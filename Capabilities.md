GRModified uses a lot of the features and follows a similar design philosophy to [GRChombo](https://github.com/GRChombo/GRChombo/wiki). The key difference is that it includes the contributions to the Einstein Equations coming from certain modified gravity theories, in particular, the Four-Derivative Scalar-Tensor theory of gravity ($4\partial ST$). For this class of modified gravity the $3+1$ formulation used in GRChombo is not well-posed, hence the implementation of a modified puncture formalism.

## Current key features in the public code

* Modified puncture gauge - The code calculates the evolution for the matter variables only, assuming a specific background metric. The evolution is templated over a matter class and a background, so that either can easily be swapped in. The metric values and their derivatives are calculated exactly at each point from their analytic form, whereas the matter fields are evolved using a 4th order Runge-Kutta time integration and their spatial derivatives are calculated with the same finite difference stencils used in GRChombo. The matter evolution equations are written using in the ADM formalism (there is no need for the BSSN decomposition in the case in which the metric is not evolving).

* Coupling and potential - GRChomboFixedBackground adopts all the boundary conditions available in the GRChombo:
    - periodic boundary conditions,
    - non periodic boundary conditions that allow outgoing waves (Sommerfeld)
    - holding the boundary values constant (static)
    - extrapolation at linear and zeroth order
    - enforcement of reflective symmetries (e.g., because the domain is symmetric in x -> -x).


## Forthcoming features

The following are things for which we know code exists in some form with some member(s) of the collaboration. Our goal is always to add code to the public repository after a reasonable period of testing (usually after a research article using the code has been accepted for publication). However, there is sometimes a lag in this happening since we have higher standards for public code that often necessitate a rewrite of even working and well-tested code. If you plan to develop one of these features we suggest you [Contact us](https://github.com/GRChombo/GRChombo/wiki/Contact-us) to see if we already have code that we can share with you (at your own risk!).

* EsGB initial conditions - The matter class for a massive vector field has been implemented in GRChomboFixedBackground. (GRChombo responsible members: S Brady/K Clough)

* Cubic Horndeski gravity - The matter class for a massive vector field has been implemented in GRChomboFixedBackground. (GRChombo responsible members: T França/P Figueras)

* High dimensional Gauss-Bonnet gravity - It should be straightforward to implement the FLRW metric with expansion driven by the average value of the energy density and pressure over the grid. This is not implemented yet but exists in our imagination :-) (GRChombo responsible members: S Yao/P Figueras)
