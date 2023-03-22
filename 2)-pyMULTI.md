## About pyMULTI

In the measurement GUI pyMULTI the user can select measurement wells can choose the acquisition time and can save a project description. The purpose of the script is to automatically control the motorized scanning stage (ASR100B120B-E03T3A), to communicate with the TCSPC module (HydraHarp 400), and to save raw data in an organized folder structure.

## Port selection 

Before a measurement can be started the user has to select a port in the following window: 

![Bildschirmfoto 2023-03-15 um 11 03 03](https://user-images.githubusercontent.com/91248594/225275963-03539726-22ba-472f-95c1-0178f41dbe5a.png)

The port selected last is marked with a *. If the desired port is not listed, please check if the device is connected and refresh the list by pressing the refresh button.


## pyMULTI 

The full layout of pyMULTI is shown below: 

![image](https://user-images.githubusercontent.com/91248594/223433641-83124e53-b7c2-488f-b1b3-c35ff816ee4f.png)

The user can select a specific well in the right panel and set it as the "Home" position by pressing "Set home position". Afterward, the stage will be moved to this position when "Home" gets pressed. Selecting a well and pressing "Move to position" afterward will move the stage to the selected position. 
Press and hold the left mouse key to select multiple wells which will be subsequentially measured after "Start measurement" is pressed. 
All output files will be written to a folder specified in "Folder directory" by pressing "Browse" and selecting a directory. For each well, a subfolder is created (e.g. A01, A02, ... ,H10 , H11, H12), and corresponding data is written to it. 

Further settings are: 
- Measurement time: Time at each well in minutes
- Position limits: Limits in which the stage can be moved to prevent potential collisions. Dependent on the specific setup. By default, there are no limits from the software side. 
- Measurement comment: Will create a text file in the measurement folder containing the comment that is typed in by the user




