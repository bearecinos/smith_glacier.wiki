Velocity input data
--------------------

There are several ways of generate the velocity input data:

1. Generation of velocity data using the **complete data array**. [`generate_vel_files.py`](https://github.com/bearecinos/smith_glacier/blob/main/scripts/prepro_stages/02_gridded_data/generate_vel_files.py)
2. Generation of velocity data by **subsampling the data array**: [`generate_subsampling_vel_files.py`](https://github.com/bearecinos/smith_glacier/blob/main/scripts/prepro_stages/02_gridded_data/generate_subsampling_vel_files.py)
3. Generation of velocity data by **subsampling the data array and adjusting STDVX and STDVY** with absolute velocity differences between MEaSUREs minus ITSLive. Only available for the ITSLive data product, and it is also possible to output the **complete data set**. [`generate_itslive_std_adjusted.py`](https://github.com/bearecinos/smith_glacier/blob/main/scripts/prepro_stages/02_gridded_data/generate_itslive_std_adjusted.py)
4. Generation of a validation velocity data set from MEaSUREs. 
`generate_measures_test_data.py`  (to be documented)
-----------------------------

Crops satellite velocities for individual years (e.g. 2014) and composite means from different velocity data products to an area extent defined for the Ice streams experiment domain.

Options for the composite velocity mosaic:
- MEaSUREs
- ITSLIVE

Options for the cloud point velocity:
- Measures without filling gaps 2014
- ITSLIVE without filling gaps 2014
- It is possible to enhance the STD velocity error by a factor X, by specifying a `-error_factor`; as default this is equal to one.

The code generates a .h5 file, with the corresponding velocity file suffix, depending on what has been chosen as data: e.g. `*_itslive-comp_itslive-cloud_error-factor-1E+0`

**By default** this script generates a gridded data set with composite velocities (mean 1995-2016) taken from MEaSUREs Antarctica v2.0.
~~~
(fice_tools) $ python generate_vel_files.py -conf '/full_path_to/config.ini'
~~~

The user can choose which product to use for the composite velocities (`'measures'` or `'itslive'`):
 
~~~
(fice_tools) $ python generate_vel_files.py -conf '/full_path_to/config.ini' -composite 'itslive'
~~~

Additionally, cloud point velocities and their uncertainty with no invalid data (no nan's) and for the same product, can be added by adding the argument `-add_cloud_data`:

~~~
(fice_tools) $ python generate_vel_files.py -conf '/full_path_to/config.ini' -composite 'itslive' -add_cloud_data
~~~

In this case the output will be a `.h5` file with the name: `smith_obs_vel_itslive-comp_itslive-cloud_error-factor-1E+0`.

And we can also modify the product error by passing a value to the `-error_factor` argument: 

~~~
(fice_tools) $ python generate_vel_files.py -conf '/full_path_to/config.ini' -composite 'itslive' -add_cloud_data -error_factor 100
~~~

In this case the output will be a `.h5` file with the name: `smith_obs_vel_itslive-comp_itslive-cloud_error-factor-1E+2`.

`generate_subsampling_vel_files.py` usage
-----------------------------------------

This routine is similar as the one described above, but for cloud point velocities the script divides the cloud point data in a *"testing"* and a *"training"* data set. 

Options for the composite velocity mosaic:
- MEaSUREs
- ITSLIVE

Options for the cloud point velocity (this script will always add cloud point data as default):

- Measures without filling gaps 2014
- ITSLIVE without filling gaps 2014
- It is possible to subsample each cloud data set by selecting the top left value of every sub-grid box if a step is specified as argument: `-step 10` as default step is equal to 10.
- It is possible to also enhance the STDVX and STDVY by a factor X, specifying the argument: `-error_factor` as default this is equal to 1.

The code generates two .h5 files, with the corresponding velocity file suffix, depending on what has been chosen for the cloud point data.

For example this command:

~~~
(fice_tools) $ python generate_subsampling_vel_files.py -conf '/full_path_to/config.ini' -composite 'itslive' -step 10
~~~

Will generate two files:

1. `smith_obs_vel_itslive-comp_itslive-cloud_subsample-training-step-1E+1_error-factor-1E+0.h5` 
2. `smith_obs_vel_itslive-comp_itslive-cloud_subsample-test-step-1E+1_error-factor-1E+0.h5`

The `-error-factor` in this case, as is not specified at the command line is the default value equal to 1: `1E+0`.


`generate_itslive_std_adjusted.py` usage
-----------------------------------------

Crops ITSLive velocity data to the Ice streams domain for a mosaic and cloud point data distribution. By default, this script will always use ITSLive data and always provide cloud a cloud point data distribution.

Additionally, the STD of each vel component STDVX and STDVY it's always adjusted with the absolute difference between MEaSUREs 2014 and ITSLive 2014 velocity components.

Options for the composite velocity mosaic:
- ITSLIVE only

Options for the cloud point velocity:
- ITSLIVE 2014.
- ITSLIVE 2014 with STDvx and STDvy adjusted according to the following:
    `np.maxima(vx_err_s, np.abs(vx_s-vx_mi_s))` where `vx_s-vx_mi_s` is the absolute velocity difference between ITslive 2014 and MEaSUREs 2014 (MEaSUREs was interpolated to the itslive grid).
- It is possible to subsample each cloud data set by selecting the top left value of every sub-grid box, if a step is specified as argument: `-step 10` as default step is equal to 0. 

The code generates one or two `.h5` files, with the corresponding velocity file suffix, depending on what has been chosen for the cloud point data.

For example this command:

~~~
(fice_tools) $ python generate_itslive_std_adjusted.py -conf '/full_path_to/config.ini' -step 10
~~~

Will generate two files:

1. `smith_obs_vel_itslive-comp_std-adjusted-cloud_subsample-training_step-1E+1.h5`
2. `smith_obs_vel_itslive-comp_std-adjusted-cloud_subsample-test_step-1E+1.h5`

If there is no subsampling:

~~~
(fice_tools) $ python generate_itslive_std_adjusted.py -conf '/full_path_to/config.ini' -step 0
~~~

3. `smith_obs_vel_itslive-comp_std-adjusted-cloud_subsample-none_step-0E+0.h5`

> **Important**: If you are running this script for the first time and have not preformed the interpolation of MEaSUREs to the ITSLive grid you need to specify the command: `-compute_interpolation`. This will take a while ~ 5 min. 

~~~
(fice_tools) $ python generate_itslive_std_adjusted.py -conf '/full_path_to/config.ini' -compute_interpolation -step 0
~~~
