
The code in this repository consist on a mix of Python and shell scripts,
but it requires key dependencies which can be installed following the steps describe in this documentation.

All the required packages should work on any Linux-based system. The code has been tested in **Python 3.8**.

Prerequisites
-------------

- [Anaconda](https://docs.conda.io/en/latest/), [miniconda](https://docs.conda.io/en/latest/miniconda.html) or [mamba](https://mamba.readthedocs.io/en/latest/installation.html#micromamba). 
- [Git](https://git-scm.com/)

> For the tools above please follow the official documentation.

`fenics_ice` installation
-------------------------

This repository depends on [Fenics_ice](https://github.com/EdiGlacUQ/fenics_ice). For the installation of this tool, please follow the instructions below:

Conda installation:
------------------

1. Clone the repository:

~~~
git clone https://github.com/EdiGlacUQ/fenics_ice.git
~~~

3. To install via `Conda` use `install.sh`, this script will install and test FEniCS_ice.
Be sure to set **CONDA_HOME** before installing, and add the line below to your .bashrc:

~~~
export FENICS_ICE_BASE_DIR="/path/to/fenics_ice/repo"
~~~
4. Run `install.sh`

5. Run all serial tests:
~~~
pytest -v --order-scope=module --color=yes
~~~
6. Run all parallel tests:
~~~
mpirun -n 2 pytest -v --order-scope=module --color=yes
~~~

Install via Mamba:
------------------

1. Clone the repository and create `Mamba` environment:
~~~
cd fenics_ice
mamba env create -f environment.yml
pip install -e .
~~~
Make sure the environment "fenics_ice" is activated.

2. Install `tlm_adjoint`:
~~~
git clone https://github.com/EdiGlacUQ/tlm_adjoint.git
cd tlm_adjoint
pip install -e .
~~~
3. Run all serial tests:
~~~
pytest -v --order-scope=module --color=yes
~~~
4. Run all parallel tests::
~~~
mpirun -n 2 pytest -v --order-scope=module --color=yes
~~~
5. Make sure you add to your `.bashrc` a path to the `fenics_ice` repo:
~~~
export FENICS_ICE_BASE_DIR="path/to/fenics_ice"
~~~

`MMGTools` installation
-----------------------
The code also requires a local [MMGTools](http://www.mmgtools.org/) installation to create the adaptive mesh. The best way of installing this extra software is to download the binaries for linux from this [link](http://www.mmgtools.org/mmg-remesher-downloads).

1. Download `mmg-5.5.2-Linux-4.4.0-193-generic-appli.tar.gz`
2. Extract the content and copy `mmg2d_O3` binary file to a `user/local/bin` directory, as this makes it easier to append the program to the conda environment:

~~~
cp mmg2/bin/mmg2d_03 /home/user/bin/.
~~~

3. Make sure this binary file is an executable and has the right permissions:

~~~
chmod +x mmg2d_03
~~~

You can test this by:
~~~
mmg2d_03 -h
~~~

You should be able to see the help of this particular tool. Check the [configuration instructions](https://github.com/bearecinos/smith_glacier/wiki/Usage-and-workflow#configuration-files) for more information on how to link this file to your conda environment.  

Dependencies outside of `fenics_ice` environment
----------------------------------------------

If you don't want to modify your existent `fenics_ice` environment, you can clone it and just add the new dependencies listed below, either by using [conda](https://docs.conda.io/projects/conda/en/latest/index.html), [pip](https://docs.python.org/3/installing/) or mamba.

To clone the environment simply do: 
 
~~~
conda create --name fice_tools --clone fenics_ice
~~~

> **Note:** cloning the environment is not necessary, is just if you want to keep the environments separate.

~~~
(fice_tools)$ pip install affine configobj gmsh==4.8.4 shapely xarray rasterio pyproj joblib toml-cli
~~~

or 

~~~
(fice_tools)$ conda install c conda-forge affine configobj gmsh shapely shapelysmooth xarray rasterio toml-cli
~~~

- Install [salem](https://github.com/fmaussion/salem) library useful for plotting maps and dealing with coordinates. Here we use it to read in `.tiff` ITSLive velocity files into `xarray.Dataset`'s and to add lat and lon contours to the figures.

~~~
(fice_tools)$ pip install git+https://github.com/fmaussion/salem.git
~~~

> If I forgot something please raise an issue!

> If you install with conda shapelysmooth needs to be install via pip 
~~~
(fice_tools)$ pip install shapelysmooth
~~~

Install the `smith_glacier` repo
-------------------------------

Clone the latest repository version:

~~~
git clone git@github.com:bearecinos/smith_glacier.git
~~~

**Don't forget to create an `input_data` and `output` directory after cloning the repository** 

~~~
$ cd smith_glacier
$ mkdir input_data
$ mkdir output
~~~

Click on [Usages-Workflow](Usage-and-workflow) to learn how to run the experiments and how to configure the repository.

