# FRET Data Analysis python

## About FRET Data Analysis 
FRET Data Analysis is a Python-based software that allows the user to visualize his own Förster Resonance Energy Transfer (FRET) data and extract the relevant information of the bursts. The software is capable of analyzing and visualizing multi-well FRET measurements. The program is parallelized to decrease analysis times. 

## Compatibility 
This software was developed and tested on macOS Monterey and Windows 10. Still it is expected to be executable on most systems. The software is not precompiled and does therefore require a python compiler. Using anaconda (https://anaconda.org) as the package manager his highly recommended. 

## Installing FRET Data Analysis

Note: A precompiled version of the whole program is work in progress.

### Quick install
If you have a python compiler and Anaconda installed on your system the easiest way to install all packages is to just run the autoinstall.py file. Note that this script is in an early development state and my not compile. It is furthermore only compatible with macOS and Windows. 

### Create an environment from .yml files
To help you creating your own anaconda environment we provide two environment files (Windows and Mac). To set up a FRET Data Analysis environment simply open the terminal and navigate to the requirements folder of the tool. After just enter: 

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