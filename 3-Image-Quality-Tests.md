## Tests for all modalities

### DCM
Extract information from the DICOM header. Which DICOM-tags to be extracted can be defined by a tag list.

### ROI
Define a rectangular or circular ROI to calculated average and standard deviation.

## CT tests
### Homogeneity
Mean value and standard deviation is calculated for one central and four periferal circular ROIs. The ROI radius and position can be edited.

<img src="https://cloud.githubusercontent.com/assets/16964680/21637006/48736c26-d265-11e6-954f-eddab3698f7c.png" width="200">

### Noise
Mean value and standard deviation is calculated for one central, circular ROI. The radius can be edited.

<img src="https://cloud.githubusercontent.com/assets/16964680/18046985/bd0e1eae-6dda-11e6-9db6-e4ec152938f8.png" width="200">

### Slice thickness
_Axial_
CTP401/CTP404 and CTP682 have 23deg wire ramps to measure slice thickness for axial sequences. CTP682 (CatPhan 700) have only two horisontal ramps. Ignore the vertical results for this module.

<img src="https://cloud.githubusercontent.com/assets/16964680/18046984/bd070060-6dda-11e6-8253-90989e5012fe.png" width="200">

_Helical_
CatPhan module CTP591 and the GE CT phantom have beaded ramps to measure slice thickness for helical series. For the CatPhan module the distance to these beaded ramps are for now hard coded. I'm not sure if this will work for CTP682 (CatPhan 700) or others. For the GE phantom the beads are not beads but drilled holes so select density of beads lower than background. The distance can be user defined.

<img src="https://cloud.githubusercontent.com/assets/16964680/18046980/bd02eb7e-6dda-11e6-8b7a-31266aa496de.png" width="200">

<img src="https://user-images.githubusercontent.com/16964680/43760321-fbca6164-9a21-11e8-9be6-e647474022b9.png" width="200">

Acceptable settings for the GE phantom:
<img src="https://user-images.githubusercontent.com/16964680/43760462-66c3ff52-9a22-11e8-870f-2abd64375b3c.png" height="300">

### MTF
MTF can be calculated from
* Bead - based on [J Appl Clin Med Phys, Vol 14. No4, 2013, pp216..](https://aapm.onlinelibrary.wiley.com/doi/full/10.1120/jacmp.v14i4.3905)
* [Wire](https://github.com/EllenWasbo/ImageQC/wiki/MTF-from-wire-or-capillary-tube)
* [Circular edge](https://github.com/EllenWasbo/ImageQC/wiki/MTF-from-circular-edge-on-CT-images)

Note that the position of the MTF-ROI may have an extra offset or the center of the ROI may be found from the maximum value ine the image (useful for finding the bead/wire automatically).

If you are using the bead option with sharp kernels inspect the xy-profiles to check whether the image is generated with high enough HU-values. In my experience, to get the correct MTF for sharp kernels, you will need to have an extended CT scale (possible, but not default for Siemens scanners - NB - turn of iterative reconstruction to make it available).

### CT number linearity
Calculate mean value in user-defined ROIs. The material, size, position and density can be set by the user. The mean values are plotted against the user-defined density. The defined positions sets a search ROI and then the center of the cylinders is fine-tuned based on the sum of all (or selected) images. This fine-tuning can optionally be avoided.

<img src="https://cloud.githubusercontent.com/assets/16964680/21638714/d65c4164-d26c-11e6-8010-84e4f420fc99.png" width="200">

### HU water
For this test the avarage HU in a circular ROI in a water phantom can be found.

### NPS
Noise Power Spectrum is calculated from ROIs at a given distance from center. See fx ICRU87 for more details on how this is calculated. The user can set the ROI size, number of ROIs and distance from center. The user can also add smoothing to the NPS curve (careful) and set the sampling frequncy of the curve. There is also an option to plot the average of NPS for all slices or to have the results slice by slice.

<img src="https://cloud.githubusercontent.com/assets/16964680/21609611/b2184a2c-d1c3-11e6-9cc1-a24fb4444c2e.png" width="200">

### Linear dimensions
CatPhan module CTP401 or CTP404 is used to measure the distance between the air and Teflon rods. The actual distance is 50mm. Also the diagonal distance is calculated (actual distance=sqrt(2*50mm^2)=70.71mm).

<img src="https://cloud.githubusercontent.com/assets/16964680/21636878/ae323f98-d264-11e6-9920-aebe280e8e88.png" width="200"> 

## Xray tests
### Homogeneity
Circular ROIs are placed in center of image and in center of each quadrant where mean and standard deviation is calculated. Optionally define the position of the quadrant rois relative to image border.

![xhomog](https://cloud.githubusercontent.com/assets/16964680/21641493/78a48792-d27c-11e6-8f04-b6d6bb06a1f4.png)

### Noise
A rectangle covering user specified % of the image to calculated mean and standard deviation (noise).

![xnoise](https://cloud.githubusercontent.com/assets/16964680/21641498/7cbb0676-d27c-11e6-886c-f5ba74360679.png)