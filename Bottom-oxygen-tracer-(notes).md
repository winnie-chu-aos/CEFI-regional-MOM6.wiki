Following the [instructions from CEFI](https://github.com/NOAA-GFDL/CEFI-regional-MOM6/wiki/Instructions-for-Adding-a-New-Diagnostic-in-COBALT), 

**Register new diagnostic**

Modified `cobalt_types.F90` (Line 1185) by adding
```
id_o2b           = -1,       &
```

Registered the diagnostic in `cobalt_reg_diag.F90` (Lines 2404-2406):
```
vardesc_temp = vardesc("o2b","Bottom Oxygen Tracker",'h','L','s','mol kg-1','f')
    cobalt%id_o2b = register_diag_field(package_name, vardesc_temp%name, axes(1:3),&
         init_time, vardesc_temp%longname,vardesc_temp%units, missing_value = missing_value1)
```

**Modify source code for calculating diagnostic**
In `cobalt_types.F90` (Line 972)
```
o2b, &
```
taking care to add it under the heading `real, dimension(:,:,:), ALLOCATABLE ::  &` since it has 4 dimensions.

We add the calculations to `generic_COBALT.F90`
```
call g_tracer_set_values(tracer_list,'o2b',  'btf', -1.0*cobalt%b_o2  ,isd,jsd) ! Line 5433
call g_tracer_get_pointer(tracer_list,'o2b'     ,'field',cobalt%o2b     )       ! Line 5477
```

**Send diagnostic back to mediator**

Modifying `cobalt_send_diag.F90`:
```
call g_tracer_get_pointer(tracer_list,'o2b'     ,'field',cobalt%o2b     )       ! Line 103
used = g_send_data(cobalt%id_o2b, cobalt%o2b, &
            model_time, rmask = grid_tmask(:,:,:), is_in=isc, js_in=jsc,ks_in=1,ie_in=iec, je_in=jec,ke_in=nk)
```

**Adding a new prognostic tracer**

Modify the tracer list in `generic_COBALT.F90`:
```
call g_tracer_add(tracer_list,package_name,                            &
         name       = 'o2test',                                        &
         longname   = 'Bottom oxygen tracker',                         &
         units      = 'mol/kg',                                        &
         prog       = .true.,                                          &
         flux_runoff= .false.,                                         &
         flux_param = (/ 1.0e-3 /),                                    &
         flux_gas   = .true.,                                          &
         flux_gas_name  = 'o2_flux',                                   &
         flux_gas_type  = 'air_sea_gas_flux_generic',                  &
         flux_gas_molwt = WTMO2,                                       &
         flux_gas_param = (/ as_coeff_cobalt, 9.7561e-06 /),           &
         flux_gas_restart_file  = 'ocean_cobalt_airsea_flux.res.nc',   &
         flux_bottom= .true.             )
```
and log this tracer in `cobalt_types.F90` under `real, dimension(:,:,:,:), pointer :: &`
```
p_o2test,&
```

Next, add these lines in `generic_COBALT.F90` to modify the tracer:
```
call g_tracer_get_pointer(tracer_list,'o2test'     ,'field',cobalt%p_o2test     )
call g_tracer_set_values(tracer_list,'o2test',  'btf', -1.0*cobalt%b_o2  ,isd,jsd) ! sediment fluxes add to o2test
```

We must also add the initial conditions to some forcing file. Since this is a tracker for the bottom oxygen, we can initalize with 0 everywhere, modifying the `bgc_woa.nc` file where the o2 initial conditions are stored. (We know which file is responsible for initialization based on `field_table`.) In Python, we modify and export a new IC file called `bgc_woa_btmo2.nc`:
```
ds = xr.open_dataset("/CEFI-regional-MOM6/exps/datasets/nwa12_input/bgc_woa.nc")

ds["o2test_segment_001"] = xr.zeros_like(ds.o2_segment_001)
ds["dz_o2test_segment_001"] = xr.zeros_like(ds.dz_o2_segment_001)
ds["o2test_segment_002"] = xr.zeros_like(ds.o2_segment_002)
ds["dz_o2test_segment_002"] = xr.zeros_like(ds.dz_o2_segment_002)
ds["o2test_segment_003"] = xr.zeros_like(ds.o2_segment_003)
ds["dz_o2test_segment_003"] = xr.zeros_like(ds.dz_o2_segment_003)

ds.to_netcdf("/CEFI-regional-MOM6/exps/NWA12.COBALT/INPUT/bgc_woa_btmo2.nc")
```
Without this step, we get a fatal error `FATAL from PE   329:  Unable to open OBC file INPUT/obgc_obc.nc` because the model is looking for IC for `o2test` from a file that doesn't exist.

We must also modify `field_table` so that the model knows where to find the new IC file:
```
o2test_obc_src_file_name = bgc_woa_btmo2.nc
o2test_obc_lfac_in = 0.03
o2test_obc_lfac_out = 1.0
```
Also, refer to [PR#145](https://github.com/NOAA-CEFI-Regional-Ocean-Modeling/ocean_BGC/pull/145#issuecomment-2970627062) for more details on how to initialize a tracer field.