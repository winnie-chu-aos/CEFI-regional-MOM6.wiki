The closure of the oxygen budget means that the oxygen tendency is equal to the sum of the oxygen fluxes (within a certain tolerance-- a difference of five orders of magnitude or less compared to the budget terms is acceptable). Here, I'm describing the oxygen budget in terms of oxygen _content_, not concentration.

**Oxygen conservation equation**

The oxygen conservation equation is

$$\frac{\partial(h\text{O}_2)}{\partial t} = -\vec{u}\cdot\nabla_H(h\text{O}_2) - w\frac{\partial(h\text{O}_2)}{\partial z} + h\kappa_H\nabla_H(\text{O}_2) + h\frac{\partial}{\partial z}\left(\kappa_V\frac{\partial \text{O}_2}{\partial z}\right) + \text{bio source/sink}$$

where $\kappa_H$ and $\kappa_V$ represent the horizontal and vertical diffusivities, respectively. We can keep the thickness $h$ outside of the diffusion operator because there is no diffusion of thickness, only thickness advection in the model. 

**Necessary diagnostics**

The diagnostics are written with the correct sign such that you can compare the tendency term to the sum of the fluxes as output by model. Below is a table with the variable name in the model, the corresponding term in the oxygen conservation equation, the process the term represents, and the conditions for the term to be included in the budget. The rows highlighted in red indicate terms for which the use cases have not been met in the NWA12 configuration, meaning we do not need those terms for budget closure.

<img src="https://github.com/user-attachments/assets/ac1858e9-e528-4f8f-8ac7-ca846abe524b" width="1000">

**Old budget closure**

In terms of model output, the budget can be closed as:
```
rho0 = 1035 #reference density, [kg/m^3]
tend = ds.o2h_tendency
fluxes = (ds.o2_advection_xy + ds.o2h_tendency_vert_remap + ds.o2_diffusion_xy + ds.o2_vdiffuse_impl + ds.jo2/rho0) # since jo2 in units [mol/m^2/s]
diff = tend - fluxes # should be 5 orders of magnitude lower than budget terms
```
where `ds` is the model output loaded as an xarray dataset.

Note that the vertical advection term is called the "vert_remap" term because MOM6 works in ALE vertical coordinates, so rather than an explicit vertical velocity to advect oxygen into different layers, oxygen is 'advected' via the remapping of the vertical layers at each time step. 

The biological term `jo2` only represents biological source/sinks of oxygen directly within the water column. Both air-sea fluxes and bottom sediment fluxes are included via the implicit diffusion term. In order to isolate the sediment flux term, we should add `o2_btf` to the diag table. The budget will still close in the same way: 
```
o2h_tendency = o2_advection_xy + o2h_tendency_vert_remap + o2_diffusion_xy + o2_vdiffuse_impl + jo2/1035
o2h_tendency = o2_advection_xy + o2h_tendency_vert_remap + o2_diffusion_xy + o2_vdiffuse_impl - o2_btf/1035 + (jo2/1035 + o2_btf/1035)
```
The terms in parentheses in the second row specify the biological source/sinks of oxygen, but the sediment oxygen flux must also be subtracted from the implicit diffusion term to preserve budget closure. Even though we are essentially adding by zero, the second row more clearly partitions the physical and biological drivers of the oxygen content tendency. 

We can also isolate the air-sea o2 flux term in a similar fashion using the output `o2_stf`. However, since we are interested here in separating the physical and biological oxygen fluxes, we can leave the air-sea flux as part of the diffusion term. 

**Updated budget closure**

Based on a recent pull request ([NOAA-CEFI-Regional-Ocean-Modeling/ocean_BGC#133](https://github.com/NOAA-CEFI-Regional-Ocean-Modeling/ocean_BGC/pull/133.), some diagnostics, including `jo2` and `o2_boundary_forcing_tend`, have had their units changed from [mol/m$`^2`$/s] to [mol/kg/s]. This means that instead of a layer-integrated flux, these fluxes have to be manually integrated over a z* layer, i.e.,
```
o2h_tendency = o2_advection_xy + o2h_tendency_vert_remap + o2_diffusion_xy + o2_vdiffuse_impl + jo2*vert_remap_h
```
where `vert_remap_h` is the layer thickness after the vertical grid remapping (ALE). 

I've found that this results in a less closed budget (residual is 3 orders of magnitude rather than 5 smaller than flux terms), so see below for changes to fix. 

**Reversing the updates**

Because the budget closes poorly with the new non-layer-integrated fluxes, we can go into the source code and remultiply by `rho_dzt` to get the original units of [mol/m$^2$/s] for terms like `jo2`. 

These changes can be made in `cobalt_send_diag.F90`, where
```
used = g_send_data(cobalt%id_jo2_plus_btm, cobalt%jo2_plus_btm, &
model_time, rmask = grid_tmask, is_in=isc, js_in=jsc, ks_in=1,ie_in=iec, je_in=jec, ke_in=nk)
used = g_send_data(cobalt%id_jo2, cobalt%jo2, &
model_time, rmask = grid_tmask, is_in=isc, js_in=jsc, ks_in=1,ie_in=iec, je_in=jec, ke_in=nk)
```
is changed to 
```
used = g_send_data(cobalt%id_jo2_plus_btm, cobalt%jo2_plus_btm*rho_dzt, &
model_time, rmask = grid_tmask, is_in=isc, js_in=jsc, ks_in=1,ie_in=iec, je_in=jec, ke_in=nk)
used = g_send_data(cobalt%id_jo2, cobalt%jo2*rho_dzt, &
model_time, rmask = grid_tmask, is_in=isc, js_in=jsc, ks_in=1,ie_in=iec, je_in=jec, ke_in=nk)
```
The key is that instead of logging `jo2` as-is, we multiply by the density `jo2*rho_dzt` to match the original code. For best practices, we could also go into `cobalt_reg_diag.F90` to change the unit labels on the terms, but I've left it for now. 

Note that other variables remain the same, with units of [mol/kg/s], but they can be changed if needed, following the same steps.

**Vertically-integrated budget**

In the 3D version of the budget, the `vdiffuse_impl` term handles the boundary terms, but in the 2D vertically-integrated budget, we must manually add the bottom `o2_btf` and surface `o2_stf` fluxes, taking care to flip the sign of the bottom flux so that it is negative when oxygen is depleted by the sediments.