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

### Adding a new prognostic tracer
We are adding an additional prognostic tracer `o2test` which is designed to track the sediment oxygen depletion passively throughout the water column.

**Changes to `generic_COBALT.F90`**

In `generic_COBALT.F90`, we must make these changes, with the steps corresponding to the heading of the code chunk in which they belong.

1) Specify all prognostic tracers of this modules
```
call g_tracer_add(tracer_list,package_name,                        &
         name       = 'o2test',                                        &
         longname   = 'Bottom oxygen tracker',                         &
         units      = 'mol/kg',                                        &
         prog       = .true.,                                          &
         flux_runoff= .false.,                                          &
         flux_param = (/ 1.0e-3 /),                                     &
         flux_gas   = .true.,                                          &
         flux_gas_name  = 'o2test_flux',                                   &
         flux_gas_type  = 'air_sea_gas_flux_generic',                  &
         flux_gas_molwt = WTMO2,                                       &
         flux_gas_param = (/ as_coeff_cobalt, 9.7561e-06 /),           &
         !flux_gas_restart_file  = 'ocean_cobalt_airsea_flux.res.nc',   &
         flux_bottom= .true.             )  
```
2) Get positive tracer concentrations
```
call g_tracer_get_values(tracer_list,'o2test','field',cobalt%f_o2test,isd,jsd,positive=.true.)
```
3) Sediment, coastal and ice dynamics
```
call g_tracer_set_values(tracer_list,'o2test','btf',-1.0*cobalt%b_o2,isd,jsd)
```
4) Source/sink calculations
```
call g_tracer_get_pointer(tracer_list,'o2test','field',cobalt%p_o2test)
```
5) SUBROUTINE NAME="generic_COBALT_set_boundary_values"
Add `o2test_field` to the end of this line.
```
real, dimension(:,:,:,:), pointer :: o2_field,dic_field,po4_field,sio4_field,alk_field,di14c_field,nh4_field,o2test_field
```
Add `o2test_alpha` and `o2test_csurf` to the end of this line.
```
real, dimension(:,:), ALLOCATABLE :: co2_alpha,co2_csurf,co2_sc_no,o2_alpha,o2_csurf,o2_sc_no,nh3_alpha,nh3_csurf,nh3_sc_no,phos_nh3_exchange,o2test_alpha,o2test_csurf
```
Additionally, add these lines below identical commands for `o2`, with ellipses denoting code chunks in between:
```
call g_tracer_get_pointer(tracer_list,'o2test' ,'field',  o2test_field)
...
allocate(o2test_alpha(isd:ied, jsd:jed)); o2test_alpha=0.0
allocate(o2test_csurf(isd:ied, jsd:jed)); o2test_csurf=0.0
...
call g_tracer_get_values(tracer_list,'o2test','alpha', o2test_alpha ,isd,jsd)
call g_tracer_get_values(tracer_list,'o2test','csurf', o2test_csurf ,isd,jsd)
...
o2test_csurf(i,j) = o2test_field(i,j,1,tau) * cobalt%Rho_0
...
call g_tracer_set_values(tracer_list,'o2test', 'alpha',o2test_alpha, isd,jsd)
call g_tracer_set_values(tracer_list,'o2test', 'csurf',o2test_csurf, isd,jsd)
call g_tracer_set_values(tracer_list,'o2test', 'sc_no',o2_sc_no, isd,jsd)
```
6) subroutine user_allocate_arrays
```
allocate(cobalt%f_o2test(isd:ied, jsd:jed, 1:nk))         ; cobalt%f_o2test=0.0
```
7) subroutine user_deallocate_arrays
```
deallocate(cobalt%f_o2test)
```
**Changes to `cobalt_types.F90`**

Under `real, dimension(:,:,:,:), pointer :: &`, log the `o2test` field and pointer:
```
f_o2test,&
...
p_o2test,&
```

**Changes to `cobalt_send_diag.F90`**

Under `! Get prognostics tracer fields via their pointers`, add
```
call g_tracer_get_pointer(tracer_list,'o2test'     ,'field',cobalt%p_o2test     )
```

**Other modifications**
We must also add the initial conditions to some forcing file. Since this is a tracker for the bottom oxygen, we can initialize with 0 everywhere by modifying the `field_table`:
```
o2test_requires_restart = f
o2test_obc_has = false
o2test_obc_src_file_name = bgc_woa.nc
o2test_obc_lfac_in = 0.03
o2test_obc_lfac_out = 1.0
```
taking care to remove the `o2test_requires_restart` line when we do another restart so that the model does not reinitialize `o2test` each time. Refer to [PR#145](https://github.com/NOAA-CEFI-Regional-Ocean-Modeling/ocean_BGC/pull/145#issuecomment-2970627062) for more details on how to initialize a tracer field.