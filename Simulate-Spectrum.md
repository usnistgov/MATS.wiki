[Home](Home)

# Purpose

The simulate spectrum function allows for a synthetic spectrum to be generated, where the output is a spectrum object that can be used in the fitting algorithm

# Function Definition

`def simulate_spectrum(parameter_linelist, wave_min, wave_max, wave_space, wave_error = 0, 
                        SNR = 10000, baseline_terms = [0], temperature = 25, temperature_err = {'bias': 0, 'function': None, 'params': {}}, pressure = 760, 
                        pressure_err = {'per_bias': 0, 'function': None, 'params': {}}, 
                        wing_cutoff = 25, wing_wavenumbers = 25, wing_method = 'wing_cutoff', filename = 'temp', molefraction = {}, molefraction_err = {},
                        natural_abundance = True, abundance_ratio_MI = {},diluent = 'air', Diluent = {}, 
                        nominal_temperature = 296, etalons = {}, x_shift = 0, IntensityThreshold = 1e-30, num_segments = 10):`


# Inputs
**parameter linelist**: (pandas dataframe) linelist following the convention of the linelists that can be generated from [Generating Pandas Linelists](Generating Pandas Linelists).  Note that there will need to be a linemixing column for each nominal temperature, which you will have to do manually (ie y_air_296, y_self_296)

**wave_min**: (float) minimum wavenumber for the simulation (cm-1)

**wave_max**: (float) maximum wavenumber for the simulation (cm-1)

**wave_space**: (float) wavenumber spacing for the simulation (cm-1)

**wave_error** (opt): (float) absolute error on the wavenumber axis (cm-1)

**SNR** (opt): (float) Signal to noise ratio to impose on the data 

**baseline_terms** (opt): (list) polynomial baseline coefficients where the index is equal to the coefficient order, ie. [0, 1, 2] would correspond to baseline = 0 + 1*(wavenumber - minimum wavenumber) + 2*(wavenumber - minimum wavenumber)^2

**temperature**  (opt): (float) temperature for simulation in celcius

**temperature_err** (opt): (dictionary) possible keys include 'bias', 'function', and 'params'.  The bias indicates the absolute bias in Celsius of the temperature reading, which will be added to the input temperature.  Function can be 'linear' with params 'm' and 'b' or 'sine' with parameters 'amp', 'freq', and 'phase'.  These define a function that is added to both the bias and set temperature as a function of the wavenumber. Note: if 'function' key is not equal to None, then there also needs to be a params key to define the function.

**pressure** (opt): (float) pressure for simulation in torr

**pressure_err** (opt): (dictionary) possible keys include bias, function, and params.  The bias indicates the percent bias in of the pressure reading, which will be added to the input pressure.  Function can be 'linear' with params 'm' and 'b' or 'sine' with parameters 'amp', 'freq', and 'phase'.  These define a function that is added to both the bias and set pressure as a function of the wavenumber. Note: if 'function' key is not equal to None, then there also needs to be a params key to define the function.

**wing_cutoff** (opt): (float) number of voigt half-widths to simulate on either side of each line

**wing_wavenumbers** (opt): (float) number of wavenumbers to simulate on either side of each line

**wing_method** (opt): (str) Provides choice between the wing_cutoff and wing_wavenumbers line cut-off options

**filename** (opt): (str) allows you to pick the output filename for the simulated spectra

**molefraction**  (opt): (dictionary) mole fraction of each molecule to be simulated in the spectrum in the format {molec_id: mole fraction (out of 1), molec_id: molefraction, . . . }

**molefraction_err** (opt): (dictionary) percent error in the mole fraction of each molecule to be simulated in the spectrum in the format {molec_id: percent error in mole fraction, molec_id: percent error in mole fraction, . . . }

**natural_abundace** (opt): (boolean) flag for if the spectrum contains data at natural abundance

**abundance_ratio_MI** (opt): (dictionary of dictionaries) if not at natural abundance sets the enhancement factor for each molecule and isotope in the following format {molec_id:{iso_id: enhancement, iso_id: enhancement}, . . . }

**diluent** (opt): (str) sets the diluent for the sample

**Diluent** (opt): (dictionary) sets the diluent for the sample if there are a combination of several. Format {'he': 0.5, 'air': 0.5).  NOTE: the line parameter file must have parameters that correspond to the diluent (ie gamma0_he, and gamma0_air).  Additionally, the contribution from all diluents must sum to 1.

**nominal_temperature** (opt):  (int) nominal temperature indicates the approximate temperature of the spectrum.  When combining spectra into a dataset this acts as a flag to whether temperature dependence terms should be parameters that can be fit or whether they should act as constants.  

**etalons** (opt):  (dictionary)  Allows you to define etalons by an amplitude and period (1/ frequency in cm-1).  Default is no etalons.  Input is dictionary with keys being a number and the value being an array with the first index being the amplitude and the second being the period.

**x_shift** (opt): (float) value in wavenumbers of the x shift for the spectrum axis.  

**IntensityThreshold** (opt): (float) minimum line intensity to use in the simulation.

# Outputs

**Spectrum File** : (.csv file) File that contains the simulated wavenumber axis, noisy wavenumber axis, absorbance data, noisy absorbance data, pressure (torr), and temperature (C). The filename will correspond to the filename parameter, which has a default value of temp.  The pressure and temperature columns will include whatever functional change there is to the pressure or temperature, but not the bias offset.  This is coded to match how this error would manifest in experiments.

**Spectrum Class Object** :(spectrum class object)  Outputs a [Spectrum](Spectrum) class object.  This makes it so the you can easily switch between reading in an experimental spectrum and simulated a synthetic spectrum by simply switching out whether the spectrum object is defined through the class definition or through the simulate_spectrum function.




