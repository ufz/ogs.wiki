Feel free to add more topics/questions to be addressed on the upcoming community meeting.

# Topics to discuss
  * bulk moduli K or compressibilities beta=1/K for fluids and/or for solid phases. [discussion](https://github.com/ufz/ogs/pull/2787#discussion_r378238290)
  * in MPL, options are _Gas_ and _NonAqueousLiquid_ for phases other than water. That is inconsistent, since all fluid phases could be compressible. I'd prefer to switch to _WettingFluid_ and _NonWettingFluid_ as the only options like in the old days, as long as we do not consider 3(+)-phase flow. In fact, we could revive _Gas_ for future threephase flow implementations (should we ever consider that). 
  * in MPL, should properties such as _porosity_, _permeability_, _biot\_coefficient_, etc. be properties of the _Solid_ phase or of the _Medium_? Those are used inconsistently in different processes.
# Other topics related to chemical processes
  * use of MFront for chemical properties/laws
  * handle chemical thermodynamic databases for reactive transport simulations in OGS

