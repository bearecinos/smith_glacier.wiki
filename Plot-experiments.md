>**Important** before running any of the routines describe below, make sure you have the right paths to the input and output directories defined in `setpath.sh` and `config.ini` and that you have activated the right conda environment:

~~~
(base) $ conda activate fice_tools
(fice_tools) $ cd smith_glacier
(fice_tools) $ source setpaths.sh
~~~

To most plotting routines you will have to pass the following arguments:

- `-conf` argument with the path to `config.ini`
- `-toml` argument with the path to the toml configuration
- `-sub_plot_dir` (optional) argument with the path to a sub folder for plots organization.

All scripts will create a directory under the main `smith_glacier` repo directory with the name `plots` where we will store the images.

Plot data input
---------------

This is an example of how to called [`plot_input_data.py`](https://github.com/bearecinos/smith_glacier/blob/main/scripts/plot_stages/plot_input_data.py)
~~~
python plot_input_data.py -conf '/home/brecinos/config_smith_glacier/config.ini' -toml_path '/scratch/local/brecinos/smith_glacier/scripts/run_experiments/run_workflow/itslive_exp_tomls/smith_cloud_complete_std_adjusted_mixoldnew_priors.toml' -sub_plot_dir 'talk_plots/'
~~~


Plot inversion
--------------

This is an example of how to called [`plot_inversion.py`](https://github.com/bearecinos/smith_glacier/blob/main/scripts/plot_stages/plot_inversion.py)

~~~
python plot_inversion.py -conf '/home/brecinos/config_smith_glacier/config.ini' -toml_path '/scratch/local/brecinos/smith_glacier/scripts/run_experiments/run_workflow/itslive_exp_tomls/smith_cloud_complete_std_adjusted_mixoldnew_priors.toml' -sub_plot_dir 'talk_plots/'
~~~

Plot QoI sensitivities 
----------------------

This script [plot_dq_ts.py](https://github.com/bearecinos/smith_glacier/blob/main/scripts/plot_stages/plot_dq_ts.py) requires an extra passing argument: 

- `-n_sens`: the number of time snapshots to plot (only two at the time!), e.g.: `-n_sens 3 14` will plot years 9 and 40. 

~~~
python plot_dq_ts.py -conf '/home/brecinos/config_smith_glacier/config.ini' -toml_path '/scratch/local/brecinos/smith_glacier/scripts/run_experiments/run_workflow/itslive_exp_tomls/smith_cloud_complete_std_adjusted_mixoldnew_priors.toml' -sub_plot_dir 'talk_plots/' -n_sens 3 14
~~~

Plot eigenvectors 
----------------
This script [plot_eigen_info.py](https://github.com/bearecinos/smith_glacier/blob/main/scripts/plot_stages/plot_eigen_info.py) requires an extra passing argument: 

- `-n_eigen`: Number of eigen vectors to plot maximum 4! e.g. `-n_eigen 0 21 101 4999`

~~~
python plot_eigen_info.py -conf '/home/brecinos/config_smith_glacier/config.ini' -toml_path '/scratch/local/brecinos/smith_glacier/scripts/run_experiments/run_workflow/itslive_exp_tomls/smith_cloud_complete_std_adjusted_mixoldnew_priors.toml' -sub_plot_dir 'talk_plots/' -n_eigen 0 21 101 4999
~~~

Plot QoI path 
----------------

This is an example of how to called [`plot_path.py`](https://github.com/bearecinos/smith_glacier/blob/main/scripts/plot_stages/plot_path.py)

~~~
python plot_path.py -conf '/home/brecinos/config_smith_glacier/config.ini' -toml_path '/scratch/local/brecinos/smith_glacier/scripts/run_experiments/run_workflow/itslive_exp_tomls/smith_cloud_complete_std_adjusted_mixoldnew_priors.toml' -sub_plot_dir 'talk_plots/'
~~~
