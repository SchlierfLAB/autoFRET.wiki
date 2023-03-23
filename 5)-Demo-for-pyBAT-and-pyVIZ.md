## Example data

Multiwell-plate measurement of a mixture of dsDNA with 9- and 21-bp distance between donor and acceptor &rarr; http://dx.doi.org/10.25532/OPARA-202

Multiwell-plate measurement of the DNA hairpin hpT5 opening and closing dynamics &rarr; http://dx.doi.org/10.25532/OPARA-206

Multiwell-plate measurement of S6 dentauration &rarr; http://dx.doi.org/10.25532/OPARA-209

Multiwell-plate measurement of SSB interaction with ssDNA dT70 and competitive/cooperative interaction of RecA and SSB with ssDNA dT70 &rarr; http://dx.doi.org/10.25532/OPARA-205

Multiwell-plate measurement of CFTR TM3/4 drug screening &rarr; http://dx.doi.org/10.25532/OPARA-207

## Raw data analysis with pyBAT

Execute the main analysis file “pyBAT.py” with the active conda environment “pyBATVIZ_ENV” (set as interpreter). Open “File“ in the menue and select “Open file“. Press on the folder icon next to “Drag ht3 File”, navigate to a subfolder of a sigle well (e.g., "A01"), and select a raw data (e.g., “A01_0.ht3”). Press the folder icon next to “Drag first hhd File”, navigate to the IRF folder, and select the IRF file “IRF_L530_Reflection_Berta.hhd“. Press the folder icon next to “Drag second hhd File”, and select the IRF file “IRF_L640_Reflection.hhd“. After the fluorescence decays are plotted, adjust the positions of the IRF curves (grey lines) using the plus and minus below the plots. The left IRF edge should match with the left edge of the decay curves. As a next step, press the "DD + DA" button and select the time window (channels) of the donor/acceptor emission after donor excitation using the cross hair in the first panel (e.g., channel 50 to 1200). Subsequently, press the "AA" button and define the time window (channels) of the acceptor emission after acceptor excitation in the second panel (e.g., channel 1250 to 2500). Before starting the analysis, set the upper inter-photon threshold for burst search to IPT_Burst=0.3 ms, the lower inter-photon time threshold for background estimation to IPT_BG=0.03, and the threshold for the total number of photons to Nph=50. After pressing “Refresh“, some hundred bursts and more than 50 background regions should be detected in the time trace (lower panel). Finally, press the “Analyze“ button and select the main folder of the measurement.

## Visualization of analyzed data in pyVIZ

Execute the main visualization file “pyVIZ.py” with the active conda environment “pyBATVIZ_ENV” (set as interpreter). Open “File“ in the menue and select “Open file“. Navigate to the main folder of the measurement and confirm. After the loading time, a single well FRET efficiency histogram (grey bars) should appear in the left panel and a 2D FRET efficiency histogram (rainbow colormap) of all analyzed wells should appear in the right panel. In order to correct the FRET efficiency and display only double labeled molecules, set the appropriate correction factors Alpha, Beta, and Gamma, the stoichiometry filter (e.g., 0.25 < S < 0.75), and the ALEX-2CDE filter (e.g., 0 < ALEX-2CDE < 15). Press “Refresh”.

## Expected output

**pyBAT:** During data analysis the console in Python displays the files processed by the CPU cores. All raw data are analyzed, when the output stops in the console and the run time is displayed. After a successful analysis session each folder contains the two binary files “BData1.bin” and “PData1.bin”.  

**pyVIZ:** After loading the analyzed data into pyVIZ and applying the corresponding correction factors and filters, the left panel should show a corrected FRET efficiency histogram containing only events of double labeled molecules. The right panel should show a corrected 2D FRET efficiency histogram summarizing the events of all wells. With the slider below the left panel, individual histograms can be inspected.

## Expected run time 

The run time was evaluated for a 96 well measurement containing roughly 8GB of data.

Systems:

    MacOS: MacBook pro with an M1 pro 8 core CPU and 16GB memory (no SMT)
    Windows: Workstation 1 with an Intel Xeon E3-1270 4 core CPU and 32GB memory (SMT)
    Windows: Workstation 2 with an Intel i7-8700k 6 core CPU and 32GB memory (SMT)

| Tool | MacBook pro | Windows Workstation 1 | Windows Workstation 2 |
|---------------------|-------------|-----------------------|-----------------------|
| pyBAT 1 process | 24 Hours | - | - |
| pyBAT 7 processes | 3 Hours | 13 Hours | - |
| pyBAT 11 processes | - | - | 7.3 Hours |

The loading of the analyzed data into pyVIZ can take some seconds to a few minutes depending on the accesebility of the data (local or server) and the memory of the computer.