Run inversion
-------------

Files needed for the inversion can be found under `~/smith_glacier/scripts/run_experiments/run_workflow/run_inversion`

- [`run_inv.sh`](https://github.com/bearecinos/smith_glacier/blob/main/scripts/run_experiments/run_workflow/run_inversion/run_inv.sh): is a poorly coded bash script that gathers all the input generated in the preprocessing stages, saves the data in the right input path and executes the `python $FENICS_ICE_BASE_DIR/runs/run_inv.py` command.

- [`smith.toml`](https://github.com/bearecinos/smith_glacier/blob/main/scripts/run_experiments/run_workflow/smith.toml): `fenics_ice` configuration file for the inversion run.

~~~
(fice_tool) $ cd $RUN_CONFIG_DIR/run_inversion
(fice_tool) $ nohup bash run_inv.sh | tee log_smith_demo_run.txt & disown
~~~

> **Note**: To use cloud point data for the optimisation of the cost function add `use_cloud_point_velocities = true` to the `smith.toml` configuration file under the section ``[inversion]`` and make sure you are pointing to the right velocity file under ``[obs]``.
 

The `log_smith_demo_run.txt` stores the logging of the run (in the same folder of the scripts) and the output will be stored under `$OUTPUT_DIR/03_run_inv/`

Run *l-curve* experiments
-------------------------

All files needed to run the *l-curve* experiments are generated in the pre-processing stage [`../prepro_stages/03_generate_l_curves_input`](https://github.com/bearecinos/smith_glacier/tree/main/scripts/prepro_stages/03_generate_l_curves_input).
To run a particular experiment go the parameter folder under `../run_experiments/run_lcurves/run_lcurves/tomls_*parameter`. e.g. for `delta_beta_gnd` we end up with a folder called `tomls_delta_beta_gnd`:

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
(fice_tool) $ nohup bash sweep_delta_beta_gnd.sh & disown
~~~

The output data will be stored under `../output/04_run_inv_lcurves/delta_beta_gnd`