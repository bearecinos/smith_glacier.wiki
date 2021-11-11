Meshtools
---------

`meshtools` has become an inner python module that host various useful functions for the pre-procesing stages under [meshtools.py](https://github.com/bearecinos/smith_glacier/blob/main/meshtools/meshtools.py) with no particular order or classification (yet!) but it will be possible to divide this in the future into extra `.py` files or classes.

Data input
----------

To run `fenics_ice` on a real glacier domain we need the following gridded data sets:

- Bed elevation (bed topography)
- Velocity observations
- Ice thickness 
- Surface Mass Balance (SMB)
- B glen, alpha etc.

To generate each of these fields and the model mesh over the study region we use:

- For the bed, thickness and surface elevation we use [BedMachine Antarctica v2.0](https://sites.ps.uci.edu/morlighem/dataproducts/bedmachine-antarctica/)
- For velocity observations we use [ASE Time Series - Ice Velocity](https://nsidc.org/data/nsidc-0545) and [ITSLive Antarctica v2.0](https://its-live.jpl.nasa.gov/)
- The SMB is taken as a constant gridded data set equal to: 0.38 mm s.le.
- For estimating the field for B glen (beta), we use a temperature and elevation data provided by Frank Pattyn (*press comm*, [Frank Pattyn, 2010](http://homepages.ulb.ac.be/~fpattyn/papers/Pattyn2010_EPSL.pdf), `Temperature.mat` and `Z.mat` data sets).

To generate the adaptive mesh we use a combination of Velocity time series from ASE and BedMachine.

All these data sets are stored under: `/exports/csce/datastore/geos/groups/geos_iceocean/brecinos/ice_data/`.

Configuration files
-------------------

- [`setpaths.sh`](https://github.com/bearecinos/smith_glacier/blob/main/setpaths.sh)
    This file was created just to make the navigation around the repository a bit easier and helps to simplify shell routines avoiding large string of paths.


- [`config.ini`](https://github.com/bearecinos/smith_glacier/blob/main/config.ini)
    This file contains all paths to the `input_data` and `output` data sets, filenames, MMGTool, etc, necessary for all the python scripts under `~/smith_glacier/scripts/prepro_stages`.


- `smith.toml`
    This is the `fenics_ice` model configuration file and would change depending on the runing stage of the model. (e.g. inversion, eigendecomposition). For each running stage or experiment we would have a different model configuration. 

Output directory
----------------

Each output directory is label with a number and a string indicating to which processing stage does it belong. e.g. (`01_mesh`, `02_gridded_data`, `03_run_inv`). Each running routine will generate its own output.


Workflow
--------

- [Preprocessing stages](Preprocessing-stages): needed before running `fenics_ice`
  1. [Mesh generation](https://github.com/bearecinos/smith_glacier/wiki/Preprocessing-stages#mesh-generation)
  2. [Gridded data](https://github.com/bearecinos/smith_glacier/wiki/Preprocessing-stages#gridded-datasets)

- [Running stages](Running-stages)
  1. [Run inversion](https://github.com/bearecinos/smith_glacier/wiki/Running-stages#run-inversion)
  2. Run l-curve experiments
  3. Run eigendecomposition
  4. 
