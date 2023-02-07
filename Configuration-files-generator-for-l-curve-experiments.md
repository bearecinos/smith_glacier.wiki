Configuration files (toml's) generator for *l-curve* experiments
----------------------------------------------------------------

The inverse model of `fenics_ice` uses [**L-BFGS**](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.fmin_l_bfgs_b.html#scipy.optimize.fmin_l_bfgs_b) to minimize the cost function (*J<sup>c</sup><sub>mis</sub>*) of the model-observations misfit. Parameters for L-BFGS include but not limited to:

- `max_iter`: Upper limit on L-BFGS iterations (default: 500)
- `ftol`: Stop criterion; decrease in J (default: 1e-8)
- `gtol`: Stop criterion; decrease in dJ (default: 1e-12)
- `delta_lbfgs`: initial theta scaling (off by default)

Additionally, the cost function in `fenics_ice` contain several regularisation terms which can be determined via *l-curve* analysis, we call priors to the following parameters: 

- `gamma-alpha`
- `gamma-beta`
- `delta-aplha`
- `delta-beta`
- `delta-beta-gnd`

To conduct sensitivity experiments on these parameters we need to generate different model configurations (`.tomls`) and different directories to store the inversion output from each prior. 

There are two ways to generate *l-curves* for the different priors:

1. *l-curves* by varying `gamma`'s and `delta`'s over a specific range using [param_sweep.py usage](https://github.com/bearecinos/smith_glacier/blob/main/scripts/prepro_stages/03_generate_l_curves_input/param_sweep.py).
2. *l-curves* by varying the covariance (`C_0`) and length scales (`L`) over a specific range using [param_sweep_cov.py usage](https://github.com/bearecinos/smith_glacier/blob/main/scripts/prepro_stages/03_generate_l_curves_input/param_sweep_cov.py).

Both scripts require toml templates that can be found under [`/smith_glacier/scripts/prepro_stages/03_generate_l_curves_input`](https://github.com/bearecinos/smith_glacier/tree/main/scripts/prepro_stages/03_generate_l_curves_input)

> **Important**: Before running any of the scripts make sure you have the correct input and output directory in the toml templates, you can asure this by running the command: 
> 
> ``source setpaths_in_template_toml.sh``


param_sweep.py usage
--------------------

The script [`param_sweep.py`](https://github.com/bearecinos/smith_glacier/blob/main/scripts/prepro_stages/03_generate_l_curves_input/param_sweep.py) and the `smith.toml` template found under [`/smith_glacier/scripts/prepro_stages/03_generate_l_curves_input`](https://github.com/bearecinos/smith_glacier/tree/main/scripts/prepro_stages/03_generate_l_curves_input) will generate different `.toml`'s, different bash scripts and create new working directories under [`smith_glacier/scripts/run_experiments/run_lcurves/`](https://github.com/bearecinos/smith_glacier/tree/main/scripts/run_experiments/run_lcurves) for each of the prior parameters and for any range of parameter values.

The code below it's an example of how to use `param_sweep.py` to generate different `.toml`'s for different values of `delta_beta_gnd` (abbreviation: `dbg`), using the `smith.toml` file as template: 

~~~
(fice_tools) $ python param_sweep.py -conf '~/full_path_to/config.ini' -name_toml_template 'smith_template.toml' -target_param 'delta_beta_gnd' -name_sweep 'dbg' -min 1e-07 -max 1e01
~~~

`param_sweep.py` will output `.toml` files and a bash script to a working directory located under `../scripts/run_experiments/run_lcurves` and with the name of the variable that we are varying, in this case: `tomls_delta_beta_gnd`. In side this directory, the script will generate a `.toml` for each parameter value of `delta_beta_gnd` in a given range (`-min` 1e-07 `-max` 1e01) and the corresponding bash script to run the inversion stage for each toml.

~~~
cd /smith_glacier/scripts/run_experiments/run_lcurves/tomls_delta_beta_gnd
[ tomls_delta_beta_gnd]$ ls -latr
smith_template_dbg_1e+00.toml
smith_template_dbg_1e-01.toml
smith_template_dbg_1e+01.toml
smith_template_dbg_1e-02.toml
smith_template_dbg_1e-03.toml
smith_template_dbg_1e-04.toml
smith_template_dbg_1e-05.toml
smith_template_dbg_1e-06.toml
smith_template_dbg_1e-07.toml
sweep_delta_beta_gnd.sh
~~~

Additionally, the script will create a new output directory under $OUTPUT_DIR where the workflow output for each `.toml` run will get stored: `~/smith_glacier/output/04_run_inv_lcurves/`

To understand how to run `sweep_delta_beta_gnd.sh` please check the [Running experiments - lcurves](Running-experiments#run-l-curve-experiments) documentation.

param_sweep_cov.py usage
------------------------

This routine works in the same way as the script described above, but modifies the model priors according to a range of **auto-covariance** or a range of auto-covariace **length scale** and uses the `smith_cov.toml` as the template.  

The auto-covariance is given by _C<sub>0</sub>_ and the following formula:

_C<sub>0</sub>_ = 1 / (4 &pi; &gamma; &delta;)

_C<sub>0</sub>_ has a characteristic length scale of:

L = &Sqrt;(&gamma;/&delta;)

The script [param_sweep_cov.py](https://github.com/bearecinos/smith_glacier/blob/main/scripts/prepro_stages/03_generate_l_curves_input/param_sweep_cov.py) require different passing arguments:

- `-conf`: the repository config.ini file path `'~/full_path_to/config.ini'`
- `-name_toml_template`: the toml template `smith_template_cov.toml`
- `-target_param`: the parameter to be swept (e.g. 'beta' or 'alpha')
- `-name_sweep`: acronym to identify this sweep in run_lcurves_inv folder (e.g. 'bl' for beta keeping the covariance constant and varying the length scale)
- `-cov`: middle value for covariance sweep range (e.g for beta 2520.0) if we keep the covariance constant _C<sub>0</sub>_ is kept at this value.
- `-len`: middle value for length scale sweep range (e.g. for beta 560.0) if we keep the length scale constant _L_ is kept at this value.
- `-len_constant`: if added to the command line we keep the length scale constant and vary the auto-covariance.

For example if we want to conduct a sensitivity experiment in beta priors by keeping the auto-covariance constant and varying the length scale we should run the command:

~~~
python param_sweep_cov.py -conf '~/full_path_to/config.ini' -name_toml_template 'smith_template_cov.toml' -target_param 'beta' -name_sweep 'bl' -cov 2520.0 -len 560.0
~~~

And if we want to conduct a sensitivity experiment in beta priors by keeping the length scale and varying the auto-covariance we should run the command:

~~~
python param_sweep_cov.py -conf '~/full_path_to/config.ini' -name_toml_template 'smith_template_cov.toml' -target_param 'beta' -name_sweep 'bc' -cov 2520.0 -len 560.0 -len_constant
~~~

> For more information on the selection values for the auto-covariance and length scale of beta/alpha you can read our notebook on prior's selection: [l_curve_choosing_points.ipynb](https://github.com/bearecinos/smith_notebooks/blob/main/notebooks/l_curves/l_curve_choosing_points.ipynb)

`param_sweep_cov.py` will output `.toml` files and a bash script to a working directory located under `../scripts/run_experiments/run_lcurves` and with the name of the variable that we are varying. 

In the case of keeping the covariance constant and varying the length scale for beta a new folder call: `tomls_beta_bl` will be generated under `../scripts/run_experiments/run_lcurves`. In side this directory we will have a series of `.toml`'s corresponding to the covariance and length scale value used to generate `gamma_beta`, `delta_beta` and `delta_beta_gnd`.

~~~
cd /smith_glacier/scripts/run_experiments/run_lcurves/tomls_beta_bl
[ tomls_beta_bl]$ ls -latr
smith_template_cov_bl_3e-01.toml
smith_template_cov_bl_1e-01.toml
smith_template_cov_bl_9e+00.toml
smith_template_cov_bl_3e+00.toml
smith_template_cov_bl_1e+00.toml
smith_template_cov_bl_8e+01.toml
smith_template_cov_bl_3e+01.toml
sweep_beta_bl.sh
~~~

Additionally, the script will create a new output directory under $OUTPUT_DIR where the workflow output for each `.toml` run will get stored: `~/smith_glacier/output/04_run_inv_lcurves_cov/`

To understand how to run `sweep_beta_bl.sh` please check the [Running experiments - lcurves](Running-experiments#run-l-curve-covariance-experiments) documentation.

