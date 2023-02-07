Ficetools
---------

`ficetools` has become an inner python module that host various useful functions for the pre-processing stages, handling files and plotting routines. The functions are distributed over different python scripts labeled according to their usage:

-  `__init__.py`
- `backend.py` : Organises fenics and tlm_adjoing imports
- `graphics.py` : A set of tools for plotting input data and all the experiments results from fenics_ice
- `mesh.py` : A set of tools for mesh generation.
- `utils_funcs.py` : Useful functions to organised data, compute vertex for fenic_ice parameters, and other useful functions that did not fit in any other module. 
- `velocity.py` : A set of tools for the generation of velocity input data over a specific domain and for dividing the velocity data into testing and training sets.


Data input
----------

To run `fenics_ice` on a real glacier domain we need the following gridded data sets:

- Bed elevation (bed topography)
- Velocity observations
- Ice thickness 
- Surface Mass Balance (SMB)
- B glen, alpha initial guess etc.

To generate each of these fields and the model mesh over the study region we use:

- For the bed, thickness and surface elevation, we use [BedMachine Antarctica v2.0](https://sites.ps.uci.edu/morlighem/dataproducts/bedmachine-antarctica/)
- For mesh generation and model runs, we use a combination of satellite-based ice velocity products.
  - [ASE Time Series - Ice Velocity](https://nsidc.org/data/nsidc-0545) are use for the adaptive mesh generation.
  - [MEaSUREs v2.0](https://nsidc.org/sites/nsidc.org/files/NSIDC-0484-V002-UserGuide.pdf) 
  - [ITSLive Antarctica v2.0](https://its-live.jpl.nasa.gov/)
- The SMB is taken as constant, a gridded data set equal to: 0.38 mm s.le.
- The initial guess of the sliding parameter is also a constant and set to 15 _m<sup>-1/6</sup>_ _yr<sup>1/6<sup>_ _Pa<sup>1/2<sup>_.
- For estimating the initial guess of B glen (beta), we use temperature and elevation data provided by Frank Pattyn (*press comm*, [Frank Pattyn, 2010](http://homepages.ulb.ac.be/~fpattyn/papers/Pattyn2010_EPSL.pdf), `Temperature.mat` and `Z.mat` data sets).

The input data already crop to the Ice streams domain can be found under this [link]().

Configuration files
-------------------

- [`setpaths.sh`](https://github.com/bearecinos/smith_glacier/blob/main/setpaths.sh)
    This file was created just to make the navigation around the repository a bit easier and helps to simplify shell routines avoiding large string of paths, also defines the user paths for the toml's working directories. Make sure you configure `setpaths.sh` correctly and run:

~~~
(fice_tools) $ cd smith_glacier
(fice_tools) $ source setpaths.sh
~~~

- [`config.ini`](https://github.com/bearecinos/smith_glacier/blob/main/config.ini)
    This file contains all paths to the main repo directory, `input_data` and `output` directories, filenames, MMGTool, etc. Basically all necessary paths to the data needed to run all the preprocessing task; python scripts under `~/smith_glacier/scripts/prepro_stages`. Make sure you change this file according to your own directory set up, especially the [main_path](https://github.com/bearecinos/smith_glacier/blob/main/config.ini#L3) attribute. 

> Once you have set up your own `config.ini` and `setpaths.sh`, you can pass this file to any python script in the pre-processing or plotting stages (`-conf 'path_to_config/config.ini'`). If you wish to make contributions to the smith glacier repository make sure you modify a copy of the file and store it else where, so you avoid conflicts when merging new changes to the repository.

- `smith.toml`
    This is the `fenics_ice` model configuration file and would change depending on the model experiment and the running stage of the workflow. For each running stage or experiment we would have a different model configuration. Several examples of a toml can be found in:  `/smith_glacier/scripts/run_experiments/run_workflow/data_products_exp_tomls`

Output directory
----------------

Each output directory is label with a number and a string, indicating to which processing stage (or experiment) does the directory belongs. e.g. (`01_mesh`, `02_gridded_data`, `03_run_inv`).  

Workflow
--------

- [Preprocessing stages](Preprocessing-stages): needed before running `fenics_ice`
  1. [Mesh generation](https://github.com/bearecinos/smith_glacier/wiki/Preprocessing-stages#mesh-generation)
  2. [Gridded data and velocity files generation](https://github.com/bearecinos/smith_glacier/wiki/Preprocessing-stages#gridded-datasets)
  
  - Extra scripts for l-curve experiments and analysing differences between MEaSUREs and ITS_LIVE data
  3. [Configuration files generator for l-curve experiments](https://github.com/bearecinos/smith_glacier/wiki/Preprocessing-stages#configuration-tomls-files-generator-for-l-curve-experiments)
  4. Scripts to analise velocity data.

- [Running experiments](Running-experiments)
  - [Run workflow]()
    1. [Run inversion](https://github.com/bearecinos/smith_glacier/wiki/Running-experiments#run-inversion)
    2. [Run forward](https://github.com/bearecinos/smith_glacier/wiki/Running-experiments#run-forward)
    3. [Run eigendecomposition](https://github.com/bearecinos/smith_glacier/wiki/Running-experiments#run-eigendecomposition)
    4. [Run error propagation](https://github.com/bearecinos/smith_glacier/wiki/Running-experiments#run-error-propagation)
    5. [Run inversion sigma](https://github.com/bearecinos/smith_glacier/wiki/Running-experiments#run-inversion-sigma)
    6. [Run inversion sampling](https://github.com/bearecinos/smith_glacier/wiki/Running-experiments#run-sampling)
  - [Run l-curve experiments](https://github.com/bearecinos/smith_glacier/wiki/Running-experiments#run-l-curve-experiments)

