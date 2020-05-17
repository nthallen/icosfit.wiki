# ICOSfit Support Utilities Reference
## Basic Configuration Tools
* waves_editor
* edit_cell_cfg
* edit_ICOSfit_cfg
* writeetlnbase
## Run Preparation Tools
* *Eng2PT
* rewrite_scans
* etln_fit
  * PTE_gen
  * PTE_hack
  * PTEfixtemp
* fitline
## Viewing Fit Results
* rrfit
* fit_view
* ringview
* rrcompare
* mixlines
* mixlines_multi
## Fit Diagnostics
* diagnose
* dispfix
## Fit Optimization Tools
* [icosfit_optimizer](../icosfit_optimizer): framework for specific optimizers
* [baseline_optimizer](../baseline_optimizer-class): build an optimal baseline file
* epsilon2_optimizer: select the best value of epsilon2 for the fastest fits
* maxiterations_optimizer: select the best value of MaxIterations for the fastest fits
## Tools for Custom Analyses
* rrresid
* icos_resample
* load_waves
* loadscans
* loadscanhdrs
* loadQT
* icosfit_recalculate
* skew_matrix
* voigt3
* waves_used
* readetlnbase