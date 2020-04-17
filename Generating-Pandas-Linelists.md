[Home](Home)

[Jupyter Notebook for generating Pandas Dataframe HITRAN linelist](https://github.com/eadkins333/MATS/blob/master/MATS/HITRAN_to_Dataframe.ipynb)

The purpose of this code is to generate a linelist in the format used for dataframe fitting approach from HITRAN.

**Outline**
1.  Load relevant packages
2.  Set working file location: Where do you want the output files to go?
3.  Prints the HITRAN isotopologue ID table for reference because the HITRAN call uses the global isotope id opposed to the Molecule ID + local isotope ID for retrieving the linelist.
4.  Set-up the variables for generating the linelist
*  **tablename**: (str) what do you want the output file to be called
*  **global_isotopes**: (array) array containing the global isotopes you want in the linelist
*  **wave_min**: (float) Minimum linecenter in wavenumbers to be included in the linelist
*  **wave_max**: (float) Maximum linecenter in wavenumbers to be included in the linelist
*  **intensity_cutoff**: (float) Minimum line intensity to be included in the linelist
5.  HITRANlinelist_to_csv function. This gets a linelist from HITRAN and will output a file with the filename = tablename + _HITRAN.csv.  This is just the data that is in hitran.  The second output file is one with the filename = tablename + _initguess.csv.  This takes all available HITRAN data and fills in the blank columns to match the fitting input.  It also makes selections for best variable and will set values to logical values if they aren't in HITRAN.  
* For most parameters if there is not a value for the a specific diluent it will set the initial guess to the air value. 
* For the temperature dependence of nuVC if there is not one available it will be set to 1. 
* If there is no SD_gamma provided it will be calculated using theory. 
* If there is no temperature dependence for n_gamma_2 it will be set to that of gamma0

NOTE:  These assumptions can easily be changed by altering the definition

NOTE:  The line mixing term that the fitting script wants has a subscript with tthe nominal temperatures included in the dataset.  I have been adding these columns by hand to the .csv by copying and pasting.  Code can be updated to do this manually.

