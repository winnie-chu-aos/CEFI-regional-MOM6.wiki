Following the [instructions from CEFI](https://github.com/NOAA-GFDL/CEFI-regional-MOM6/wiki/Instructions-for-Adding-a-New-Diagnostic-in-COBALT), 

**Register new diagnostic**

Modified `cobalt_types.F90` (Line 1185) by adding
```
id_o2b           = -1,       &
```

Registered the diagnostic in `cobalt_reg_diag.F90` (Lines 2404-2406):
```
vardesc_temp = vardesc("o2b","Bottom Oxygen Tracker",'h','1','s','mol kg-1','f')
    cobalt%id_o2b = register_diag_field(package_name, vardesc_temp%name, axes(1:2),&
         init_time, vardesc_temp%longname,vardesc_temp%units, missing_value = missing_value1)
```

**Modify source code for calculating diagnostic**
In `cobalt_types.F90` (Line 972)
```
o2b, &
```
taking care to add it under the heading `real, dimension(:,:,:,:), pointer :: &` since it has 4 dimensions.

We add the calculations to `generic_COBALT.F90`
```
call g_tracer_set_values(tracer_list,'o2b',  'btf', -1.0*cobalt%b_o2  ,isd,jsd) ! Line 5433
call g_tracer_get_pointer(tracer_list,'o2b'     ,'field',cobalt%o2b     )       ! Line 5477
```

**Send diagnostic back to mediator**
Modifying `cobalt_send_diag.F90`:
```
call g_tracer_get_pointer(tracer_list,'o2b'     ,'field',cobalt%o2b     )       ! Line 103
used = g_send_data(cobalt%id_o2b, cobalt%o2b(:,:,:,tau), &
model_time, rmask = grid_tmask(:,:,:), is_in=isc, js_in=jsc,ks_in=1,ie_in=iec, je_in=jec,ke_in=nk) ! Line 1194
```