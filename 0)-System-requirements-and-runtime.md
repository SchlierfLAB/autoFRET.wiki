## System requirements ##

The software package autoFRET was tested on macOS Monterey and Windows 10. The analysis software (pyBAT/pyBAT_otf) requires 8 GB of memory and benefits from modern CPUs. It will run on older systems as well, but the runtime can drastically increase depending on the processor.

## List of nonstandard packages (Python 3.7) ##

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

## Runtime ##
The performance was evaluated on a full 96 well measurement containing roughly 8GB of data.

Systems:

    MacOS: MacBook pro with an M1 pro 8 core CPU and 16GB memory (no SMT)
    Windows: Workstation 1 with an Intel Xeon E3-1270 4 core CPU and 32GB memory (SMT)
    Windows: Workstation 2 with an Intel i7-8700k 6 core CPU and 32GB memory (SMT)

| Tool | MacBook pro | Windows Workstation 1 | Windows Workstation 2 |
|---------------------|-------------|-----------------------|-----------------------|
| pyBAT 1 process | 24 Hours | - | - |
| pyBAT 7 processes | 3 Hours | 13 Hours | - |
| pyBAT 11 processes | - | - | 7.3 Hours |

