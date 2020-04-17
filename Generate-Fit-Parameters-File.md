[Home](Home)

# Class Definition

`Generate_FitParam_File(dataset, param_linelist, base_linelist, lineprofile = 'VP', linemixing = False, threshold_intensity = 1e-30, fit_intensity = 1e-26, fit_window = 1.5, sim_window = 5, param_linelist_savename = 'Parameter_LineList', base_linelist_savename = 'Baseline_LineList', nu_constrain = True, sw_constrain = True, gamma0_constrain = True, delta0_constrain = True, aw_constrain = True, as_constrain = True, nuVC_constrain = True, eta_constrain =True, linemixing_constrain = True)`

# Inputs
**dataset**: dataset object

**param_linelist**: (dataframe) parameter linelist dataframe name, where the dataframe has the appropriate column headers 

**base_linelist**: (dataframe) baseline parameter dataframe name generated from the dataset.generate_baseline_paramlist() function.

**lineprofile** (opt): (str) lineprofile to use for the simulation.  This sets values in the parameter linelist to 0 and forces them to not vary unless manually changed.  Default values is VP, voigt profile.  Options are VP, SDVP, NGP, SDNGP, HTP.

**threshold_intensity** (opt): (float)  This is the minimum line intensity that will be simulated.  Default value is 1e-30. 

**fit_intensity** (opt):  (float) This is the minimum line intensity for which parameters will be set to float.  This can be overwritten manually.  Default value is 1e-26.

**fit_window** (opt):  currently not used

**sim_window** (opt): This is the region outside of the wavelength region of the dataset that will be simulated for analysis.  Default value is 5 cm-1. 

**param_linelist_savename** (opt): (str) This is the filename that the parameter linelist will be saved as.  Default is Parameter_LineList.

**base_linelist_savename** (opt): (str) This is the filename that the baseline linelist will be saved as.  Default is Baseline_LineList

**nu_constrain** (opt): (boolean)  True indicates that the line centers will be a global variable across all spectra.  False generates a new value for each spectrum in the dataset.  

**sw_constrain** (opt): (boolean)  True indicates that the line intensities will be a global variable across all spectra.  False generates a new value for each spectrum in the dataset. 

**gamma0_constrain** (opt): (boolean)  True indicates that the collisional width will be a global variable across all spectra.  False generates a new value for each spectrum in the dataset. 

**delta0_constrain** (opt): (boolean)  True indicates that the shift will be a global variable across all spectra.  False generates a new value for each spectrum in the dataset. 

**aw_constrain** (opt): (boolean)  True indicates that the speed dependent width will be a global variable across all spectra.  False generates a new value for each spectrum in the dataset. 

**as_constrain** (opt): (boolean)  True indicates that the speed dependent shift will be a global variable across all spectra.  False generates a new value for each spectrum in the dataset.

**nuVC_constrain** (opt): (boolean)  True indicates that the dicke narrowing term will be a global variable across all spectra.  False generates a new value for each spectrum in the dataset.

**eta_constrain** (opt): (boolean)  True indicates that the correlation parameter will be a global variable across all spectra.  False generates a new value for each spectrum in the dataset.

**linemixing_constrain** (opt): (boolean)  True indicates that the first-order linemixing term will be a global variable across all spectra.  False generates a new value for each spectrum in the dataset.


# Class Functions
## Getters and Setters
Left all setters out for now.  Currently only have getters for the dataset, param_linelist, and base_linelist.  This is mostly because it is trivial to rerun the initialization of the class and subsequent functions in a script.

## Generate Fit Parameter Linelist from Linelist
`fitparams.generate_fit_param_linelist_from_linelist(vary_nu = {7:{1:True, 2:False, 3:False}, 1:{1:False}}, vary_sw = {7:{1:True, 2:False, 3:False}}, vary_gamma0 = {7:{1: True, 2:False, 3: False}, 1:{1:False}}, vary_n_gamma0 = {}, vary_delta0 = {7:{1: True, 2:False, 3: False}, 1:{1:False}}, vary_n_delta0 = {}, vary_aw = {7:{1: True, 2:False, 3: False}, 1:{1:False}}, vary_n_gamma2 = {}, vary_as = {}, vary_n_delta2 = {}, vary_nuVC = {}, vary_n_nuVC = {}, vary_eta = {}, vary_linemixing = {})`

**Overview/Inputs**
This function is what generates the actual parameter linelist.  For each line parameter that can be floated there is an optional variable that holds a dictionary of dictionaries, where the keys for the first dictionary are molecule ids, the keys for the second dictionary are the isotope ids, the vales for the second dictionary are booleans indicating whether that parameter for that molecule id and isotope id should be floated.  This value can always be manually adjusted.  

example: vary_nu = {7:{1:True, 2: False, 3: False}, 1:{1:False, 2: False, 3: False}}, would indicate that line centers of all main oxygen isotopes would be floated (if the line intensity is greater than the fit intensity), where the line centers for all other O2 isotopes and all water isotopes would not be varied.  If these value are left blank, then all variable would have to be manually switched to float.  

**Output**
Output is both .csv of the file and a pandas dataframe

**Outline**
1.  Make a copy of the parameter_linelist that is one of the initialized variables.  Discarding all lines that are less then the threshold intensity and outside of the spectral regime bounded by the dataset +/- sim_window.  
2.  Generate list of the diluents in the dataset. 
3.  Determine the number and value of the nominal temperatures in the dataset
4.  Get list of columns that are relevant to the diluents and nominal temperatures in the dataset.  Drop columns that aren't relevant to the dataset from the linelist.
5.  The line intensity will be normalized by the fit_intensity (set to the sw_scale_factor).  The term 'sw' is now equal to the normalized value, such that in the simulation 'sw'*sw_scale_factor is used for the line intensity.  Because line intensities are so small it is difficult to fit the value without normalization.  
6.  For each parameter lineshape parameter in the linelist add columns called param_vary and param_err, setting all param_vary values to False and all param_err values to 0.  Based on the constraint conditions for each parameter determine if duplicate parameter columns for each spectrum need to be added.  Based on the vary criteria set relevant lines, molecule, isotope, parameter combinations to param_vary values to True.  If there is only one nominal temperature the temperature exponents for the lineshape parameters will not be fit parameters, but will be used in the simulation.  
7.  Columns are re-ordered, so parameters are followed by their fit error, and vary columns and are grouped in a meaningful way. 
8.  Linelist is returned

## Generate Fit Baseline Linelist
`fitparams.generate_fit_baseline_linelist(vary_baseline = True,  vary_pressure = False, vary_temperature = False, vary_molefraction = {7:True, 1:False}, vary_xshift = False, vary_etalon_amp= False, vary_etalon_freq= False, vary_etalon_phase= False)`

**Overview/Inputs**
The inputs for this function are all option and take booleans (or a dictionary where values are booleans).  For each parameter type there is the option to vary that parameter for each spectrum in the fit.  For the concentration this is defined by molecule.  These values can be overridden by manual editing the .csv that is generated as an output.  Note: You will observe a warning statement if floating either the pressure or temperature for a spectrum only if you float using the vary boolean. If you float these experimental variables manually, then you will not receive a warning.  In either case, you should float the temperature/pressure with caution as the impact these parameters have on other floated parameters might lead to an unstable solution.

**Output**
Output is both .csv of the file and a pandas dataframe

**Outline**
1. Read in the baselinelist
2. Add vary and error parameters for each parameter.

