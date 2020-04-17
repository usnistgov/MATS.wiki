[Home](Home)
# Class Definition

`Spectrum(filename, molefraction = {}, natural_abundance = True, abundance_ratio_MI = {}, diluent = 'air', Diluent = {},  spectrum_number = 1, input_freq = True, input_tau = True, pressure_column = 'Cavity Pressure /Torr', temperature_column = 'Cavity Temperature Side 2 /C', frequency_column = 'Total Frequency /MHz', tau_column = 'Mean tau/us', tau_stats_column = None, segment_column = None, etalons = {}, nominal_temperature = 296, x_shift = 0, baseline_order = 1)`

# Inputs
**filename**: (str) file containing spectrum with .csv extension.  File extension is not included in the name

**molefraction**: (dictionary) mole fraction of each molecule in spectra in the format {molec_id: mole fraction (out of 1), molec_id: molefraction, . . . }

**natural_abundance** (opt): (boolean) flag for if the spectrum contains data at natural abundance

**abundance_ratio_MI** (opt): (dictionary of dictionaries) if not at natural abundance sets the enhancement factor for each molecule and isotope in the following format {molec_id:{iso_id: enhancement, iso_id: enhancement}, . . . }

**diluent** (opt): (str) sets the diluent for the sample

**Diluent** (opt): (dictionary) sets the diluent for the sample if there are a combination of several. Format {'he': 0.5, 'air': 0.5).  NOTE: the line parameter file must have parameters that correspond to the diluent (ie gamma0_he, and gamma0_air).  Additionally, the contribution from all diluents must sum to 1.

**spectrum_number** (opt):  sets a number for the spectrum that will correspond to fit parameters.  This is set in the  Dataset class, so should not need to be defined manually

**input_freq** (opt): (boolean) True indicates that the frequency_column is in MHz.  False indicates that the frequency column is in wavenumbers.

**input_tau** (opt): (boolean) True indicates that the tau_column is in us.  False indicates that the tau column is in 1/c*tau (ppm/cm). 

**pressure_column** (opt): (str) Name of the pressure column in input file. Column should be in torr.  Default is Cavity Pressure /Torr.

**temperature_column** (opt): (str) Name of the temperature column in input file.  Column should be in celsius.  Default is Cavity Temperature Side 2 /C.  

**frequency_column** (opt): (str) Name of the frequency column in input file.  Column should be in MHz or Wavenumbers (with appropriate flag for input_freq).  NOTE: This is not a detuning axis.  Default is Total Frequency /MHz. 

**tau_column** (opt): (str) Name of the tau column in input file.  Column should be in us or in 1/ctau (ppm/cm) (with appropriate flag for input_tau).  Default is Mean tau/us.

**tau_stats_column** (opt): (str) Name of the tau stats column in input file.   Default is 'tau rel. std. dev./%

**segment_column** (opt): (str) Name of column with segment numbers in input file.  This column allows spectrum background parameters to be treated in segments across the spectrum.  If None then the entire spectrum will share the same segment. 

**etalons** (opt):  (dictionary)  Allows you to define etalons by an amplitude and period (1/ frequency in cm-1).  Default is no etalons.  Input is dictionary with keys being a number and the value being an array with the first index being the amplitude and the second being the period.

**nominal_temperature** (opt):  (int) nominal temperature indicates the approximate temperature of the spectrum.  When combining spectra into a dataset this acts as a flag to whether temperature dependence terms should be parameters that can be fit or whether they should act as constants.  

**x_shift** (opt): (float) value in wavenumbers of the x shift for the spectrum axis.  This is a fittable parameter.  Be careful in using this parameter as floating multiple parameters with similar effects cause fits to not converge (ie. unconstrained line centers + x_shift or fits with line center, shifts, and x_shifts terms without enough lines per spectrum to isolate the different effects).  Floating this term works best if you have a good initial guess. 

**baseline_order** (opt): (int) sets the baseline order for this spectrum.  Allows you to change the baseline order across the broader dataset.



# Class Functions
All class functions act on an object of the class after it initialization.  See example of Spectrum class initialization below.  This would be repeated for each spectrum to be analyzed.

```
spectrum = Spectrum(filename, 
                        molefraction = { 7 : 0.2093}, natural_abundance = True, diluent = 'air', 
                        etalons = {}, 
                        input_freq = True, frequency_column = freq_column,
                        input_tau = True, tau_column = tau_column, tau_stats_column = None, 
                        pressure_column = pressure_column, temperature_column = temp_column, segment_column = 'Segment Number',
                        nominal_temperature = 296, abundance_ratio_MI = {}, x_shift = 0.00, baseline_order =1)
```



## Getters and Setters

The first set of definitions are functions that let you either get or set the value for any of the initialization variables.  This includes columns that might be calculated (ie temperature in K from the temperature C input).  For the setters, if you reset an intialization parameter then other columns that depend on that parameter will also be recalculated.  For example if you switch the frequency column used (ie from one without FSR correction to one with FSR correction), then the wavenumber column will be recalculated.  
### Getters
* `spectrum.get_filename()` or `spectrum.filename`
* `spectrum.get_molefraction()` or `spectrum.molefraction`
* `spectrum.get_natural_abundance()` or `spectrum.natural_abundance`
* `spectrum.get_abundance_ratio_MI()` or `spectrum.abundance_ratio_MI`
* `spectrum.get_diluent()` or `spectrum.diluent`
* `spectrum.get_Diluent()` or `spectrum.Diluent`
* `spectrum.get_spectrum_number()` or `spectrum.spectrum_number`
* `spectrum.get_pressure()` or `spectrum.pressure`
* `spectrum.get_temperature()` or `spectrum.temperature`
* `spectrum.get_pressure_torr()`
* `spectrum.get_temperature_C()`
* `spectrum.get_frequency()` or `spectrum.frequency`
* `spectrum.get_tau()` or `spectrum.tau`
* `spectrum.get_tau_stats()` or `spectrum.tau_stats`
* `spectrum.get_wavenumber()` or `spectrum.wavenumber`
* `spectrum.get_alpha()` or `spectrum.alpha`
* `spectrum.get_etalons()` or `spectrum.etalons`
* `spectrum.get_model()` or `spectrum.model`
* `spectrum.get_residuals()` or `spectrum.residuals`
* `spectrum.get_background()` or `spectrum.background`
* `spectrum.get_nominal_temperature()` or `spectrum.nominal_temperature`


### Setters
* `spectrum.set_molefraction(new_molefraction)`
* `spectrum.set_natural_abundance(new_natural_abundance)`
* `spectrum.set_abundance_ration_MI(new_abundance_ratio_MI)`
* `spectrum.set_diluent(new_diluent)`
* `spectrum.set_Diluent(new_Diluent)`
* `spectrum.set_spectrum_number(new_spectrum_number)`
* `spectrum.set_pressure_column(new_pressure_column)`
* `spectrum.set_temperature_column(new_temperature_column)`
* `spectrum.set_frequency_column(new_frequency_column)`
* `spectrum.set_tau_column(new_tau_column)`
* `spectrum.set_tau_stats_column(new_tau_stats_column)`
* `spectrum.set_etalons(new_etalons)`
* `spectrum.set_model(new_model)`
* `spectrum.set_residuals(new_residuals)`
* `spectrum.set_background(new_background)`
* `spectrum.set_nominal_temperature(new_nominal_temperature)`

## Diluent Sum Check
`spectrum.diluent_sum_check()`

This gets run in the initialization of the spectrum class to ensure that if the Diluent is specified that the sum of the diluent contributions is equal to 1.  If this is not true, then it will print 'YOUR DILUENTS DO NOT SUM TO ONE!'

## Wavenumber and Alpha Determinations Across Segments
`spectrum.segment_wave_alpha()`

This returns the section of the wavenumber and alpha columns (and their indicies) for each segment as a dictionary.  This is used in the fitting class.  


## Plot Frequency vs. Tau
`spectrum.plot_freq_tau()`

This provides a plot of tau as a function of frequency for the respective spectrum.  

## Plot Wavenumber vs. Alpha
`spectrum.plot_wave_alpha()`

This provides a plot of alpha as a function of wavenumber for the respective spectrum.  

## Calculate QF

`spectrum.calculate_QF()`

To view value: `print (spectrum.calculate_QF())`

This returns the QF of designated spectrum.  QF = max(alpha) - min(alpha) / stdev(residuals).  This will report an error if the residuals are equal to zero (ie no fit has been run).  

## Plot Model Residuals

`spectrum.plot_model_residuals()`

This returns a plot showing both the model and experimental spectrum as a function of wavenumber in the main plot, with the QF printed on the graph and the title set to the filename.  A subplot below the graph will show the residuals as a function of wavenumber.  


# Save Spectrum Information

`spectrum.save_spectrum_info(save_file = False)`

This saves the all of the spectrum information into a dataframe. THis includes spectrum number, frequency, wavenumber, pressure (Torr), temperature (C), Tau, Tau error, Alpha (ppm/cm),  

Input: **save_file**: (boolean) Default is False.  If False, then only a dataframe is created.  If True, then a csv file will be generated with the name filename + '_saved.csv'

# FFT Spectrum

`spectrum.fft_spectrum()`

This takes the FFT of the residuals for a spectrum.  It print a dataframe with the 20 highest amplitude frequencies with the fft frequency (period), amplitude, fft phase, and frequency (cm-1).  Also generates a plot of frequency (cm-1) versus amplitude (ppm/cm)

