Welcome to the Pol2ClustersEggChamber wiki!

# Fiji macro

what the macro does: 
from an input hyperstack containing a cropped egg chamber, the macro segments nurse cells nuclei (based on DAPI signal), then individual clusters within each nucleus (based on Pol II signal), and finally computes statistics on clusters. 
It then saves analysis results and processed stacks in a dedicated output folder.

in more detail: 
- segments nuclei using channel 1 (Hoechst), excludes missegmented nuclei and follicle cell nuclei. 
- Crops each nurse cell nucleus into a small z-stack containing all channels, adding an extra channel at the end containing the nucleus mask. Voxels of the mask channel are set to the value of the nucleus ID. Nuclei stacks are saved in an output folder. 
Measures the intensity of a all channels and saves it into spreadsheets. 

![parameters entry](https://github.com/timotheelionnet/Pol2ClustersEggChamber/blob/main/doc/parametersEntry.jpg)
