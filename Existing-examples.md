# Binary BH example

This is an example in which a binary black hole evolves in $4\partial ST$, either scalarising initially for the Type I coupling or after the merger for the Type II couplings (if the coupling is strong enough and with a negative sign). See [this work](https://inspirehep.net/literature/2144158) and [this other work](https://inspirehep.net/literature/2672311) for examples of how it can be used.

# <math>4&part;ST</math> Kerr BH example

This is an example for the evolution of a single spinning black hole in $4\partial ST$, which also scalarises initially for the Type I coupling or depending on the value of the coupling and the spin for Type II couplings. See [this work](https://inspirehep.net/literature/2672311) and [this other work](https://inspirehep.net/literature/2676634) for examples of how it can be used.

For this example we include a reference test result for the value of the normalised $L^2$ norm of the Hamiltonian $\mathcal{H}$ and momentum $\mathcal{M}=\sqrt{{\mathcal{M}}_i {\mathcal{M}}^i}$ constraints and the scalar field density $\rho^{SF}$ across all the grid for a black hole with spin parameter $a=0.8M$ and an exponential quadratic coupling of the type $\lambda(\phi)=\frac{\lambda^{GB}}{2\sigma}(1-e^{-\sigma\phi^2})$.

<p float="left">
<img src="https://github.com/GRTLCollaboration/GRFolres/assets/61778116/509f7d76-5dac-46d8-a454-7f341002f6e2" width=45% height=45%>
<img src="https://github.com/GRTLCollaboration/GRFolres/assets/61778116/fd213331-1eea-490a-a7e0-0cc2854c0121" width=45% height=45%>
</p>

These results can be read from the `diagnostic_norms.dat` file, which is obtained by running the [params.txt](https://github.com/GRTLCollaboration/GRFolres/tree/main/Examples/KerrBH4dST/params.txt) file, which takes around 4 hours with 640 cores.

# TestField <math>4&part;ST</math> Binary BH example

This is an example for the evolution of a black hole binary in the test-field limit of the $4\partial ST$ theory, where the dynamics of gravity sector is governed by Einstein equation of GR, and provides a background for the scalar field, which evolves with the full equation in $4\partial ST$ theory. This setup was used in [this work](https://inspirehep.net/literature/2617416).

# Cubic Horndeski Binary BH example

This is an example for the evolution of a black hole binary in cubic Horndeski gravity. See [this work](https://inspirehep.net/literature/1998998) for examples of how it can be used.