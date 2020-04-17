[Home](Home)
# Definition
```
def HTP_from_DF_select(linelist, waves, wing_cutoff = 50, wing_wavenumbers = 50, 
                pressure = 1, temperature = 296, concentration = {}, 
                natural_abundance = True, abundance_ratio_MI = {},  Diluent = {}, diluent = 'air', IntensityThreshold = 1e-30):
```
# Inputs
**linelist**: panda dataframe with the following column headers
* nu = wavenumber of the spectral line transition (cm-1) in vacuum 
* sw = The spectral line intensity (cm−1/(molecule⋅cm−2)) at Tref=296K
* elower = The lower-state energy of the transition (cm-1)
* molec_id = HITRAN molecular ID number
* local_iso_id = HITRAN isotopologue ID number
* gamma_0_species = half width at half maximum (HWHM) (cm−1/atm) at Tref=296K and reference pressure pref=1atm for a given diluent (air, self, CO2, etc.)
* n_gamma0_species = The coefficient of the temperature dependence of the half width
* delta_0_species = The pressure shift (cm−1/atm) at Tref=296K and pref=1atm of the line position with respect to the vacuum transition wavenumber νij
* n_delta0_species = the coefficient of the temperature dependence of the pressure shift 
* SD_gamma_species = the ratio of the speed dependent width to the half-width at reference temperature and pressure
* n_gamma2_species = the coefficient of the temperature dependence of the speed dependent width NOTE:  This is the temperature dependence of the speed dependent width not the ratio of the speed dependence to the half-width
* SD_delta_species = the ratio of the speed dependent shift to the half-width at reference temperature and pressure
* n_delta2_species = the coefficient of the temperature dependence of the speed dependent shift NOTE:  This is the temperature dependence of the speed dependent shift not the ratio of the speed dependence to the shift
* nuVC_species = dicke narrowing term at reference temperature
* n_nuVC_species = coefficient of the temperature dependence of the dicke narrowing term
* eta_species = the correlation parameter for the VC and SD effects 
* y_species = linemixing term (as currently written this doens't have a temperature dependence, so read in a different column for each nominal temperature)

**waves**: (array) simulation in grid in wavenumbers

**wing_cutoff** (opt): (float)number of halfwidths for each line to be calculated for.  Default is 50.  The lines will be calculate for the larger value of wing_cutoff*approximate voigt width or wing_wavenumbers

**wing_wavenumbers** (opt): (float)number of wavenumber for each line to be calculated. Default is 50 cm-1. The lines will be calculate for the larger value of wing_cutoff*approximate voigt width or wing_wavenumbers

**pressure** (opt): (float)pressure for simulation in atmospheres

**temperature** (opt): (float) temperature for simulation in kelvin

**concentration**: (dictionary) takes the form {molecule_id : concentration out of 1, molecule_id: concentration out of 1, . . .}

**natural abundance** (opt): (boolean) indicates whether the sample is at natural abundance.  Default is true.  

**abundance_ratio_MI** (opt): (dictionary of dictionaries) if different then the natural abundance defines the enrichment factor compared to natural abundance(ie a sample where the main isotope is the only isotope would have a 1/natural abundance as the enrichment factor).  Defined as {M:{I:enrichment factor, I: enrichment factor, I: enrichment factor}, . . . }

**Diluent** (opt): (dictionary) contains the species as the key with the value being the percent of that diluent in the sample, ie {'He':0.5, 'self':0.5}

**diluent** (opt): (str) default is air.  If Diluent = {} then this value will be used to set the only diluent to be equal to this diluent

**IntensityThreshold**: (float) minimum line intensity that will be simulated


# Ouputs
**wavenumbers**: simulated wavenumber axis that should match the input waves

** Xsect**: simulated cross section as a function of wavenumbers in (1/cm-1)

# Outline
1.  Use the provide x-axis for simulation grid
2.  Calculate the molecular density from pressure and temperature
3.  Set-up Diluent dictionary if not given with input.
4.  Calculated the LineIntensity at Temperature for all lines.  Calculate the Doppler width at temperature for all lines.
4.  Loop through each line in the linelist and loop through each diluent and generate a lineparmeter that is the appropriate ratio of each species and is corrected for the temperature and pressure.  For each line then simulate the line for the given simulation cutoffs and add to the cross section.  
5.  Return the wavenumbers and cross section