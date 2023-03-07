## About autoFRET
The autoFRET Python software package consists of three individual applications for hardware control of single- or multiwell measurements (**pyMULTI**), single-molecule data analysis of raw data (**pyBAT_otf/pyBAT**), and inspection of analysis results (**pyVIZ**).

## Compatibility 
autoFRET was developed and tested on macOS Monterey and Windows 10 and should be executable on most of the systems. The software is not precompiled (in progress) and does therefore require a Python compiler. Using anaconda (https://anaconda.org) as the package manager is highly recommended. 

## Quick install
If you have a Python compiler and Anaconda up and running on your measurement and analysis PC the easiest way to install all packages is to run "autoinstallMULTI.py" on the measurement and "autoinstallBATVIZ.py" on the analysis device, respectively. Therefore, open the Anaconda Powershell Prompt (or the terminal) and navigate to the software folder. Subsequently, enter:

```bash
$ python autoinstallMULTI.py

```
or

```bash
$ python autoinstallBATVIZ.py

```

Both installer create automatically a Python environment, pyMULTI_ENV and pyBATVIZ_ENV, respectively. Note, that the installer was only tested on macOS and Windows! Please use the YML-files instead (see below) if the installer fails.

## Creating an environment from YML-file
To help you creating your own anaconda environment we provide a <environment.yml> file:

* **pyBATVIZ_ENV.yml**

To set up an autoFRET environment simply open the Anaconda Powershell Prompt (or the terminal) and navigate to the requirements folder of the software. Subsequently, enter: 

```bash
$ conda env create --name pyBATVIZ_ENV --file <enviroment.yml>

```
Your new environment has the name “pyBATVIZ_ENV” (can be changed afterwards or while installing from the file). Note that instead of navigating to the file you can give as well a full path as the last statement in the bash command. 

## Install pyMULTI

If you have already successfully installed all required libraries for pyBAT and pyVIZ using the autoinstaller.py or one of the provided .yml files you can install the remaining libraries required by pyMULTI manually. To do so open the terminal (MacOS) or the Conda CMD prompt (Windows), activate the beforehand created environment, and subsequentially install the below-listed libraries. 

Example: 

```bash 
conda install -c anaconda pyserial
```

Additional required libraries: 

- pyserial (https://anaconda.org/anaconda/pyserial)

- zaber-motion (https://anaconda.org/conda-forge/zaber-motion) 


If you want to create a virtual environment to just use pyMULTI (e.g. on a dedicated measurement system) you can use the provided autoinstallMULTI.py script or install all required libraries from the Zaber_ENV.yml file provided in the requirements folder. To do so open the terminal (MacOS) or the Conda CMD prompt (Windows) and type the following command while your working directory is the requirements folder: 

```bash
$ conda env create --name pyMULTI_ENV --file Zaber_ENV.yml
```


## List of required nonstandard packages

•	Numpy (https://numpy.org/doc/stable/index.html)

•	Pandas (https://pandas.pydata.org)

•	PyQt (https://www.qt.io)

•	Watchdog (https://github.com/gorakhargosh/watchdog)

•	Numba (https://numba.pydata.org)

•	Scipy (https://scipy.org)

•	Matplotlib (https://matplotlib.org)

•	Joblib (https://joblib.readthedocs.io/en/latest/)

•	Cv2 (https://pypi.org/project/opencv-python/)

•	Joblib (https://joblib.readthedocs.io/en/latest/)

•	Zaber Motion Library (https://gitlab.com/ZaberTech/zaber-motion-lib)

•	pySerial (https://github.com/pyserial/pyserial)