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


param_sweep.py usage
--------------------

The script [`param_sweep.py`](https://github.com/bearecinos/smith_glacier/blob/main/scripts/prepro_stages/03_generate_l_curves_input/param_sweep.py) and the `smith.toml` template found under [`/smith_glacier/scripts/prepro_stages/03_generate_l_curves_input`](https://github.com/bearecinos/smith_glacier/tree/main/scripts/prepro_stages/03_generate_l_curves_input) can generate different `.tomls`, different bash scripts and create new working directories; for each of the above parameters and for any range of parameter values.

The code below it's an example of how to use `param_sweep.py` to generate different `.tomls` for different values of `delta_beta_gnd` (abbreviation: `dbg`), starting from the `smith.toml` template: 

~~~
(fice_tool) $ python param_sweep.py -conf '~/full_path_to/config.ini' -name_toml_template 'smith_template.toml' -target_param 'delta_beta_gnd' -name_sweep 'dbg' -min 1e-07 -max 1e01
~~~

`param_sweep.py` will output to `../scripts/run_experiments/run_lcurves`. It will generate all `.tomls` needed for each parameter value run, between the range specified (-min, -max, inclusive). For this example the folder is called `tomls_delta_beta_gnd` and contains the following:

~~~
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

Additionally, the script creates a new output directory under $OUTPUT_DIR where the inversion output for each `.toml` run will get stored: `~/smith_glacier/output/04_run_inv_lcurves/delta_beta_gnd`

To understand how to run `sweep_delta_beta_gnd.sh` please check the [Running experiments](Running-experiments) docs.


param_sweep_cov.py usage
------------------------