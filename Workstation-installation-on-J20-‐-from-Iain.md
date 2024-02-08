Workstation installation
========================
Created Tuesday 16 May 2023

Bluesky github page : <https://nsls-ii.github.io/bluesky>

Following instructions from 'before you begin' section of the Tutorial (<https://nsls-ii.github.io/bluesky/tutorial.html>) to install Bluesky environment on local workstation :



#### Install to /dls/science/users/<fedid>

##### Make directory on /dls/science/users/<fedid>/ for the install
``mkdir /dls/science/users/ewz97849/bluesky-install``

##### Create symlink in home directory
``ln -s /dls/science/users/ewz97849/bluesky-install ~/bluesky-install``

##### Source the latest version of dls python :
``module load python``

##### Create conda environment for the tutoria using path to the newly created (symlinked) directory as prefix :
``conda create --prefix ~/bluesky-install/tutorial "python>=3.5"``
(using --prefix option means that all packages etc are installed to the specified path; the environment name also matches the full path)

##### Activate the new environment
``conda activate /home/ewz97849/bluesky-install/tutorial``

##### Install bluesky stuff
``conda install -c nsls2forge bluesky ophyd databroker matplotlib pyqt=5 ipython``

The packages will all be installed inside the environment (i.e. to (/home/ewz97849/bluesky-install/tutorial) - confirm by checking 'environment location' line in 'conda install' text output.

NB : Disc requirements
~3G for .conda cache
~2.5G for bluesky stuff

(use 'quota -s' to check free space in home directory - the 'space' column is how much of the 'quota' is being used)

### Other useful commands

##### Show all conda environments
conda env list

##### Remove an environment
conda remove --name <name>l --all



### Useful paths

cache containing packages downloaded using Conda :
``~/.conda`` 

Python site-packages default location (this is used if not installing inside a Conda environment) :
``~/.local/lib/python3.7/``

It may be useful to symlink these directories to local disc to avoid running out of space in the home directory and to greatly speed up downloading and accessing bluesky packages. e.g. :

``ln -s /scratch/python-packages/dot-conda ~/.conda``



## Misc. Bluesky related links

#### Ophyd
<https://nsls-ii.github.io/ophyd/index.html>

#### Bluesky
<https://nsls-ii.github.io/bluesky/>

#### Databroker
<https://nsls-ii.github.io/databroker/>

#### Dodal
Ophyd devices (from MX) that might be useful on other beamlines
<https://github.com/DiamondLightSource/dodal>

#### Blue API
<https://github.com/DiamondLightSource/blueapi>

#### I22 Bluesky
<https://github.com/DiamondLightSource/i22-bluesky>

#### Training room test rig info
<https://diamondlightsource.github.io/htss-rig-bluesky/main/index.html>
