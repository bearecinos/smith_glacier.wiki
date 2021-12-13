Run inversion
-------------

Files needed for the inversion can be found under `~/smith_glacier/scripts/run_stages/run_inversion`

- [`run_inv.sh`](https://github.com/bearecinos/smith_glacier/blob/main/scripts/run_stages/run_inversion/run_inv.sh): is a poorly coded bash script that gathers all the input generated in the preprocessing stages, saves the data in the right input path and executes the `python $FENICS_ICE_BASE_DIR/runs/run_inv.py` command.

- [`smith.toml`](https://github.com/bearecinos/smith_glacier/blob/main/scripts/run_stages/run_inversion/smith.toml): `fenics_ice` configuration file for the inversion run.

~~~
(fice_tool) $ cd $RUN_CONFIG_DIR/run_inversion
(fice_tool) $ nohup bash run_inv.sh | tee log_smith_demo_run.txt & disown
~~~

> **Note**: To use cloud point data for the optimisation of the cost function add `use_cloud_point_velocities = true` to the `smith.toml` configuration file under the section ``[inversion]`` and make sure you are pointing to the right velocity file under ``[obs]``.
 

The `log_smith_demo_run.txt` stores the logging of the run (in the same folder of the scripts) and the output will be stored under `$OUTPUT_DIR/03_run_inv/`

Run *l-curve* experiments
-------------------------

All files needed to run *l-curve* experiments get generated in the pre-processing stage under [`/smith_glacier/scripts/prepro_stages/03_generate_l_curves_input`](https://github.com/bearecinos/smith_glacier/tree/main/scripts/prepro_stages/03_generate_l_curves_input)
