## Example data

Multiwell-plate measurement of a mixture of dsDNA with 9- and 21-bp distance between donor and acceptor &rarr; http://dx.doi.org/10.25532/OPARA-202

Multiwell-plate measurement of the DNA hairpin hpT5 opening and closing dynamics &rarr; http://dx.doi.org/10.25532/OPARA-206

Multiwell-plate measurement of S6 dentauration &rarr; http://dx.doi.org/10.25532/OPARA-209

Multiwell-plate measurement of SSB interaction with ssDNA dT70 and competitive/cooperative interaction of RecA and SSB with ssDNA dT70 &rarr; http://dx.doi.org/10.25532/OPARA-205

Multiwell-plate measurement of CFTR TM3/4 drug screening &rarr; http://dx.doi.org/10.25532/OPARA-207

## Raw data analysis with pyBAT

Raw data analysis with pyBAT. Execute the main analysis file “pyBAT.py” with the active conda environment “pyBATVIZ_ENV” (set as interpreter). Open “File“ in the menue and select “Open file“. Press on the folder icon next to “Drag ht3 File”, navigate to the “DNA_Ruler_DEMO/DNA_Ruler/A01” folder, and select the raw data file “A01_0.ht3”. Press the folder icon next to “Drag first hhd File”, navigate to the requirements folder, and select the IRF file “IRF_L530_EryB_KI_X.hhd“. Press the folder icon next to “Drag second hhd File”, navigate to the requirements folder, and select the IRF file “IRF_L640_ATTO655_KI.hhd“. After the fluorescence decays are loaded, adjust the IRF (grey lines) positions using the plus and minus below the plots. As a next step, press the "DD + DA" button and select the time window (channels) of the donor/acceptor emission after donor excitation using the cross hair in the first panel (in our case channel 50 to 1200). Subsequently, press the "AA" button and define the time window (channels) of the acceptor emission after acceptor excitation in the second panel (in our case channel 1250 to 2500). Before starting the analysis, set the upper inter-photon threshold for burst search to IPT_Burst=0.3 ms, the lower inter-photon time threshold for background estimation to IPT_BG=0.03 and the threshold for the total number of photons to Nph=50. After pressing “Refresh“, around 947 bursts and 509 background regions should be detected in the time trace (lower panel). Finally, press the “Analyze“ button and select the “DNA_Ruler_DEMO/DNA_Ruler” folder.

## Visualization of analyzed data in pyVIZ

Execute the main visualization file “pyVIZ.py” with the active conda environment “pyBATVIZ_ENV” (set as interpreter). Open “File“ in the menue and select “Open file“. Navigate to the “DNA_Ruler_DEMO/DNA_Ruler” folder. After pressing enter, a single well FRET efficiency histogram (grey bars) should appear in the left panel and a 2D FRET efficiency histogram (rainbow colormap) of all analyzed wells should in the right panel. In order to correct the FRET efficiency and display only double labeled molecules, set the correction factors to Alpha=0.0608, Beta=0.0267, and Gamma=0.8426, the stoichiometry filter to 0.25 < S < 0.75, and the ALEX-2CDE filter to 0 < ALEX-2CDE < 15. Press “Refresh”.

## Expected output

During data analysis the console in Python displays the files processed by the CPU cores. All raw data are analyzed, when the run time is displayed in the console. After a successful analysis session each folder contains the two binary files “BData1.bin” and “PData1.bin”. After loading the analyzed data into pyVIZ and applying the corresponding correction factors and filters, the left panel should show a FRET efficiency histogram containing two Gaussian distributions centered around E=0.15 and E=0.8. The right panel should show a 2D FRET efficiency histogram with repeats of the same distribution.

## Expected run time 

On a common desktop computer, the data analysis of the example files should not take longer than 5 minutes. Visualization of the demo data with pyVIZ should take not more than some seconds.