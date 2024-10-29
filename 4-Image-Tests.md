<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[code in scripts/calculate_roi.py and scripts/calculate_qc.py, gui in ui/ui_main_test_tabs.py]_

* [Mark images for testing](#mark-images-for-testing)
 * [Using QuickTest](#using-quicktest)
* [General tests (available for all modalities)](#general-tests)
* [CT tests](#ct-tests)
* [Xray tests](4_2-xray-tests)
* [Mammo tests](4_3-mammo-tests)
* [NM planar tests](4_4-nm-planar-tests)
* [SPECT tests](4_5-SPECT-tests)
* [PET tests](4_6-PET-tests)
* [MR tests](4_7-MR-tests)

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

