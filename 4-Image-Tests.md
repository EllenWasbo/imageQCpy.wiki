<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[code in scripts/calculate_roi.py and scripts/calculate_qc.py, gui in ui/ui_main_test_tabs.py]_

* [Mark images for testing](#mark-images-for-testing)
 * [Using QuickTest](#using-quicktest)
* [General tests (available for all modalities)](#general-tests)
* [CT tests](#ct-tests)
* [Xray tests](#xray-tests)
* [Mammo tests](#mammo-tests)
* [NM planar tests](#nm-planar-tests)
* [SPECT tests](#spect-tests)
* [PET tests](#pet-tests)
* [MR tests](#mr-tests)

## Mark images for testing
When the QuickTest option is deselected (default) you can mark images by doubleclick the image in the file list and the file list will display 'x' in the Tests column. To run the active test press the button at the bottom of the display of test parameters, typically with the text 'Calculate...' or 'Collect ...'. Then all images will be tested using the active test unless you have marked specific images.

### Using QuickTest
The QuickTest option is created to test and output results from several tests at once and being able to save the pattern of which tests to perform on which image (assuming same order of the images when reused - create sort patterns based on DICOM header information to ensure the same order of the images). The QuickTest settings are used in the automation templates, but can also be used alone in the main windown.

When the QuickTest option is selected the file list will display the testcode(s) (three letters) for all tests to run on each image. When the images are marked as you like all actual tests can be run by the play button in the QuickTest toolbar. In QuickTest mode no image will be tested unless they have been marked for testing.
Right-click the file list to find different options for marking, selections and, with QuickTest, naming image or group. The naming can be used to indicate what type of image to expect and is used in header of QuickTest output (default naming is img1..., group1...).

In real life, one or a few images might be missing on a bad day. Dummy images can be added <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/add_dummy.png?raw=true" height="30px" /> to ignore the missing images, but keeping the QuickTest-pattern. Position the dummy image where the missing image should have been and reload <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/refresh.png?raw=true" height="30px" /> the QuickTest template.

How QuickTest is used in Stavanger:

We use the [automation templates](https://github.com/EllenWasbo/imageQCpy/wiki/8-Automation) with links to QuickTest templates for constancy testing, but for annual tests we use the QuickTest templates directly, not via automation templates. For annual tests we accept and prefer a bit more manual selection of files (via the [advanced open](https://github.com/EllenWasbo/imageQCpy/wiki/2-Open-DICOM-images#advanced-selection-of-files-based-on-dicom-header) option) and we have a standardized setup in Excel to paste all results from the QuickTest output into one column to automatically generate the refreshed report (in Excel). 


## General tests

_**DCM**_<br>
Extract information from the DICOM header. Which DICOM-tags to be extracted can be defined by a tag list. Use the edit button to edit the list and optionally the formatting the number of decimals or number of characters in strings.<br>
You may also save patterns as "Tag pattern - format" or import patterns from saved patterns. See [chapter Settings](5-Settings) to read more about managing saved patterns.<br>
If you miss a DICOM tag in the list of available tags, you can add tags in [Settings > Config folder > DICOM tags](5-Settings#dicom-tags).<br>
To plot numeric values found with this test, select the tag to plot in the tag list and select the Results plot tab.<br>
[Watch demo-video in imageQC channel on youtube.](https://www.youtube.com/watch?v=BO9zPEvo4r4?version=3&vq=hd1080)
<div align="center"><img width="500" alt="image" src="https://user-images.githubusercontent.com/16964680/234781153-a738b3f4-35bd-4ccc-9788-1ece598b7cbc.png"></div>

_**ROI**_<br>
Get average, standard deviation, min and max from defined ROIs. With one ROI you will have all the values available (average and standard deviation in the Results table and min/max in the Supplement table). With multiple ROIs you can choose one of the values (avg, std, min or max) to get for each ROIs in the Result table and one value for the Supplement table. With multiple ROIs there are to options to choose for the shapes: 1) all ROIs having the same shape as defined for the single ROI or 2) define each ROI individually as rectangles. Use the arrow in the ROI table toolbar to get the 1) center position of the ROI from the last mouseclick position in the image or 2) the zoomed area as ROI shape (zoom to the region you want to use as ROI and then click the arrow).
[Watch demo-video in imageQC channel on youtube.](https://www.youtube.com/watch?v=3X8-P6k81JI?version=3&vq=hd1080)

_**Num**_<br>
Read numbers from image (typically save screens provided by different vendors). Use a Digit Template to define how the different digits look like from this vendor and define the ROIs where the number is located in your image. This is of good use if you for repeated tests get a number in the same location. Use Config - Config folder - Digit Template to add a template based on your sample images. 

To read the numbers in QC savescreens from Siemens gamma camera you can import the Digit Template (template images) and Parameterset (preset ROI positions/sizes for test Num) from src\imageQC\config\config_defaults\NM_Siemens_AutoQC. Go to Settings-Config folder and select "Import from another config folder" and locate the folder.

[Watch demo-video in imageQC channel on youtube.](https://www.youtube.com/watch?v=RGqG9ZPWPKs?version=3&vq=hd1080)

## CT tests
_**Homogeneity**_<br>
<table><tr>
<td>
Mean value and standard deviation is calculated for one central and four periferal circular ROIs at 12, 15, 18 and 21 o'clock. ROI radius and positions can be edited. The results table will show the mean values and the difference from center for the four periferal ROIs. The supplement table contain the standard deviations. <br>
</td>
<td><img width="250" src="https://user-images.githubusercontent.com/16964680/234792009-94c6e6be-cc13-4d2d-a2f9-3475254f371f.png"></td>
</tr></table>

_**Noise**_<br>
Mean value and standard deviation is calculated for one central, circular ROI. The radius can be edited.

_**Slice thickness**_<br>
NB - please find the plot of the profiles used to calculate FWHM in the Results plot tab and use the plot for validation of the results.
<table>
<tr>
<td><b>Axial slice thickness</b><br>
CTP401/CTP404, CTP682 and the Siemens CT phantom have 23deg wire ramps to measure slice thickness for axial sequences. CTP682 (CatPhan 700) have only two horisontal ramps. Ignore the vertical results for this module.</td>
<td>
<img width="250" src="https://user-images.githubusercontent.com/16964680/234794592-571d6ccb-a2a4-4901-85e7-423e6bdd1ffe.png">
</td>
</tr>
<td><b>Helical slice thickness</b><br>
CatPhan module CTP591 and the GE CT phantom have beaded ramps to measure slice thickness for helical series. For the CatPhan module the distance to these beaded ramps are for now hard coded. Please tell if this is not correct for CTP682 (CatPhan 700) or others. For the GE phantom the beads are not beads but drilled holes so a lower density is expected. The distance can be user defined.</td>
<td><img width="250" src="https://user-images.githubusercontent.com/16964680/234796071-4bc2a079-906b-4a6d-9eb4-52052b968e8d.png"></td>
</tr>
</table>

_**MTF**_<br>
MTF can be calculated from bead, wire or circular edge. Read more about these methods in [Appendix C](Appendix-C-_-MTF-calculations)

Note that the position of the MTF-ROI may have an extra offset or the center of the ROI may be found from the maximum value in the image (useful for finding the bead/wire automatically).

If you are using the bead option with sharp kernels inspect the xy-profiles to check whether the image is generated with high enough HU-values. With sharp kernels and a maximum of 3071 HU (12 bit pixel representation) you might need to set the extended CT scale if possible. On Siemens scanners you might have to turn off iterative reconstruction to make it available.

_**TTF**_<br>
Calculate task based MTF (TTF) using the circular edge method for multiple cylindrical material inserts at once. Define the ROIs at materials similar to the CT number test.

_**CT number linearity**_<br>
Calculate mean value in user-defined ROIs. The material, size, position and density can be set by the user. The mean values are plotted against the user-defined density. The defined positions sets a search ROI and then the center of the cylinders is fine-tuned based on the sum of all (or selected) images. This fine-tuning can optionally be avoided. You can find predefined tables of ROIs for typical phantoms from the import button <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/import.png?raw=true" height="30px" />.

_**HU water**_<br>
For this test the avarage HU in a circular ROI in a water phantom can be found.

_**Ring artifacts**_<br>
This is an attempt to quantify ring artifacts by the largest difference from background of a radial profile. The user can set the start and stop distance from center for the radial profile. Center will always be image center as the ring artifacts will be related to the isocenter. The user can also set gaussian smoothing of the image before extracting the radial profile and/or gaussian smoothing of the radial profile before calculating the largest negative and positive differences from background. The background subtraction is performed by linear fit (trend removal) or subtracting the mean value.

_**NPS**_<br>
Noise Power Spectrum is calculated from ROIs at a given distance from center. See fx ICRU87 for more details on how this is calculated. The user can set the ROI size, number of ROIs and distance from center. The user can also add smoothing to the NPS curve (careful) and set the sampling frequncy of the curve. There is also an option to plot the average of NPS for all slices or to have the results slice by slice.

_**Dimensions**_<br>
CatPhan module CTP401 or CTP404 is used to measure the distance between the air and Teflon rods. The actual distance is 50mm. Also the diagonal distance is calculated (actual distance=sqrt(2*50mm^2)=70.71mm).

## Xray tests
_**Homogeneity**_<br>
Circular ROIs are placed in center of image and in center of each quadrant where mean and standard deviation is calculated. Optionally define the position of the quadrant rois relative to image border. Alternatively use the flatfield method as for [Mammography](#mammo-tests).

_**Noise**_<br>
A rectangle covering user specified % of the image to calculated mean and standard deviation (noise).

_**MTF**_<br>
MTF is calculated from slanted edge. Note that the position of the MTF-ROI may have an extra offset or you may apply auto dect edges (rectangular object expected).

To minimize effect of noise the LSF can be fitted to a double gaussian. The discrete MTF is still visualized to evaluate how well the fitting works. Also the tails of the LSF can be cut to reduce noise outside the edge in addition to set a narrow ROI width (slanted edge may restrict the narrowing of the ROI).

Using smoothed curves for the sorted pixel values (edge spread function ESF) and extracting from this the smoothed line spread function (LSF) will degrade the true LSF. But the smoothing is performed with at known filter and are corrected for in the final modulation transfer function (MTF).
<img width="1200" src="https://user-images.githubusercontent.com/16964680/234820594-71129e60-c02b-410d-8fc4-a4beae135589.png"><br>
Read more about these methods in [Appendix C](Appendix-C-_-MTF-calculations)

_**NPS**_<br>
Noise Power Spectrum is calculated from ROIs distributed on a quadratic area. The size of each ROI can be set and the total number of ROIs to analyse (setting the size of the quadratic area side length by number of ROIs).

_**STP**_<br>
STP = Signal Transfer Properties. Use this test to control that pixel values are proportional to dose. Currently there are no option to linearize images (as we always manage to get linear images from the equipment we have). You might put the linearizition option on the wish-list by posting it as an [Issue](https://github.com/EllenWasbo/imageQCpy/issues).

_**Variance image**_<br>
Calculate a variance image to reveal artifacts in the image. Adjust the ROI size to find artifacts of different sizes. Note that the outer rim equal to the ROI size will be ignored, i.e. ignoring ROIs not fully inside the defined area (percentage of the full image dimensions). The variance image will be found in the Result image tab. Min, max and median variance are listed in the Results table.

Variance pr ROI map is available from test Homogeneity flatfield/Mammo, but the variance image differ in being calculated for one ROI per pixel. In the flatfield test, a variance image is calculated per ROI and averaged to find the variance pr ROI map as defined in [European guidelines for quality assurance in breast cancer screening and diagnosis - Fourth edition supplements (2013)](https://op.europa.eu/en/publication-detail/-/publication/4e74ee9b-df80-4c91-a5fb-85efb0fdda2b). This publication refer to papers, that describe a variance image, not an average variance pr ROI. 

## Mammo tests
(Included from v3.0.6)
The methods described below are based on [European guidelines for quality assurance in breast cancer screening and diagnosis - Fourth edition supplements (2013)](https://op.europa.eu/en/publication-detail/-/publication/4e74ee9b-df80-4c91-a5fb-85efb0fdda2b).

_**SDNR**_<br>
Signal-difference-to-noise ratio (SDNR) extract average and standard deviation from a central (signal) and four surrounding ROIs (background). If Auto center is used, an object will be searched for, optionally ignoring an outer rim of specified width (default 30mm). If the found object has a width of 10 +/- 2mm it will be regarded as the expected object. 

_**Homogeneity**_<br>
Homogeneity per pixel and pr ROIs are calculated according to the European guidelines (see above). Please find the different options to display in the Result image tab using the dropdown list. Also be aware that the window level of the image can be temporarly adjusted from the toolbar figure options (Images, etc. - set min and max and colormap).

_**Variance image**_<br>
Similar to the same test in Xray mode, but with the option to mask pixels having the maximum value.

_**ROI right/left**_<br>
Place an ROI at specified distance (in mm) relative to left or right image border. Differs from the standard ROI test where ROIs are defined relative to center of image or a specified offset.

_**Ghost**_<br>
Three ROIs will be placed relative to the left or right image border according to the distances given in the ROI table. Calculations as described in the European guidelines (see above).

_**MTF**_<br>
Share algorithms with Xray MTF test except for frequencies tabulated are 1, 2, 3, 4, 5 cy/mm.

_**NPS**_<br>
Share algorithms with Xray NPS test.


## NM planar tests
_**Uniformity**_<br>
Calculate uniformity according to NEMA NU-1 2007.

For Siemens equipment you might have point source images at short distance. ImageQC allow for a curvature correction before calculating the uniformity. 
The correction will be performed by first fitting the image center (optional) to the maximum position using a polynomial fit to the sum of rows and sum of columns. Next all pixelvalues are sorted by distance to the center position and fit to eq. A6 of [Kappadath et al, Med Phys. 2009 Jun; 36(6): 1947–1955.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3966082/#x0) The first bracket of the equation is regarded as a fitted constant ignoring the actual value of attenuation and thickness of the detector. The output from the fitting process (center position and distance from source to image plane) can be found in the supplement table tab. These parameters can also be marked for output when using the QuickTest option making it available as a tracking parameter when doing constancy controls using Automation templates. The outer lower values are added with the fitted difference from the centervalue. Use the plot options "Curvature fit" or "Curvature correction check" to verify the fit. "Curvature fit" will display the sorted pixelvalues by distance to the center together with the fitted curve. "Curvature correction check" display the original and the curvature corrected x and y profiles (sum of the 10% central rows and columns). 

_**SNI**_<br>
Structured Noise Index (SNI) is a measure of structured noise calculated from NPS. The test is based on the works by [_Nelson et al., J Nucl Med 2014; 55:169-174_](https://www.ncbi.nlm.nih.gov/pubmed/24212975). Other options are also added to explore and maximize sensitivity for the test.

SNI is calculated for two large quadratic and six smaller quadratic ROIs defined in the paper by Nelson et al. There is also an option to set a grid of equally sized ROIs and SNI max, median and mean is calculated. Another option is to add ROIs centred at the position of PMTs for Siemens gamma cameras.

See also [this link about the SNI metric.](https://www.aapm.org/MedPhys30/articles/QCNuclearImaging.asp)

For Siemens equipment you might have point source images at short distance. ImageQC allow for a curvature correction before calculating using the same algorithm as described above for Uniformity, except that for Uniformity the correction is multiplicative and for SNI it is additive. The estimated quantum noise is simulated as poisson noise based on the varying counts in the image. An alternative to this simulated noise is to use a reference image to represent the expected noise. For Siemens calibration images the reference image option is recommended as the poisson noise based on counts is not sufficient to simulate this noise structure. (I guess it is related to corrections being off when aquiring the calibration images).

_**Spatial resolution**_<br>
The spatial resolution can be calulated from
* Point-source
* One line-source
* Two perpendicular point sources
* edge

For all methods except for the edge method, the centering of the ROI can be found automatically.
Read more about these methods in [Appendix C](Appendix-C-_-MTF-calculations)

_**Scan speed / Whole body uniformity**_<br>
Plot the longitudinal profile for a whole body scan with source attached to the detector. The profile can be averaged over a given width and gaussian filtered to remove noise.

Test descriptions:
 * [IAEA Human Health Series No.6](https://www.iaea.org/publications/8119/quality-assurance-for-spect-systems) Quality Assurance for SPECT Systems (2009), chapter 3.2.2 Test of scan speed
 * [Richtlijnendatabase - Whole Body Gamma Camera](https://richtlijnendatabase.nl/gerelateerde_documenten/f/17299/Whole%20Body%20Gamma%20Camera.pdf) - Test: Whole body uniformity

_**Bar phantom**_<br>
<table><tr>
<td>
Calculate FWHM from the bar phantom.<br>
Based on [Hander et al. Med Phys 24(2) 1997; 327-334](https://pubmed.ncbi.nlm.nih.gov/9048375/)<br>
A phantom with four quadrants is assumed and the user give the bar width specifications in mm for the imaged phantom and the ROI size to use.
The software find which ROI have the widest to smallest bar widths (based on variance in the ROIs) and sort the results.
</td>
<td><img src="https://user-images.githubusercontent.com/16964680/234801443-2c32d5b1-cf62-4539-88b7-69749e3b5a59.png"></td>
</tr></table>

## SPECT tests
_**Spatial resolution**_<br>
The spatial resolution can be calulated from
* Point-source
* Line-source
* Line source with sliding window
* z-resolution, line source(s)
* z-resolution, edge

With the point source one image only is considered. 

With the line source the software consider all images and exclude those with maximum value more than x % different from three highest max values found for all images. When using the sliding window method a user defined (odd) number of images is used to calculate the line source and listed per image (center image in each stack). Plot the 'Line source max z-profile' to see the images that were included. 

z-resolution can be calculated from a line source placed slightly oblique to the x-direction or from a plane slightly oblique to the xy-plane (i.e. from a cylinder with a small rotation).

Read more about these methods in [Appendix C](Appendix-C-_-MTF-calculations).
<img width="1200" alt="image" src="https://user-images.githubusercontent.com/16964680/234808701-9ca28a6d-e85f-43a3-807a-6ebab8cc2225.png">

_**Ring artifacts**_<br>
This is an attempt to quantify ring artifacts by the largest difference from background of a radial profile. In [IAEA, Quality Assurance for SPECT systems, 2009](https://www-pub.iaea.org/MTCD/Publications/PDF/Pub1394_web.pdf) it is proposed to estimate tomographic non-uniformity by the ‘contrast’ of a circular (ring) artefact with respect to the uniform background, for example, by plotting a profile and estimating the depth or height of the ‘notch’ created in the profile by the artefact. Instead of this proposed method imageQC proceed a little further by doing the same by plotting the summed radial profile.

The user can set the start and stop distance from center for the radial profile. Center will always be image center as the ring artifacts will be related to the isocenter. The user can also set gaussian smoothing of the image before extracting the radial profile and/or gaussian smoothing of the radial profile before calculating the largest negative and positive differences from background. The background subtraction is performed by linear fit (trend removal) or subtracting the mean value.

## PET tests
_**Homogeneity**_<br>
Mean values are calculated for one central and four periferal circular ROIs at 12, 15, 18 and 21 o'clock. Also the difference in % from mean of means are calculated. ROI radius and positions can be edited. Please find the plot of % differences for each ROI in the Results plot tab.

_**Cross Calibration**_<br>
Use images of a water phantom filled with F18. The software will read the injected activity from the DICOM header together with the time of activity and scan start. Images will be sorted by slice position during calculation and autoselection of slizes is possible setting a percentage within FWHM of the z-profile (assuming images outside the phantom is included). The included slices are visualized in Results plot showing average Bq/ml within the ROI.
The Results table display the found values from DICOM header and calculated values as shown below.

<img alt="image" src="https://user-images.githubusercontent.com/16964680/234811758-f5aabee1-5d6e-4b15-ab7a-c7fe0154bf1c.png">

[Watch demo-video in imageQC channel on youtube.](https://www.youtube.com/watch?v=9ttQTeb4ygI?version=3&vq=hd1080)

_**Recovery curve**_<br>
The test is mimicing the EARL accreditation image quality test to validate results locally. The sphere ROIs are found automatically and which images to include for background is found automatically. A few background ROIs are added by default. The list of background ROI positions can be edited and expanded. Plots to compare against the EARL1 and 2 tolerances are provided for quick test of results before sending to EARL.
Read more about the validation of this test in [Appendix B](Appendix-B-_-Validation) 

[Watch demo-video in imageQC channel on youtube.](https://www.youtube.com/watch?v=FegMRxrDPRk?version=3&vq=hd1080)

_**Spatial resolution**_<br>
Same options as for [SPECT](#spect-tests)

## MR tests
_**SNR**_<br>
The test of Signal noise ratio (SNR) is based on NEMA MS-1 2008. Method 1 and 4 is implemented where method 1 rely on the subtraction between two images.<br>
Method 1 (subtraction image): SNR = S mean / [ stdev difference image / sqrt(2) ]<br>
Method 4 (noise from artifact free background): SNR = S mean / [ stdev background / 0.66 ]<br><br>

Center and size of phantom will be found from maximum x and y profiles.

Noise method 1: Difference images is calculated from image2 - image1, image4- image3 .. If some images are marked, only marked images are considered. If odd number of images, the last image will be ignored. 

_**PIU**_<br>
The test of Percent Integral Uniformity (PIU) is based on NEMA MS-3 2008. Center and size of phantom will be found from maximum x and y profiles. Min and max in ROI will be displayed in the Results table and visualized as image annotations to show where the min and max are found.

_**Ghosting**_<br>
The test is based on ACR MR Quality Control Manual, 2015.<br><br>
Percent Signal Ghosting (PSG) = 100 * |(left + right) - (top + bottom)| / 2*center<br><br>
The user may select 'Optimize center' to have center and size of phantom found from maximum x and y profiles.

_**Geometric Distortion**_<br>
Test based on NEMA MS-2 2008<br><br>
Geometric distortion = 100 * ABS(measured width - true width) / true width<br><br>
This is measured at 0, 90, 45 and 135 degrees.<br>
NB! The Slice with grid is not a good option for these measurements. (A test of geometric distortion using the grid is on the TODO list.)

_**Slice thickness**_<br>
Test based on NEMA MS-5 2018 and ACR MR Quality Control Manual, 2015. Two ROIs are defined, one upper and one lower.<br><br>
Slice thickness ACR = 1/10 * harmonic mean of FWHM upper and lower = 0.2 * upper * lower / (upper + lower)<br><br>
FWHM will be calculated for the averaged profile within each ROI, max is found from medianfiltered profile. Please find the profile plots in the Results plot tab to validate the results.
Center of phantom can be found automatically.
<img width="1200" src="https://user-images.githubusercontent.com/16964680/234818596-9f4dd646-17ea-448f-8910-b2c903725796.png">

_**MTF**_<br>
For experimenting ....<br>
Calculate MTF for an edge (or four edges of a rectangle). Slightly tested on the PIQT phantom. Not sure if this is the right way to do this test for MR... Thoughts are welcome... 
