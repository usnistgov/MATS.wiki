# Class Definition

```
Fit_DataSet(dataset, base_linelist_file, param_linelist_file, minimum_parameter_fit_intensity= 1e-27,
                baseline_limit = False, baseline_limit_factor = 10, 
                pressure_limit = False, pressure_limit_factor = 10,
                temperature_limit = False, temperature_limit_factor = 10, 
                molefraction_limit = False, molefraction_limit_factor = 50, 
                etalon_limit = False, etalon_limit_factor = 50, #phase is constrained to +/- 2pi, 
                x_shift_limit = False, x_shift_limit_magnitude = 0.1, 
                nu_limit = False, nu_limit_magnitude = 0.1, 
                sw_limit = False, sw_limit_factor = 50, 
                gamma0_limit = False, gamma0_limit_factor = 50, n_gamma0_limit= True, n_gamma0_limit_factor = 50, 
                delta0_limit = False, delta0_limit_factor = 50, n_delta0_limit = True, n_delta0_limit_factor = 50, 
                SD_gamma_limit = False, SD_gamma_limit_factor = 50, n_gamma2_limit = True, n_gamma2_limit_factor = 50, 
                SD_delta_limit = True, SD_delta_limit_factor = 50, n_delta2_limit = True, n_delta2_limit_factor = 50, 
                nuVC_limit = False, nuVC_limit_factor = 50, n_nuVC_limit = True, n_nuVC_limit_factor = 50, 
                eta_limit = True, eta_limit_factor = 50, linemixing_limit = False, linemixing_limit_factor = 50, 
                constrain_n_SD = True)
```

## Inputs

**dataset**: dataset object

**base_linelist_file**: (str) filename containing baseline parameters

**param_linelist_file**: (str) filename containing line parameters

**fit_intensity** (opt): (float) minimum intensity for parameters to be generated for fitting.  NOTE: Even if a value is floated in the param_linelist if it is below this threshold then it won't be a floated.  

For each parameter type there is a limit and magnitude/factor variable that are all optional.  This sets limits on the values that can be retrieved from the fits.  If the limit is set to True then the fit limit is imposed for that variable.  The magnitude variables set the +/- range of the variable and are valid for line centers and x_shift terms.  The factor variable describes the multiplicative factor the value can vary by min = 1/factor * init_guess, max = factor* init_guess.  NOTE:  If the init_guess for a parameter is equal to zero, then the limits aren't imposed because 1) then it would constrain the fit to 0 and 2) LMfit won't let you set min = max. 

# Class Functions

## Generate Parameters
`fit_data.generate_params()`

This function generates the params file that the fitting package actually calls during fitting.

**Outline**
1.  Read-in the baseline parameter list and find all parameter names(not vary and error).  
2.  For each type of baseline parameter type generate a specific parameter for each spectrum in the lmfit Parameters object. Additionally, use the corresponding parameter_vary column to set the vary parameter and if limits are being imposed on the fit for that parameter set the appropriate min and max values.  
3.  Read-in the line parameter list and find all parameter names (not vary and error).  
4.  Determine if a parameter is constrained or not
5.  For each type of line parameter generate specific parameter for each line (and each spectrum if not constrained) in the LMFit Parameters object.  Additionally set the limits and the vary variables accordingly.  

## Add Expression Parameters

This is currently under development, but will be a mechanism to add expression constraints to values.  For example setting the n_gamma2_species = n_gamma0_species for all lines would force the temperature exponent of the speed dependent width to match that of the collisional width.  You could also use this to fit a band intensity or constrain parameters to a smooth J-dependence.  

## Constrained Baseline

```
fit_data.constrained_baseline(params, baseline_segment_constrained = True, xshift_segment_constrained = True, molefraction_segment_constrained = True,
                                    etalon_amp_segment_constrained = True, etalon_freq_segment_constrained = True, etalon_phase_segment_constrained = True,  pressure_segment_constrained = True, temperature_segment_constrained = True)
```
Purpose:  This function allows you to impose baseline constraints when using multiple segments per spectrum, ie. all baseline parameters can be the same across the entire spectrum except for the etalon phase, which is allowed to vary per segment

Inputs
**params**: (lmfit parameter object) this is the parameter object that is the output from the generate_params definition. 
 
**baseline_segment_constrained** (opt): (boolean) True means the baseline terms are constrained across each spectrum.

**xshift_segment_constrained** (opt): (boolean) True means the x_shift terms are constrained across each spectrum.

**molefraction_segment_constrained** (opt): (dictionary of boolean) True means the mole fraction for that molecule is constrained across each spectrum.

**etalon_amp_segment_constrained** (opt): (boolean) True means the etalon amplitude is constrained across each spectrum.

**etalon_freq_segment_constrained** (opt): (boolean) True means the etalon frequency is constrained across each spectrum.

**etalon_phase_segment_constrained** (opt): (boolean) True means the etalon phase is constrained across each spectrum.

**pressure_segment_constrained** (opt): (boolean) True means the pressure is constrained across each spectrum.

**temperature_segment_constrained** (opt): (boolean) True means the temperature is constrained across each spectrum.


Output

**params**: (lmfit parameter object) parameter object with the desired constraints imposed


## Simulation Model

`fit_data.simulation_model(params, wing_cutoff = 50, wing_wavenumbers = 50, wing_method = 'wing_cutoff')`

This is the model that is actually fit.  

Inputs
**params**: LmFit Parameters object generated from the `fit_data.generate_params()` call. 


**wing_cutoff** (opt): (float) number of voigt half-widths to simulate on either side of each line

**wing_wavenumbers** (opt): (float) number of wavenumbers to simulate on either side of each line

**wing_method** (opt): (str) Provides choice between the wing_cutoff and wing_wavenumbers line cut-off options

**Outline**
1.  Retrieve list of baseline parameters and linelist parameters from LMFit Parameter object. 
2.  For each spectrum:
*Read in parameter linelist from dataframe.  For each spectrum generate relevant line list (inputs for the HTP definition from Dataframe).  If the line has parameters being fit replace the dataframe value with the LMFit parameter value (what is being iterated on in the fit). For each segment in the spectrum:
* Determine the concentration for that file. 
*Add the x_shift parameter to the simulated wavenumber axis. 
*Simulate the spectra with a HTP_from_DF_select
*Calculate the baseline
*Calculate the etalons
* Model = Baseline + Etalons + Simulated Spectra
* Calculate Residuals
* Add simulated model and residuals to group value
3.  Return the total residuals


## Fit Data

`fit_data.fit_data(params, wing_cutoff = 50, wing_wavenumbers = 50, wing_method = 'wing_cutoff', xtol = 1e-7, maxfev = 2000, ftol = 1e-7)`

This actually does the fitting by using the LMFit Minimizer on the simulation model function. 

###Inputs
**params**: Parameters object


**wing_cutoff** (opt): (float) number of voigt half-widths to simulate on either side of each line

**wing_wavenumbers** (opt): (float) number of wavenumbers to simulate on either side of each line

**wing_method** (opt): (str) Provides choice between the wing_cutoff and wing_wavenumbers line cut-off options

**xtol** (opt): (float) Absolute error in xopt between iterations that is acceptable for convergence

**ftol** (opt): (float) Absolute error in func(xopt) between iterations that is acceptable for convergence.

**maxfev**  (opt): (float) The maximum number of calls to the function. 


###Output
returns an LMFit result object

## Residual Analysis

`fit_data.residual_analysis(result, indv_resid_plot = False)`

This program sets the model and residual arrays in each spectrum object with the results of the fit and gives the option of plotting each spectra with residuals. 

Inputs
**result**: LMFit result object generated from fit

**indv_resid_plot** (opt): (boolean) True if you want to show residual plots for each spectra.

## Update Parameters
`fit_data.update_params(result, base_linelist_update_file = None , param_linelist_update_file = None)`

This takes the result object from the fit and updates the baseline and line parameter files with the option to write over the file (default) or save as a new file. It also calculates and add the baseline and etalon terms into a baseline array for the spectrum.  

Inputs
**result**: LMFit result object generated from fit

**base_linelist_update_file** (opt): (str) Name of file to save the updated baseline parameters.  Default is to override the input.  

**param_linelist_update_file** (opt): (str) Name of file to save the updated line parameters.  Default is to override the input.





