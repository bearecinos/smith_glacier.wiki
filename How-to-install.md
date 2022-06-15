
The code in this repository consist on a mix of Python and shell scripts,
but it requires key dependencies which can be installed following the steps describe in this documentation.

All the required packages should work on any Linux-based system. The code has been tested in **Python 3.8**.

Prerequisites
-------------

- [Anaconda](https://docs.conda.io/en/latest/) or [miniconda](https://docs.conda.io/en/latest/miniconda.html). 
- [Git](https://git-scm.com/)

> For the tools above please follow the official documentation.

`fenics_ice` installation
-------------------------

This repository depends on [Fenics_ice](https://github.com/EdiGlacUQ/fenics_ice). For the installation of this tool, please follow the instructions below:

1. Clone the repository (ssh recommended) 

~~~
$ git clone git@github.com:EdiGlacUQ/fenics_ice.git
$ cd fenics_ice
~~~

2. Run installation script [install.sh](https://github.com/EdiGlacUQ/fenics_ice/blob/main/install.sh). Make sure to modify this [line](https://github.com/EdiGlacUQ/fenics_ice/blob/main/install.sh#L22), in the case that your conda installation is not in your home directory. 

~~~
$ source install.sh
~~~

3. Test your installation by:

~~~
$ conda activate fenics_ice
(fenics_ice)$ pytest .
~~~
or by running the test in parallel: 
~~~
(fenics_ice)$ mpiexec -np 2 pytest .
~~~

4. Make sure you add to your `.bashrc` a path to the `fenics_ice` repo:

~~~
export FENICS_ICE_BASE_DIR="path/to/fenics_ice"
~~~


`fenics_ice` manual installation for Shin server
-------------------------

To use Shin geos server we need to install `fenics_ice` step by step:

1. Make sure you are using the conda installation that comes with Shin. This can be achieve by commenting out from your `.bashrc` any lines that has a conda set up:

~~~
vim .bashrc
~~~

Comment out any of the following lines:

~~~
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
#__conda_setup="$('/exports/csce/datastore/geos/users/brecinos/miniconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
#if [ $? -eq 0 ]; then
#    eval "$__conda_setup"
#else
#    if [ -f "/exports/csce/datastore/geos/users/brecinos/miniconda3/etc/profile.d/conda.sh" ]; then
#        . "/exports/csce/datastore/geos/users/brecinos/miniconda3/etc/profile.d/conda.sh"
#    else
#        export PATH="/exports/csce/datastore/geos/users/brecinos/miniconda3/bin:$PATH"
#    fi
#fi
#unset __conda_setup
# <<< conda initialize <<<
~~~

Now if you do `which conda` you should see:

~~~
brecinos@shin:~$ which conda
/opt/conda/condabin/conda
~~~

2. Create a new variable for your `/tmp/` folder:

~~~
export FENICS_ICE_BASE_DIR="/scratch/local/brecinos/fenics_ice"
export TMPDIR="/scratch/local/brecinos/tmp/"
~~~

3. Exit the entire geos server and log back in, to load the new set up of your `.bashrc`.

4. Go to your `fenics_ice` repo

~~~
cd $FENICS_ICE_BASE_DIR
~~~

5. Modify the environment name in the yml file `environment.yml` via `vim environment.yml`:

~~~
name: fenics_ice_shin
~~~

6. Now we create the environment step by step:

~~~
cd $FENICS_ICE_BASE_DIR

brecinos@shin:~/fenics_ice$ export FENICS_ICE_BASE_DIR="$PWD"
brecinos@shin:~/fenics_ice$ export INSTALL_DIR=$(dirname "$PWD") #parent directory
~~~

7. Create new conda environment, with the new name `fenics_ice_shin`:

~~~
brecinos@shin:~/fenics_ice$ conda env create -f $FENICS_ICE_BASE_DIR/environment.yml
~~~

8. Activate the new environment: 

~~~
conda activate fenics_ice_shin
~~~

9. Go to where the environment is stored, by using conda prefix:
~~~
cd $CONDA_PREFIX
~~~

You should be in this directory: `/scratch/brecinos/.conda/envs/fenics_ice_shin`

10. Make some extra directories to complete the conda set up, copy and paste line by line:
~~~
mkdir -p ./etc/conda/activate.d
mkdir -p ./etc/conda/deactivate.d
touch ./etc/conda/activate.d/env_vars.sh
touch ./etc/conda/deactivate.d/env_vars.sh
echo "export OMP_NUM_THREADS=1" > ./etc/conda/activate.d/env_vars.sh
echo "unset OMP_NUM_THREADS" > ./etc/conda/deactivate.d/env_vars.sh
~~~

11. Back to the installation directory:
~~~
cd $INSTALL_DIR
~~~

12. Point to the conda env your `tlm_adjoint` installation:

~~~
cd $INSTALL_DIR/tlm_adjoint
~~~

13. Point to the conda env your `tlm_adjoint` & `fenics_ice`:

~~~
conda develop $INSTALL_DIR/tlm_adjoint
conda develop $FENICS_ICE_BASE_DIR
~~~

## Notes on conda environments:

After the installation in shin you can keep using your own conda installation and activate the `fenics_ice_shin` environment as a virtualenv.

For this **don't forget to uncomment the conda set up** in your `.bashrc`, exit completely to your local shell and go back in.

Then type the following onto the shell:

~~~
which conda
/scratch/brecinos/.conda/envs/fenics_ice_shin/bin/conda

brecinos@shin:~$ conda info --envs
# conda environments:
#
base           *  /exports/csce/datastore/geos/users/brecinos/miniconda3
fenics_ice        /exports/csce/datastore/geos/users/brecinos/miniconda3/envs/fenics_ice
fice_toolbox      /exports/csce/datastore/geos/users/brecinos/miniconda3/envs/fice_toolbox
ficetools_new     /exports/csce/datastore/geos/users/brecinos/miniconda3/envs/ficetools_new
oggm_env          /exports/csce/datastore/geos/users/brecinos/miniconda3/envs/oggm_env
test_gmsh         /exports/csce/datastore/geos/users/brecinos/miniconda3/envs/test_gmsh
testing_uniconda  /exports/csce/datastore/geos/users/brecinos/miniconda3/envs/testing_uniconda
                  /scratch/brecinos/.conda/envs/fenics_ice_shin
~~~

Now we see the new environment created using the Shin conda installation, we can activate this environment as a python virtualenv by:

~~~
source /scratch/brecinos/.conda/envs/fenics_ice_shin/bin/activate
~~~

To verify that we are using the correct virtualenv, we check the python path: 

~~~
(base) brecinos@shin:~/fenics_ice$ which python
/scratch/brecinos/.conda/envs/fenics_ice_shin/bin/python
~~~

Because we are not using conda to activate the environment we don't see the name in "()". But if we do `conda info --envs`, we see that our new environment is activated by the position of the `*`:

~~~
(base) brecinos@shin:/exports/csce/datastore/geos/users/brecinos/fenics_ice$ conda info --envs
# conda environments:
#
         /exports/csce/datastore/geos/users/brecinos/miniconda3
         /exports/csce/datastore/geos/users/brecinos/miniconda3/envs/fenics_ice
         /exports/csce/datastore/geos/users/brecinos/miniconda3/envs/fice_toolbox
         /exports/csce/datastore/geos/users/brecinos/miniconda3/envs/ficetools_new
         /exports/csce/datastore/geos/users/brecinos/miniconda3/envs/oggm_env
         /exports/csce/datastore/geos/users/brecinos/miniconda3/envs/test_gmsh
         /exports/csce/datastore/geos/users/brecinos/miniconda3/envs/testing_uniconda
base     *  /scratch/brecinos/.conda/envs/fenics_ice_shin
~~~

We also don't need to clone again `fenis_ice` or change our `$FENICS_ICE_BASE_DIR` if a version of the repository is already accessible via shin (same goes for `tlm_adjoint`). Sadly, on shin the other environments installed via our own conda do not work. We can activate them but the tests will fail due to incompatible of binary files from the python dependencies and the difference of OS between shin and bow server.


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

If you don't want to modify your existent `fenics_ice` environment, you can clone it and just add the new dependencies listed below, either by using [conda](https://docs.conda.io/projects/conda/en/latest/index.html) or [pip](https://docs.python.org/3/installing/).

To clone the environment simply do: 
 
~~~
conda create --name fice_tools --clone fenics_ice
~~~

> **Note:** cloning the environment is not necessary, is just if you want to keep the environments separate.

~~~
(fice_tools)$ pip install affine configobj gmsh shapely xarray rasterio pyproj joblib toml-cli
~~~

or 

~~~
(fice_tools)$ conda install c conda-forge affine configobj gmsh shapely xarray rasterio toml-cli
~~~

- Install [salem](https://github.com/fmaussion/salem) library useful for plotting maps and dealing with coordinates. Here we use it to read in `.tiff` ITSLive velocity files into `xarray.Dataset`'s and to add lat and lon contours to the figures.

~~~
(fice_tools)$ pip install git+https://github.com/fmaussion/salem.git
~~~

> If I forgot something please raise an issue!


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

