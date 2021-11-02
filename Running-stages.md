Run inversion
-------------

Files needed for the inversion can be found under `~/smith_glacier/scripts/run_stages/run_inversion`

- [`run_inv.sh`](https://github.com/bearecinos/smith_glacier/blob/main/scripts/run_stages/run_inversion/run_inv.sh): is a poorly coded bash script that gathers all the input generated in the preprocessing stages, saves the data in the right input path and executes the `python $FENICS_ICE_BASE_DIR/runs/run_inv.py` command.

- [`smith.toml`](https://github.com/bearecinos/smith_glacier/blob/main/scripts/run_stages/run_inversion/smith.toml): `fenics_ice` configuration file for the inversion run.

> Question? maybe you know a good way around this but I always have to put my global path in the .toml file for [input and output directories](https://github.com/bearecinos/smith_glacier/blob/main/scripts/run_stages/run_inversion/smith.toml#L5-L6) is there a way around this?

~~~
(fice_tool) $ cd $RUN_CONFIG_DIR/run_inversion
(fice_tool) $ nohup bash run_inv.sh | tee log_smith_demo_run.txt & disown
~~~

The `log_smith_demo_run.txt` will store the logging of the run and the output will be stored under `$OUTPUT_DIR/03_run_inv/`

