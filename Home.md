Welcome to the Pol2ClustersEggChamber wiki!

# Data Preparation
make sure your files are organized in a way that the macros will recognize.
[data preparation directions](https://github.com/timotheelionnet/Pol2ClustersEggChamber/wiki/Data-Preparation)

# Generate 2D masks for each egg chamber in each z-stack
[macro instructions to generate the 2D egg chamber masks](https://github.com/timotheelionnet/Pol2ClustersEggChamber/wiki/Segment-Egg-Chamber-ROIs)

# Fiji macro

## Pre-requisite:
The macro runs some functions from the plugin MorpholibJ, which needs to be pre-installed. See instructions there.

## what the macro does: 
The macro processes the active window. Make sure to open your data hyperstack and have it the active window when launching the macro. 

from an input hyperstack containing a cropped egg chamber, the macro segments nurse cells nuclei (based on DAPI signal), then individual clusters within each nucleus (based on Pol II signal), and finally computes statistics on clusters. 

After entering the parameters in the dialog (see below), the user is asked to choose an output folder where processed images and analysis tables will be stored. 

### in more detail: 
**- nucleus segmentation**
segments nuclei using a user-defined nuclear stain channel ('Hoechst color channel'). 
This is done first with an automated threshold to identify nuclei vs background. In order to segment individual nuclei, a Champfer transform is applied, followed by a bandpass filter to smooth small features of the distance map. Finally, individual objects are separated by a watershed, resulting in a first-pass segmentation (segmentNuclei function).
In order to sort out nurse cells nuclei (huge) from follicle cells nuclei (small) and to avoid grossly missegmented objects, the macro then loops through the largest N0 nuclei and selects the N1 largest ones that have a surface:volume ratio lower than SurfaceToVolumeRatioThreshold (N0, N1 and SurfaceToVolumeRatioThreshold set by the user; selectCorrectlySegmentedNuclei).
Upon nucleus segmentation, an extra channel is apended to the hyperstack which contains the nuclei masks (each nucleus set to a given value).
Also geometry and intensity metrics are calculated for each nucleus (intensity computed in each channel).

Eventually, each nucleus is cropped into an individual hyperstack for further processing.

**- nucleoplasm segmentation**
within each nucleus, the intensity in the Pol II channel is thresholded using the automated threshold at each z-slice. Nucleoplasm segmentation helps get a better background subtraction in the Pol II channel to detect the clusters (segmentNucleoplasm function).

**- cluster segmentation **
from a cropped nucleus hypertack containing a channel with Pol II data (pol2channel), the macro detects Pol II clusters as follows:
1) filter out salt and pepper noise in Pol II channel (median filtering with radius MedFiltRadiusCluster)
2) subtract the nucleoplasm background from the filtered Pol II channel (this requires a stack holding a mask of the nucleoplasm as an input)
3) detect clusters as regions where intensity is threshF times the std of the intensity of the background-corrected image. 
#2) and #3) are performed slice by slice to account for loss of signal with increasing depth (detectClusters function).

**- ouput ** 
At the end of the macro, the following images are generated in Fiji:
- firstSegResult: single channel z-stack. this itnermediate shows the outcome of the first nucleus segmentation tasks (before non-nurse cell nuclei are excluded)
- mergedSegmentation: hyper stack that contains the input stack with the final nucleus segmentation appended as an extra color channel. It should display the correctly segmented nurse cells.
- one cropped hyperstack per nucleus (nuc1_masks.tif, nuc2masks.tif, etc) which stores the original data hyperstacked cropped around the nucleus of interest, plus three extra channels in the following order: one storing the nucleus mask (value is zero outside of nucleus and the nucleus index inside the nucleus, i.e. 1 for nucleus 1, 2 for nucleus 2, etc); one storing the nucleoplasm mask (value 0 outside of nucleoplasm, 255 within); one storing the clusters mask (value 0 outside of the clusters, pixels within each individual cluster are assigned a value equal to the index of the cluster, 1,2, etc; clusters are numbered from 1 for each nucleus).
- one cropped hyperstack per nucleus (nuc1_masks_plasmCorr.tif, nuc2masks_plasmCorr.tif, etc) which is identical to the previous hyper stack, except that in each original channel the average value of the channel in the nucleoplasm is subtracted slice-wise. For instance, in nuc1_masks_plasmCorr.tif the intensity of pixels in channel 3 slice 5 is equal to the intensity of the same pixels from nuc1_masks.tif, minus the average value of nucleoplasm pixels in channel 3 slice 5 (Averages are computed separately for each z-slice).

The nuc<I>_masks.tif and nuc<I>_masks_plasmCorr.tif files are saved in the output folder chosen by the user, in a subfolder called tifFIJI.

The macro creates another subfolder called csvFIJI which contains the following:
![parameters entry](https://github.com/timotheelionnet/Pol2ClustersEggChamber/blob/main/doc/parametersEntry.jpg)

## Parameters:
- Hoechst color channel: index of the hyperstack color channel holding the nuclear stain used to segment nuclei
- Whole-nucleus quantification color channel: likely obsolete?
- max size of small features excluded by bandpass filter to segment nuclei: (suggested value 60) - value in pixels used of the low pass threshold used to segment nuclei.
- min size of large features excluded by bandpass filter to segment nuclei: (suggested value 2000) - value in pixels used of the high pass threshold used to segment nuclei.
- padding in pixels around cropped nuclei: (suggested value 1) - the macro generates cropped hyperstack around each nucleus individually and add an adjustable padding around it.
- number of candidate nuclei to vet: (suggested value 20) - when segmenting nuclei, the macro looks for the largest 20 objects (likely nuerse cell nuclei) and then uses a shape criterion to filter out segmentation errors (N0).
- maximum surface to volume ratio of nuclei: (suggested value 1.2) - filter used to ensure selected nuclei are approximately round, which weeds out segmentation errors.
- maximum number of segmented nuclei to retain: (suggested value 15) - maximum number of nuclei to be analyzed for clusters (N1).

- PolII color channel: index of the hyperstack channel holding the Pol II stain used to detect clusters
- Threshold Factor used to detect clusters: (suggested value 5.5) intensity threshold (relative to the SD of Pol II intensity in the nucleoplasm) used to threshold clusters.
- radius of Median filter to smooth Pol II signal: (suggested value 2) radius of smoothing used to threshold Pol II clusters from the nucleoplasm
- radius of Median filter to generate background image: (suggested value 50) radius of smoothing used to subtract nucleoplasm background 

Tested with z-stacks of ~500x500x100 voxels with voxel size of 130 nm x 130 nm x 300 nm.
