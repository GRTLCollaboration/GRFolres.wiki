Although many of the parameters in the params.txt file are self explanatory and commented, this page aims to provide a description of the key parameters for GRChomboFixedBackground.

The GRChombo parameter guide can be found [here](https://github.com/GRChombo/GRChombo/wiki/Guide-to-parameters), which will cover the majority of the variables.

# Guide to specific parameters

For the purposes of this page, we will refer to the [params.txt](https://github.com/GRChombo/GRChomboFixedBackground/blob/main/Examples/KerrBHScalarField/params.txt) in the current binary black hole example.

## Important parameters for modified gravity

The most important parameters are the ones that control the regridding. If you want to fix the mesh hierarchy, you will need to set the regrid intervals to zero, i.e.
   * `regrid_interval   = 0   0   0   0   0   0`
so that the regridding only happens for the initial data. Note that the default for
   * `tag_buffer_size = 0`
so that the tagged zones are not extended. This is because the fixed background code tags square boxes, and we want their size to be specific.

## Initial Data parameters

* `scalar_mass` = $M \mu$ sets the ratio between the scalar field mass, $\mu$, and the mass of the BH $M$.
* `scalar_amplitude` is the initial the amplitude of the field
* `bh_mass` is the mass parameter of the BH, $M$, usually set to 1.
* `bh_velocity` in the case of a boosted BH, is the velocity of the boost, in units of c.
* `bh_spin` is the BH spin parameter a in the case of a Kerr metric - the dimensionless spin is then $a/M$.
