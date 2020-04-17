[Home](Home)

# Class Definition

`Edit_Fit_Param_Files(base_linelist_file, param_linelist_file, new_base_linelist_file = None, new_param_linelist_file = None)`

## Inputs
**base_linelist_file**: (str) This is the name of the .csv file containing the baseline parameters generated in format specified in the generate fit parameters class. 

**param_linelist_file**: (str) This is the name of the .csv file containing the linelist parameters generated in format specified in the generate fit parameters class. 

**new_base_linelist_file** (opt): (str) This is the name of the to save the baseline param list as after editing.  IF the value is None (default) then it will edit the input.  

**new_param_linelist_file** (opt): (str) This is the name of the to save the linelist param list as after editing.  IF the value is None (default) then it will edit the input.  

# Class Functions

## Edit Baseline Parameter List
`baseline_widget = edit_files.edit_generated_baselist()`

This function uses qgrid to open the base linelist file as a gui editable, sortable, filterable, dataframe in the jupyter notebook.  Caveats are make sure you save the edits (different function) and if you filter you must unfilter or it will delete those line from the parameter list.

## Save Editted Baseline Parameter List

`edit_files.save_editted_baselist(baseline_widget)`

This function saves the edited baseline parameter list to a .csv file. 

## Edit Line list Parameter List
`param_widget= edit_files.edit_generated_paramlist()`

This function uses qgrid to open the line list parameter file as a gui editable, sortable, filterable, dataframe in the jupyter notebook.  Caveats are make sure you save the edits (different function) and if you filter you must unfilter or it will delete those line from the parameter list.

## Save Edited Line list Parameter List

`edit_files.save_editted_paramlist(param_widget)`

This function saves the edited line list parameter list to a .csv file. 







