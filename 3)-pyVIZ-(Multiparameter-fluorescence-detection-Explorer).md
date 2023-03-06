# Multi Well FRET measurement evaluation tool

## **About pyVIZ**

pyVIZ is the third part of the autoFRET software suite. Install information can be found on the main page (pyBAT page). The auto installer and .yml files are suitable for pyBAT and pyVIZ.

## Importing Data 

To import data press "File -> Open Folder" (shortcut: command o ; Strg o) and select a measurement folder containing the .ht3 raw measurement and .bin analyze files. For evaluation of a single measurement select "Tools -> Switch to single Well".

**Note:** The import of larger files can take a few seconds. In Windows the program is sometimes shown as "not responding" but will recover the moment all data is imported. Please be patient ;) (but not for longer then a minute :D). 

## pyVIZ layout 

![pyVIZ 42](https://user-images.githubusercontent.com/91248594/186896093-39947208-6d5d-46b7-a3df-2cfdc02e1e3a.png)

Shown is the pyVIZ Window with default settings and sample data loaded. 

On the top you can select a figure type with the drop down menu for both the single well view (left) and the multi well view (right). 
A specific single well can be selected with the slider at the bottom. It is also possible to display a selection of single well views with the "Range" option (tick box below the slider). 

## pyVIZ Settings Window 

![pyVIZ 47](https://user-images.githubusercontent.com/91248594/186896831-225ff50e-05e5-4b05-95df-deba1f1bfd6e.png)


#### Settings 

| **ALEX-2CDE** | explain

2 | FRET-2CDE | explain 

3 | TGX - TRR | explain

4 | molBright | explain

5 | Tau_D(A) | explain 

6 | Tau_A | explain

7 | S | explain

8 | TB | explain 

9 | rgg | explain

10 | rRR | explain

11 | rRR | explain

12 | E | explain

13 | N | explain

14 | NR0 | explain

15 | NR | explain

17 | NG | explain

18 | NG + NR | explain

19 | NG / NR | explain

#### Binning 

20 | Size | explain

21 | Offset | explain

#### Correction Factors 

22 | Gamma | explain

23 | Beta | explain

24 | Alpha | explain

25 | Delta | explain

26 | g(GG) | explain

27 | g(RR) | explain

28 | BG | explain

29 | BR | explain

30 | BR0 | explain

#### GroupBox 

31 | TauD(0) | explain

33 | Refresh | Updates all views with the current settings


## pyVIZ Saving Data

In order to save figures and the data press "Save Data" above the left panel. The window showing up looks like the following: 

![pyVIZ_Save_WIn 50](https://user-images.githubusercontent.com/91248594/186897236-ac0e8024-3937-4a70-bfb0-ec3775bba376.png)


Here you can select if you want to save the data of the current view "Save Current" or if you want to save the data of all views "Save All". Both options will create a single .csv file in a folder to be specified by the user. The "Save RAW" option will save the raw measurement data. Furthermore figures can be saved in .png and .eps format. **Note** that a **single** figure will be saved when "Save Current is selected". If "Save All" is selected a folder will be created and figures for **all** wells will be saved. If you save data you will be ask to enter a name for the settings file as well. The file will be placed in the same folder as the data is saved in. It can later be uploaded with "Tools -> Import Settings" to be used for further analysis. 

With the "Save Data" button on the right panel the current multi well view and data can be saved. 
