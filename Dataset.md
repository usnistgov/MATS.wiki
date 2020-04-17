[Home](Home)

# Class Definition

`Dataset(spectra, dataset_name, baseline_order = 1)`

# Inputs
**spectra**: (array) This is an array of spectrum objects.  Example: [spectrum_1, spectrum_2, spectrum_3]

**dataset_name**: (string) This is a string that is currently only used to provide a name for the data set to save fit parameter files.

**baseline_order** (opt):  (integer) Sets the baseline order for all spectra in the dataset.  This will be set to the maximum baseline order across all spectrum.

# Class Functions
## Getters and Setters
Get and set various dataset variables as well as provide information on the spectra the comprise the dataset (ie get all nominal temperatures, and get wave_min and wave_max for all spectra). 

It is worth noting that one of the setters automatically renumbers the spectra to assign values from 1 to maximum number of spectra.

### Getters
* `dataset.get_spectra()` or `dataset.spectra`
* `dataset.get_dataset_name()` or `dataset.dataset_name`
* `dataset.get_baseline_order()` or `dataset.baseline_order`
* `dataset.get_number_spectra()`
* `dataset.get_spectrum_filename()`
* `dataset.get_spectrum_pressure()`
* `dataset.get_spectrum_temperature()`
* `dataset.get_spectra_extremes()`
* `dataset.get_number_nominal_temperatures()`
* `dataset.get_list_spectrum_number`
### Setters
* `dataset.set_dataset_name(new_dataset_name)`
* `dataset.set_baseline_order(new_baseline_order)`
* `dataset.set_spectra(new_spectra)`

## Max Baseline Order
`dataset.max_baseline_order()`

This sets the baseline_order parameter to the maximum baseline order across all spectra in the dataset.  It is called in the initialization of the class.

## Renumber Spectra
`dataset.renumber_spectra()`

This renumbers the spectra to be sequential starting at 1.  It is called in the initialization of the class.

## Correct Component List
`dataset.correct_component_list()`

Initially there was an issue when there were mismatches with molecules present across the dataset.  This function makes it so all spectrum share the same molecules, but the mole fraction is fixed to zero where appropriate.  This is called in the initialization of the class.  

## Correct etalon List
`dataset.correct_etalon_list()`
Initially there was an issue when there were mismatches with number of etalons in the spectrum in the dataset.  This function makes it so all spectrum share the same number of etalons, but the amplitude and period are fixed to zero where appropriate.  This is called in the initialization of the class.  
            

## Average QF

`dataset.average_QF()`

To print `print (dataset.average_QF())`

Returns the average of the QF (determined from calculate_QF) for each spectrum

## Generate Baseline Parameter List

`dataset.generate_baseline_paramlist()`

Generates a .csv file called dataset_name + _baseline_paramlist.csv. This file will be used to generate another .csv that is used for fitting these spectrum dependent parameters.   With columns for:
*  Spectrum Number
*  x_shift
*  concentration for each molecule listed in the spectra making up the dataset
*  baseline terms - a = 0th order term, b = 1st order term . . . up to the baseline_order defined for the data set
*  etalon terms - set an amplitude, period, and phase for the number of etalons listed for each spectrum in the data set.

There will be a row for each segment in each spectrum.
 

## Generate Summary File
`dataset.generate_summary_file(save_file = False)`

Input: **save_file**: (boolean) Default is False.  If False, then only a dataframe is created.  If True, then a csv file will be generated with the name dataset_name.csv

Output: Dataframe and optional .csv with a summary of  spectrum.save_spectrum_info() calls for all spectrum in the dataset.

## Plot Model Residuals

`dataset.plot_model_residuals()`

This returns a plot showing both the model and experimental data as a function of wavenumber in the main plot.  A subplot below the graph will show the residuals as a function of wavenumber.  Each spectra will be presented in a different color.


 


