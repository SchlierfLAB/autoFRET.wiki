## About pyMULTI

The measurement GUI pyMULTI, the user can select measurement wells, can choose the acquisition, and can save a project description. The purpose of the script is to automatically control the motorized scanning stage (ASR100B120B-E03T3A), to communicate with the TCSPC module (HydraHarp 400) and to save raw data in an organized folder structure.

## Installation

If you have already successfully installed all required libraries for pyBAT and pyVIZ using the autoinstaller.py or one of the provided .yml files you can install the remaining libraries required by pyMULTI manually. To do so open the terminal (MacOS) or the Conda CMD prompt (Windows), activate the beforehand created environment, and subsequentially install the below-listed libraries. 

Example: 

```bash 
conda install -c anaconda pyserial
```

Additional required libraries: 

- pyserial (https://anaconda.org/anaconda/pyserial)

- zaber-motion (https://anaconda.org/conda-forge/zaber-motion) 


If you with to create a virtual environment to just use pyMULTI you can install all required libraries from the Zaber_ENV.yml file provided in the requirements folder. To do so open the terminal (MacOS) or the Conda CMD prompt (Windows) and type the following command while your working directory is the requirements folder: 

```bash
$ conda env create --name pyBATVIZ_ENV --file Zaber_ENV.yml
```



