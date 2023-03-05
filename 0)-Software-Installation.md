## autoFRET Python software package
The autoFRET Python software package consists of three individual applications for hardware control of single- or multiwell measurements (**pyMULTI**), single-molecule data analysis of raw data (**pyBAT_otf/pyBAT**), and inspection of analysis results (**pyVIZ**).

## Compatibility 
autoFRET was developed and tested on macOS Monterey and Windows 10 and should be executable on most of the systems. The software is not precompiled (in progress) and does therefore require a Python compiler. Using anaconda (https://anaconda.org) as the package manager is highly recommended. 

## Quick install
If you have a Python compiler and Anaconda up and running on your system the easiest way to install all packages is to run "autoinstall.py". Therefore, open the Anaconda Powershell Prompt and navigate to the software folder. Subsequently, enter:

```bash
$ python autoinstall.py

```

Note, that "autoinstall.py" is only compatible to macOS and Windows!

## Creating an environment from .yml files
To help you creating your own anaconda environment we provide two environment files for Windows and macOS:

* **Windows_enviroment_Bat_T.yml**
* **Mac_enviroment_Bat_T.yml**

To set up an autoFRET environment simply open the terminal and navigate to the requirements folder of the tool. Subsequently, enter: 

```bash
$ conda env create --name pyBatTreeENV --file <envirnment.yml>

```
Your new environment has the name “pyBatTreeENV” (can be changed afterwards or while installing from the file). Note that instead of navigating to the file you can give as well a full path as the last statement in the bash command. 

## List of required nonstandard packages

•	Numpy (https://numpy.org/doc/stable/index.html)

•	Pandas (https://pandas.pydata.org)

•	Matplotlib (https://matplotlib.org)

•	PyQt (https://www.qt.io)

•	Scipy (https://scipy.org)

•	Cv2 (https://pypi.org/project/opencv-python/)

•	Joblib (https://joblib.readthedocs.io/en/latest/)

## Note
A development of a precompiled version of the suite is still in progress.