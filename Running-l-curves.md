>**Important** before running any of the routines describe below, make sure you have the right paths to the input and output directories defined in `setpath.sh` and `config.ini` and that you have activated the right conda environment:

~~~
(base) $ conda activate fice_tools
(fice_tools) $ cd smith_glacier
(fice_tools) $ source setpaths.sh
~~~

Run *l-curve* experiments
-------------------------

All files needed to run the *l-curve* experiments have been generated in the pre-processing stage [`../prepro_stages/03_generate_l_curves_input`](https://github.com/bearecinos/smith_glacier/tree/main/scripts/prepro_stages/03_generate_l_curves_input).
To run a particular experiment go the parameter folder under `../run_experiments/run_lcurves/tomls_*parameter`. 

For example, to run l-curves on the parameter `delta_beta_gnd`, we go to the parameter directory `tomls_delta_beta_gnd`:

~~~
$ cd tomls_delta_beta_gnd
$ ls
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

To run this sensitivity experiment type:
~~~
(fice_tools) $ nohup bash sweep_delta_beta_gnd.sh >/dev/null 2>&1
~~~

The output data will be stored under `../output/04_run_inv_lcurves/` or `../output/04_run_inv_lcurves_cov/` depending on which type of _l-curve_ you are running. For more information see [Configuration files generator for l-curves.](Configuration-files-generator-for-l-curve-experiments)