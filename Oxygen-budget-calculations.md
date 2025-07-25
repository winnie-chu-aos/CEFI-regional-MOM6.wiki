The closure of the oxygen budget means that the oxygen tendency is equal to the sum of the oxygen fluxes (within a certain tolerance-- a difference of five orders of magnitude or less compared to the budget terms is acceptable). Here, I'm describing the oxygen budget in terms of oxygen _content_, not concentration. Some of this is adapted from Mathieu Poupon's presentation on O2 budgets. 

**Necessary diagnostics**

The diagnostics are written with the correct sign such that you can do a direct comparison between the tendency term and the sum of the fluxes as output by model. Below is a table with the variable name in the model, the corresponding term in the oxygen conservation equation, the process the term represents, and the conditions for the term to be included in the budget. 

<img width="1723" height="838" alt="image" src="https://github.com/user-attachments/assets/e26427b8-e51c-4a79-9efb-f61666bfac48" />

The oxygen conservation equation is

$$\frac{\partial(h\text{O}_2)}{\partial t} = -\vec{u}\cdot\nabla_H(h\text{O}_2) - w\frac{\partial(h\text{O}_2)}{\partial z} + h\kappa_H\nabla_H(\text{O}_2) + h\frac{\partial}{\partial z}\left(\kappa_V\frac{\partial \text{O}_2}{\partial z}\right) + \text{bio source/sink}$$

where $\kappa_H$ and $\kappa_V$ represent the horizontal and vertical diffusivities, respectively. In terms of model output, the budget can be closed as:
```
rho0 = 1035 #reference density, [kg/m^3]
tend = ds.o2h_tendency
fluxes = (ds.o2_advection_xy + ds.o2h_tendency_vert_remap + ds.o2_diffusion_xy + ds.o2_vdiffuse_impl + ds.jo2/1035) # since jo2 in units [mol/m^2/s]
diff = tend - fluxes # should be 5 orders of magnitude lower than budget terms
```
