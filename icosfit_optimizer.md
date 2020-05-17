# icosfit_optimizer class
This class provides a framework for optimizing icosfit configurations. The basic approach for using all of the optimizers derived from this class is:

- Create a basic configuration, e.g. via fitline, specifying some limited number of scans to use as a test case.
- Create an optimizer object
- Select the first configuration, run icosfit over the test region and add the results to the optimizer object
- The results are displayed with application-specific menu items

The user interface displayed allows the user to directly compare fit outputs from any two runs including:
- any fit parameters that are allowed to float
- chi^2: a measure of the quality of the fit
- iterations: a measure of how long it took the fit to run
- nfev: number of function evaluations, another measure of how long the fit took to run
