Meshtools
---------

`meshtools` has become an inner python module that host various useful functions for the pre-processing stages under [meshtools.py](https://github.com/bearecinos/smith_glacier/blob/main/meshtools/meshtools.py) with no particular order or classification (yet!) but it we need to divide this in the future into extra `.py` files or classes.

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
- For mesh generation and model runs, we use a combination of satellite-based ice velocity products:
  - [ASE Time Series - Ice Velocity](https://nsidc.org/data/nsidc-0545) are use for the adaptive mesh generation.
  - [MEaSUREs v2.0](https://nsidc.org/sites/nsidc.org/files/NSIDC-0484-V002-UserGuide.pdf)  composite mean of velocities (1995-2016) is used to **initialize alpha** and define **boundary conditions**. As default, we also compute the **inversion** by using this product.
  - Additionally, we combine **ASE 2010** and [ITSLive Antarctica v2.0](https://its-live.jpl.nasa.gov/) **2011** to form could point velocity data and use this data set for the inversion only. To use this option in the inversion, add the parameter `use_cloud_point_velocities = true` under the section ``[inversion]``, of the `.toml` configuration file.
- The SMB is taken as constant, a gridded data set equal to: 0.38 mm s.le.
- For estimating the initial guess of B glen (beta), we use temperature and elevation data provided by Frank Pattyn (*press comm*, [Frank Pattyn, 2010](http://homepages.ulb.ac.be/~fpattyn/papers/Pattyn2010_EPSL.pdf), `Temperature.mat` and `Z.mat` data sets).

All these data sets are stored under: `/exports/csce/datastore/geos/groups/geos_iceocean/brecinos/ice_data/`.

Configuration files
-------------------

- [`setpaths.sh`](https://github.com/bearecinos/smith_glacier/blob/main/setpaths.sh)
    This file was created just to make the navigation around the repository a bit easier and helps to simplify shell routines avoiding large string of paths. Make sure you configure `setpaths.sh` correctly and then run:

~~~
(fice_tool) $ cd smith_glacier
(fice_tool) $ source setpaths.sh
~~~

- [`config.ini`](https://github.com/bearecinos/smith_glacier/blob/main/config.ini)
    This file contains all paths to the main repo directory, `input_data` and `output` directories, filenames, MMGTool, etc. Basically all necessary paths to the data needed to run any python scripts under `~/smith_glacier/scripts/prepro_stages`. Make sure you change this file according to your own directory set up, especially the [main_path](https://github.com/bearecinos/smith_glacier/blob/main/config.ini#L3) attribute. 

> Once you have set up your own `config.ini`, you can pass this file to any python script in the pre-processing or plotting stages (`-conf 'path_to_config/config.ini'`). If you wish to make contributions to the smith glacier repository make sure you modify a copy of the file and store it else where, so you avoid conflicts when merging new changes to the repository.

- `smith.toml`
    This is `fenics_ice` model configuration file and would change depending on the model experiment and the running stage of the workflow. (e.g. inversion, eigendecomposition). For each running stage or experiment we would have a different model configuration. 

Output directory
----------------

Each output directory is label with a number and a string, indicating to which processing stage does the directory belongs. e.g. (`01_mesh`, `02_gridded_data`, `03_run_inv`). Each running routine will generate its own output.


Workflow
--------

- [Preprocessing stages](Preprocessing-stages): needed before running `fenics_ice`
  1. [Mesh generation](https://github.com/bearecinos/smith_glacier/wiki/Preprocessing-stages#mesh-generation)
  2. [Gridded data](https://github.com/bearecinos/smith_glacier/wiki/Preprocessing-stages#gridded-datasets)
  3. [Configuration files generator for l-curve experiments](https://github.com/bearecinos/smith_glacier/wiki/Preprocessing-stages#configuration-tomls-files-generator-for-l-curve-experiments)

- [Running stages](Running-stages)
  1. [Run inversion](https://github.com/bearecinos/smith_glacier/wiki/Running-stages#run-inversion)
  2. [Run l-curve experiments](https://github.com/bearecinos/smith_glacier/wiki/Running-stages#run-l-curve-experiments)
  3. Run eigendecomposition
  4. 
