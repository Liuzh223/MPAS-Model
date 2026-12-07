# Urban and terrain fixes for MPAS 712336

This branch contains the six model changes reviewed during the drag-off urban tests, based on [Cenlin's MP_urban_cpl commit 712336](https://github.com/cenlinhe/MPAS-Model/commit/7123368ad26ee238e1412826325243fd5d480136).

## Code changes

1. **Latitude units.** Convert XLAT from degrees to radians before using it in the shading formula. [Code](../src/core_atmosphere/physics/physics_wrf/module_sf_urban.F#L1069).
2. **Urban roughness.** Apply Z0C >= 0.01 m in the drag-off UCP geometry calculation to limit extremely weak canopy-air exchange. [Code](../src/core_atmosphere/physics/physics_wrf/module_sf_urban.F#L879).
3. **Displacement height.** Apply ZDC <= 0.95*ZR before computing roughness and canopy wind. This keeps roof-to-displacement clearance finite in the dense 500 m geometry that produced UC=0. [Code](../src/core_atmosphere/physics/physics_wrf/module_sf_urban.F#L872).
4. **Temperature and humidity iteration.** Limit each finite wall/road Newton increment to +/-5 K, then recompute saturation humidities at the updated temperatures before calculating canopy humidity. The four added humidity assignments and the two step limits are retained together. [Code](../src/core_atmosphere/physics/physics_wrf/module_sf_urban.F#L1658).
5. **Morphology reference area.** During drag-off initialization, divide LP, LB and the four directional LF fields by frc_urb once, immediately after reading raw urb_param, when frc_urb > 0. Zero fraction skips division. Initialization no longer resets HGT or makes a separate morphology-fallback decision. The unchanged Cenlin urban_var_init checks and LCZ-table fallback handle morphology validity; for positive frc_urb, its normalized LP < 1 check rejects raw LP >= frc_urb. No new variable or LP=0.99 cap is added. SW continues to use the normalized fields. LF normalization remains the interpretation tested here; confirmation of the data provider's reference-area definition is still needed. [Initialization](../src/core_atmosphere/physics/mpas_atmphys_initialize_real.F#L611), [existing checks](../src/core_atmosphere/physics/physics_wrf/module_sf_urban.F#L3806) and [street width](../src/core_atmosphere/physics/physics_wrf/module_sf_urban.F#L814).
6. **Small terrain windows.** Bound OL1/OL2 indices and check window dimensions and sample counts in OL1-OL4. If a directional subset is empty, compute the exceedance fraction from the complete available terrain window. OL3/OL4 sampling loops are retained. [Code](../src/core_init_atmosphere/mpas_init_atm_gwd.F#L1112).

## Validation and scope

- The initial publication at 0567eb matched the three audited source files against the exact GitHub baseline at 712336. The subsequent init-only simplification is described below.
- Before this simplification, the archived build completed both init and atmosphere. Isolated OL tests passed 5,120 checks, including 4,635 unchanged valid original evaluations.
- The saved 500 m single-precision replay compares the original solver, the step cap alone, and the combined cap plus humidity update. The combined replay reduces the post-update wall/road residual below 0.1 W/m2 after iteration 3; the unchanged loop still executes 20 iterations. This is a saved-state replay, not proof of energy closure in every grid cell.
- Urban evaluation used distributed drag off. The normalization and geometry limits are in that branch; the step cap is in the shared wall-road solver. Drag-on behavior has not been validated by these tests.
- The final 7 December init-only simplification passed offline NumPy checks using the raw UCP fields from the 766,328-cell 500 m case and the 176,344-cell 1 km case, each in float32 and float64. After the original SLUCM checks and non-urban clearing, selected morphology matches the previous guarded version in both datasets. LP >= frc_urb urban inputs are rejected (5 cells at 500 m; 2 at 1 km); synthetic LP equality, zero fraction and unchanged drag-on conversion checks also passed. These are offline checks, not a Fortran build or MPAS run. Existing init files were read only.
- Temporary surface-layer trace code and its forced diagnostic abort are excluded. No new model run was performed for this publication.

Related WRF discussion: [SLUCM temperature-solver divergence, issue 2380](https://github.com/wrf-model/WRF/issues/2380).
