Amongst the most critical choices to make when configuring a CEFI simulation are which diagnostics - or model outputs - to generate.  These determine the analyses that can be conducted to understand the model dynamics and the model applications that are possible.  They also determine these size of the model output files and the storage space required.  Care must thus be taken to ensure that the most critical output is generated without overburdening storage limits.

MOM6 and COBALT each include hundreds of possible diagnostics. A full list of MOM6 options can be found at (link or file?).  A full list of available COBALT diagnostics can be found in COBALT's diagnostic registration routine ([cobalt_reg_diag.F90](https://github.com/NOAA-CEFI-Regional-Ocean-Modeling/ocean_BGC/blob/dev/cefi/generic_tracers/cobalt_reg_diag.F90)).  A tutorial for adding new diagnostics is provided here (*add link*).

The "diagnostic table" controls which diagnostics are generated.  The default ocean and sea ice diagnostics for CEFI's regional MOM6 simulations can be found *here*, while the default ocean biogeochemical diagnostics can be found [here](https://github.com/NOAA-CEFI-Regional-Ocean-Modeling/regional-mom6-xml/blob/dev/cefi/diag_tables/diag_table_COBALT_2024-04). The file begins by defining broad output categories across which the diagnostics will be organized (explain syntax).

Once the categories have been defined, each is filled with the desired diagnostics (add example, explain syntax, provide links for further information, links to xml where various aspects of the diag table are set).

A notable aspect of the default CEFI diagnostic table is that it does not include 3D daily data.  This is typical climate simulations designed to be run for hundreds of years of simulation.



           