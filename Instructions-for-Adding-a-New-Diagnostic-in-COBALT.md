This example demonstrates how to add a new diagnostic in COBALT. Consider we want to add a new diagnostic for the iron adsorption integral in the upper 100m (`jfe_ads_100`), simply follow these steps:

## 1. Register new diagnostic

Currently COBALT uses the MOM6 [register_daig_field](https://github.com/mom-ocean/MOM6/blob/05d8cc395c1c3c04dd04885bf8dd6df50a86b862/src/framework/MOM_diag_mediator.F90#L2111) function to handle single diagnostic field registry. This can be done by

First, declare new diagnostic ID `id_jfe_ads_100` in `cobalt_types.F90`: 
```
vi cobalt_types.F90
# find line 1192 and add the following then save the file
id_jfe_ads_100 = -1,         &
```

Then register new diagnostic in `cobalt_reg_diag.F90`:
```
vi cobalt_reg_diag.F90
# find line 2330 and add the following to register jfe_ads_100
    vardesc_temp = vardesc("jfe_ads_100","Iron adsorption integral in upper 100m",'h','1','s','mol m-2 s-1','f')
    cobalt%id_jfe_ads_100 = register_diag_field(package_name, vardesc_temp%name, axes(1:2),&
         init_time, vardesc_temp%longname,vardesc_temp%units, missing_value = missing_value1)
``` 