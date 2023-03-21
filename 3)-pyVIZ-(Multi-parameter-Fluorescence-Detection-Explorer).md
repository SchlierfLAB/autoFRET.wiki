## About pyVIZ

The software pyVIZ provides a GUI for inspection, visualization and export of analysis results from pyBAT (see 2.1/2.2). Several options are provided for visualizing extracted MFD parameters, _e.g._ 2D histograms for multiwell overviews or scatter plots for cross correlation of two parameters. Additionally, a vast number of filter options like ALEX-2CDE and FRET-2CDE facilitates data interpretation, like _e.g._, the extraction of double-labeled molecules and the identification of conformational dynamics. Furthermore, the application holds the opportunity to export filtered data in CSV-files and plots in SVG and PNG format.

## Quick start guides

### Import data
To import the analyzed data of a full multiwell measurement press “File” and then "Open file" in the GUI menu - alternatively use the hotkeys "Ctrl+O" or "Strg+O". Subsequently, select the parent folder of the measurement containing all sub-folders with BIN-files. For evaluation of a single measurement select "Tools" -> Switch to "Single Well" and open the BIN-files of the measurment folder (_e.g._ of an individual well).

**Note:** The import of larger files can take a few seconds. In Windows the program is sometimes shown as "not responding" but will recover the moment all data is imported. This process should not take longer than 1-2 min.

### pyVIZ layout 

Shown below is the pyVIZ Window with default settings and sample data loaded. 

On the top you can select a figure type with the drop down menu for both the single well view (left) and the multi well view (right). 
A specific single well can be selected with the slider at the bottom. It is also possible to display a selection of single well views with the "Range" option (tick box below the slider). 

https://user-images.githubusercontent.com/58071484/226562446-0fd1af37-77e6-45f4-9f8e-9ed80323bef7.png

![pyVIZ 42](https://user-images.githubusercontent.com/91248594/186896093-39947208-6d5d-46b7-a3df-2cfdc02e1e3a.png)

### pyVIZ Settings Window 

Shown below is the pyVIZ Settings Window with individual boxes for settings (to filter analysis data), histogram binning and correction factors. The respective options are explained in the following sections.

![pyVIZ 47](https://user-images.githubusercontent.com/91248594/186896831-225ff50e-05e5-4b05-95df-deba1f1bfd6e.png)


#### Settings 

| **ALEX-2CDE** | Brightness filter using kernel-density based score ALEX-2CDE as described by Tomov _et al._ 2012. 

| **FRET-2CDE** | FRET fluctuation filter (interconversion dynamics) using kernel-density based score FRET-2CDE as described by Tomov _et al._ 2012. 

| **TGX - TRR** | explain

| **molBright** | explain

| **Tau_D(A)** | Filter for donor lifetime (in ns) in presence of the acceptor fluorophore.

| **Tau_A** | Filter for acceptor lifetime (in ns).

| **S ** | Filters fluorescence bursts by fluorophore stoichiometry, calculated for each burst by dividing the number of photons recorded during donor excitation by the overall number of photons after donor and accceptor laser excitation.

| **TB** | Filters fluorescence bursts by burst duration (in ms). 

| **rGG** | explain

| **rRR** | explain

| **E** | Filters fluorescence bursts by FRET efficiency.

| **N** | Filters fluorescence bursts by total amount of all photons in all channels (both donor and acceptor).

| **NR0** | Filters fluorescence bursts by amount of acceptor photons after acceptor excitation.

| **NR** | Filters fluorescence bursts by amount of acceptor photons after donor excitation.

| **NG** | Filters fluorescence bursts by amount of donor photons after donor excitation.

| **NG + NR** | Filters fluorescence bursts by sum of donor and acceptor photons after donor excitation.

| **NG / NR** | Filters fluorescence bursts by ratio of donor and acceptor photons after donor excitation.

#### Binning 

| **Size** | explain

| **Offset** | explain

#### Correction Factors 

| **Gamma** | Detectión effciency correction factor between donor and acceptor according to Kudryavtsev _et al._, 2012.  

| **Beta** | Corrects for spectral crosstalk, _i.e._ leakage of donor fluorescence to the acceptor channel according to Kudryavtsev _et al._, 2012.  

| **Alpha** | Corrects for direct excitation of the acceptor fluorophore by the donor laser according to Kudryavtsev _et al._, 2012.

| **Delta** | explain

| **g(GG)** | explain

| **g(RR)** | explain

| **BG** | explain

| **BR** | explain

| **BR0** | explain

#### GroupBox 

| **TauD(0)** | Filter for donor lifetime (in ns) in absence of the acceptor fluorophore.

| **Refresh** | Updates all views with the current settings.


### pyVIZ Saving Data

In order to save figures and the data press "Save Data" above the left panel. The window showing up looks like the following: 

![pyVIZ_Save_WIn 50](https://user-images.githubusercontent.com/91248594/186897236-ac0e8024-3937-4a70-bfb0-ec3775bba376.png)

Here you can select if you want to save the data of the current view "Save Current" or if you want to save the data of all views "Save All". Both options will create a single .csv file in a folder to be specified by the user. The "Save RAW" option will save the raw measurement data. Furthermore figures can be saved in .png and .eps format. **Note** that a **single** figure will be saved when "Save Current is selected". If "Save All" is selected a folder will be created and figures for **all** wells will be saved. If you save data you will be ask to enter a name for the settings file as well. The file will be placed in the same folder as the data is saved in. It can later be uploaded with "Tools -> Import Settings" to be used for further analysis. 

With the "Save Data" button on the right panel the current multi well view and data can be saved. 

## References
[1] Tomov, T. E. E. _et al._, "Disentangling Subpopulations in Single-Molecule FRET and ALEX Experiments with Photon Distribution Analysis", Biophys. J. 2012, 102, 1163–1173.

[2] Kudryavtsev, V., _et al._, “Combining MFD and PIE for Accurate Single-Pair Förster Resonance Energy Transfer Measurements”, ChemPhysChem 2012, 12, 1060-1078.

