>**Important** before running any of the routines describe below, make sure you have the right paths to the input and output directories defined in `setpath.sh` and `config.ini` and that you have activated the right conda environment:

~~~
(base) $ conda activate fice_tools
(fice_tools) $ cd smith_glacier
(fice_tools) $ source setpaths.sh
~~~

Run workflow
------------
The workflow can be summarise by the following diagram:

[![](https://mermaid.ink/img/pako:eNq9Vl1r2zAU_SvChT0lm9du0JoQaBubBvaQ4bKXpBTFvrbvKktGkpN2pf9915KTuR9sjLHoyfdI95z7JduPQaZyCKKg1Lyp2PXFSjJapl174IJndyBzjyoJy8l6yqyob3n-XaG0EZt8IGSy1lP2Bdea6wd2hWU1FrAB4fFzUSqNtqoxYzMsCtAgLXKLSt54YrtVjjgBiZl5i7NQmhklNihLtpjFZudYafAxJZiBVUo88-6Atbp33jWYyqNc5gxl01qWc8tZCRK0i-a92--pXdb-sXBh3ZLCYyc1wV2kHURy2MslKNECiwXUlKHH5nQirQAsq6nQwgX35Gm7tS8sG4-nA6F9Xd7Gu7Rf7bwM1h2Ye3TujGRoxN5InLHwRjw0Fs5Ie5_lrOVdQ6dUuw1oQ_UaVFoVFBS4bSMw79r0a_Odd6OIjKX-SzBmsNtwzWuwRPn-ZpdEsrxGapiFZk-bpucDpw6hrm65zj2Kklly2TPEbipipO7mkKm6UQbtmzFnyvS9KlqZuTNXFCFy6dE95WIZa02T1GjV8JJ7thfJf1XzgcI3JdoaGF-rDbBCKP4igj11ukwtjWWXzQw2-Jq74-VZplVXOjfaBOaq5thPLevHtr-_9kHA7vKyAoWIjgq3RsZqdQfRURiGyafT3hxvMbdV9LG5HxVK2rHBHxCdhDtzC3SlbfQ5DEcW7u2YCyxlxDKactBDxcHwedH4MgyPT38revJaNFNC6egouUzOkrNnIZz-MYTuLnltL3Yc_t-Uuzt6UD139w-pOP8btZN_VUsOqhYfVG1xULX0AGrBKKhB02sop3-Ix059FdCrqYZVENFjDgVvhV0FK_lER9uGvrgQ52iVDqKCCwOjgLdWpQ8yCyKrW9gdmiGnP5Dag08_Afc-0OE)](https://mermaid.live/edit#pako:eNq9Vl1r2zAU_SvChT0lm9du0JoQaBubBvaQ4bKXpBTFvrbvKktGkpN2pf9915KTuR9sjLHoyfdI95z7JduPQaZyCKKg1Lyp2PXFSjJapl174IJndyBzjyoJy8l6yqyob3n-XaG0EZt8IGSy1lP2Bdea6wd2hWU1FrAB4fFzUSqNtqoxYzMsCtAgLXKLSt54YrtVjjgBiZl5i7NQmhklNihLtpjFZudYafAxJZiBVUo88-6Atbp33jWYyqNc5gxl01qWc8tZCRK0i-a92--pXdb-sXBh3ZLCYyc1wV2kHURy2MslKNECiwXUlKHH5nQirQAsq6nQwgX35Gm7tS8sG4-nA6F9Xd7Gu7Rf7bwM1h2Ye3TujGRoxN5InLHwRjw0Fs5Ie5_lrOVdQ6dUuw1oQ_UaVFoVFBS4bSMw79r0a_Odd6OIjKX-SzBmsNtwzWuwRPn-ZpdEsrxGapiFZk-bpucDpw6hrm65zj2Kklly2TPEbipipO7mkKm6UQbtmzFnyvS9KlqZuTNXFCFy6dE95WIZa02T1GjV8JJ7thfJf1XzgcI3JdoaGF-rDbBCKP4igj11ukwtjWWXzQw2-Jq74-VZplVXOjfaBOaq5thPLevHtr-_9kHA7vKyAoWIjgq3RsZqdQfRURiGyafT3hxvMbdV9LG5HxVK2rHBHxCdhDtzC3SlbfQ5DEcW7u2YCyxlxDKactBDxcHwedH4MgyPT38revJaNFNC6egouUzOkrNnIZz-MYTuLnltL3Yc_t-Uuzt6UD139w-pOP8btZN_VUsOqhYfVG1xULX0AGrBKKhB02sop3-Ix059FdCrqYZVENFjDgVvhV0FK_lER9uGvrgQ52iVDqKCCwOjgLdWpQ8yCyKrW9gdmiGnP5Dag08_Afc-0OE)

The scripts needed for running the entire workflow can be found under `~/smith_glacier/scripts/run_experiments/run_workflow/`

~~~
cd /smith_glacier/scripts/run_experiments/run_workflow/
[ run_workflow]$ ls -latr

data_products_exp_tomls
itslive_exp_tomls
run_all.sh
run_eigendec.sh
run_errorprop.sh
run_forward.sh
run_inv.sh
run_invsigma.sh
run_sample.sh
~~~

- [`data_products_exp_tomls`](https://github.com/bearecinos/smith_glacier/tree/main/scripts/run_experiments/run_workflow/data_products_exp_tomls): directory containing `.toml`'s for running the smith glacier workflow using different types of velocity input data: MEaSUREs composite, MEaSUREs composite & cloud at the year 2014, ITSLive composite and ITSLive composite & cloud at the year 2014.
- [`itslive_exp_tomls`](https://github.com/bearecinos/smith_glacier/tree/main/scripts/run_experiments/run_workflow/itslive_exp_tomls): directory containing `.toml`'s for running the smith glacier workflow using different versions of the ITSLive 2014 data product: Subsampling the ITSLive 2014 data set, adjusting the STDVX and STDVY, etc.

**Notes on efficiency and output reduction**
--------------------------------------------
The problem with the `Fenics_ice` workflow is that it can be very slow and output large amounts of data not needed for the entire workflow. We recommend adding the following filters to the `.toml` configuration file:

- At the [io] section:
  - `write_diagnostics = false`
  - `log_level = "error"`
  - `output_var_format = "xml"`

- At the [time] section:
  - `save_frequency = 0`

- At the [eigendec] section:
  - `num_eig = 5000`
  - `test_ed = false`

These settings will reduce significantly the computation time and the amount of GB produced on each workflow. Try to keep the eigenvalues below 5000 and the entire workflow should be finish within a day. 

> The disadvantage of these settings is that the logging file outputs less information and that there are no paraview files to quickly inspect the data.

**Notes on `run_name` and `phase_suffix`**
------------------------------------------

Make sure that if you are running a specific configuration, you add the correct `run_name` and `phase_suffix` to the `.toml` file. 

To ensure that a full workflow run under the same configuration can run without problems, a `phase_suffix` should be added to all stages: [inversion], [time], [eigendec], [errorprop], [invsigma], [sample]. 

For example, if you want to run a workflow where the configuration uses ITSLive cloud point velocities, subsample every 10 steps and with STDVX and STDVY adjusted; a `phase_suffix = '_subsample_step_1E+1_std_adjusted_'` and `run_name = "smith_itslive_exp"` where `step_1E+1` indicates the step of the subsampling, which in this case will be 10.

For more examples look at the `.toml`'s under [`/smith_glacier/scripts/run_experiments/run_workflow/itslive_exp_tomls/`](https://github.com/bearecinos/smith_glacier/tree/main/scripts/run_experiments/run_workflow/itslive_exp_tomls).

**Run the entire workflow all at once**
---------------------------------------

- [run_all.sh](https://github.com/bearecinos/smith_glacier/blob/main/scripts/run_experiments/run_workflow/run_all.sh)

To run any of the bash scripts you need to pass two key variables:
1. The number of cores e.g. 24
2. A `.toml` file and/or the full path to the toml (e.g. `itslive_exp_tomls/smith_cloud_subsampling_std_adjusted.toml`) 

~~~
cd smith_glacier/scripts/run_experiments/run_workflow/
[ run_workflow]$ nohup bash run_all.sh 24 /path_to_desire_toml/file.toml | tee log_runall.txt & disown
~~~

**Run workflow step by step**
-----------------------------

For this you need to follow the same command line syntax's as with `run_all.sh`:
1. The number of cores e.g. 24
2. A `.toml` file and/or the full path to the toml (e.g. `itslive_exp_tomls/smith_cloud_subsampling_std_adjusted.toml`) 

~~~
cd smith_glacier/scripts/run_experiments/run_workflow/
[ run_workflow]$ nohup bash run_inversion.sh 24 /path_to_desire_toml/file.toml | tee log_run_inversion.txt & disown
~~~

- [run_inv.sh](https://github.com/bearecinos/smith_glacier/blob/main/scripts/run_experiments/run_workflow/run_inv.sh)
- [run_forward.sh](https://github.com/bearecinos/smith_glacier/blob/main/scripts/run_experiments/run_workflow/run_forward.sh)
- [run_eigendec.sh](https://github.com/bearecinos/smith_glacier/blob/main/scripts/run_experiments/run_workflow/run_eigendec.sh)
- [run_errorprop.sh](https://github.com/bearecinos/smith_glacier/blob/main/scripts/run_experiments/run_workflow/run_errorprop.sh)
- [run_invsigma.sh](https://github.com/bearecinos/smith_glacier/blob/main/scripts/run_experiments/run_workflow/run_invsigma.sh)
- [run_sample.sh](https://github.com/bearecinos/smith_glacier/blob/main/scripts/run_experiments/run_workflow/run_sample.sh)

> **Important note**: To use cloud point data for the optimisation of the cost function add `use_cloud_point_velocities = true` to the `.toml` configuration file under the section ``[inversion]`` and make sure you are pointing to the right velocity file under ``[obs]``.
 
The `log.txt` stores the logging of the run (in the same folder of the running scripts) and the output will be stored under `$OUTPUT_DIR/03_run_inv/`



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
(fice_tools) $ nohup bash sweep_delta_beta_gnd.sh & disown
~~~

The output data will be stored under `../output/04_run_inv_lcurves/delta_beta_gnd`