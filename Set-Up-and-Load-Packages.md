[Home](Home)

# Set-Up

Code was orginally developed using the [Enthought Canopy python package distribution](https://www.enthought.com/product/canopy/).  However, further development will use [Anaconda](https://www.anaconda.com/).  Code is run using [jupyter notebooks](https://jupyter.org/) (run in jupyter lab).  Any python package distribution should work with the code as long as the dependent packages are installed.

# Main Packages

* [hapi ](https://hitran.org/hapi/)- HITRAN Applied Programming Interface.  There is also a copy in the [repository ](https://gitlab.nist.gov/gitlab/ema3/HAPI-spectral-fitting/tree/master/From%20DataFrame) that contains numba @jit calls that might (still untested) speed up computations.
* hapi_HTP_definition_dataframe - package the integrates the components for the fitting and is developed in this project.  Available in the [repository ](https://gitlab.nist.gov/gitlab/ema3/HAPI-spectral-fitting/tree/master/From%20DataFrame)



# Dependent Packages
This fitting program is not written as a basic package, meaning that there are several dependent packages that need to be installed and called to make the script work. 

There is commonly a delay in the most recent package release available in the enthought package library and that available on through pip install.  The following code will update to the newest release if the package is already installed.

`python -m pip install --upgrade package_name --user`

If the package is not installed then `pip install package_name` will install it.

* [numpy ](https://www.numpy.org/)- python's fundamental scientific computing package
* [pandas ](https://pandas.pydata.org/)- python data structure package 
* [qgrid ](https://github.com/quantopian/qgrid)- provides interactive sorting, filtering, and editing of pandas dataframes in jupyter notebooks.  Make sure to follow the install instructions for both installation and jupyter installation or this won't work.
* os, sys - system variables
* [lmfit ](https://lmfit.github.io/lmfit-py/fitting.html)- non-linear least-squares minimization and curve-fitting for python
* [matplotlib ](https://matplotlib.org/)- python plotting 
* [seaborn ](https://seaborn.pydata.org/)- pretty plotting
* [scipy.fftpack](https://docs.scipy.org/doc/scipy/reference/fftpack.html)- provides fft functionality
* [jupyter lab](https://jupyterlab.readthedocs.io/en/stable/) - web-based user interface for Project Jupyter


