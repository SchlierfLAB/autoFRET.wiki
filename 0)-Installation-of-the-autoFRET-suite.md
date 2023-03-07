## About autoFRET
The autoFRET Python software package consists of three individual applications for hardware control of single- or multiwell measurements (**pyMULTI**), single-molecule data analysis of raw data (**pyBAT_otf/pyBAT**), and inspection of analysis results (**pyVIZ**).

## Compatibility 
autoFRET was developed and tested on macOS Monterey and Windows 10 and should be executable on most of the systems. The software is not precompiled (in progress) and does therefore require a Python compiler. Using anaconda (https://anaconda.org) as the package manager is highly recommended. 

## Quick install
If you have a Python compiler and Anaconda up and running on your system the easiest way to install all packages is to run "autoinstall.py". Therefore, open the Anaconda Powershell Prompt (or the terminal) and navigate to the software folder. Subsequently, enter:

```bash
$ python autoinstall.py

```

The installer creates automatically a the **pyBATVIZ_ENV** Python environment. Note, that "autoinstall.py" is only compatible to macOS and Windows! If the installer does not work please use the YML-files instead (see below).

## Alternatively creating an environment from .yml files
To help you creating your own anaconda environment we provide two <environment.yml> files for Windows and macOS:

* **Windows_enviroment_Bat_T.yml**
* **Mac_enviroment_Bat_T.yml**

To set up an autoFRET environment simply open the Anaconda Powershell Prompt (or the terminal) and navigate to the requirements folder of the software. Subsequently, enter: 

```bash
$ conda env create --name pyBATVIZ_ENV --file <enviroment.yml>

```
Your new environment has the name “pyBATVIZ_ENV” (can be changed afterwards or while installing from the file). Note that instead of navigating to the file you can give as well a full path as the last statement in the bash command. 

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