<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

(Mammo tests included since v3.0.6)

The methods are generally based on [European guidelines for quality assurance in breast cancer screening and diagnosis - Fourth edition supplements (2013)](https://op.europa.eu/en/publication-detail/-/publication/4e74ee9b-df80-4c91-a5fb-85efb0fdda2b).

* [Signal-difference-to-noise ratio (SDNR)](#sdnr)
* [Homogeneity](#homogeneity)
* [Variance image](#variance-image)
* [ROI right/left](#ROI-rightleft)
* [Ghost](#ghost)
* [Modulation transfer function (MTF)](#mtf)
* [Noise Power Spectrum (NPS)](#nps)
* [CDMAM](#cdmam)

## SDNR
Signal-difference-to-noise ratio (SDNR) extract average and standard deviation from a central (signal) and four surrounding ROIs (background). If Auto center is used, an object will be searched for, optionally ignoring an outer rim of specified width (default 30mm). If the found object has a width of 10 +/- 2mm it will be regarded as the expected object.
<table>
<tr>
<td width="150"><i>ROIs:</i></td><td width="600">Quadratic ROI in low signal object and four ROIs outside object at given distance.</td>
<td width="250" rowspan="5"><img width="250" src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_3_sdnr.png"></td>
</tr>
<tr><td><i>Results table:</i></td><td>Average and stdev for ROI in and outside low signal object together with calculated SDNR value</td></tr>
<tr><td><i>Supplement table:</i></td><td>None</td></tr>
<tr><td><i>Results plot:</i></td><td>None</td></tr>
<tr><td><i>Results image:</i></td><td>None</td></tr>
</table>

## Homogeneity
Homogeneity per pixel and pr ROIs are calculated according to the European guidelines (see above). Please find the different options to display in the Result image tab using the dropdown list. Also be aware that the window level of the image can be temporarly adjusted from the toolbar figure options (Images, etc. - set min and max and colormap).

For Siemens equipment one courner may be filled with a high value and for Hologic equiment an upper and lower rim may be filled with a high value. Use the option to mask pixels having maximum value.

Increasing the limit for ignoring an ROI based on masked pixels from 0 % will cause the statistics of the unmasked pixels to be calculated. This limit cannot be set higher than 95% (i.e. accepting calculation of ROI statistics with as little as 5% of unmasked pixels left in an ROI).

<table>
<tr>
<td width="150"><i>ROIs:</i></td><td width="600">Quadratic ROI sliding over the image.</td>
<td width="250" rowspan="5"><img width="250" src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_3_hom_roi.png"><br>
<img width="250" src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_3_hom_res.png"></td>
</tr>
<tr><td><i>Results table:</i></td><td>
Average signal of all ROI position<br>
Average SNR of all ROI positions<br>
Number of ROI positions evaluated<br>
Number of ROI positions deviating from average > set limit<br>
Number of ROI positions deviating from SNR > set set limit<br>
Number of ROI positions with any deviation outside limits<br>
% deviating ROI positions<br>
Number of deviating pixels > set limit<br>
% deviating pixels<br>
</td></tr>
<tr><td><i>Supplement table:</i></td><td>Min/max values and info about number of ROIs / masked ROIs</td></tr>
<tr><td><i>Results plot:</i></td><td>None</td></tr>
<tr><td><i>Results image:</i></td><td>
Average, SNR and variance maps absolute values and relative to global average<br>
Map of deviating ROIs and pixels<br>
Map of number of deviating pixels pr ROI to be able to localize single/few pixels deviating
</td></tr>
</table>

## Variance image
Similar to the same test in Xray mode, but with the option to mask pixels having the maximum value.

## ROI right/left
Place an ROI at specified distance (in mm) relative to left or right image border. Differs from the standard ROI test where ROIs are defined relative to center of image or a specified offset.

## Ghost
Calculating ghost factor as described in the European guidelines (see above).
<table>
<tr>
<td width="150"><i>ROIs:</i></td><td width="600">Three quadratic ROIs with positions defined relative to left or right image border.</td>
<td width="250" rowspan="5"><img width="250" src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_3_ghost.png"></td>
</tr>
<tr><td><i>Results table:</i></td><td>Average for each ROI and ghost factor.</td></tr>
<tr><td><i>Supplement table:</i></td><td>None</td></tr>
<tr><td><i>Results plot:</i></td><td>None</td></tr>
<tr><td><i>Results image:</i></td><td>None</td></tr>
</table>

## MTF
Share algorithms with Xray MTF test except for frequencies tabulated are 1, 2, 3, 4, 5 cy/mm.

## NPS
Share algorithms with Xray NPS test.

## CDMAM
(Currently in a validation process. Included since version 3.1.3. Regarded stable since 3.1.11)
Analysing the CDMAM phantom v3.4 and v4.0. Options to visualize many details of the analysis.
<table>
<tr>
<td width="150"><i>ROIs:</i></td><td width="600">Automatic search of expected phantoms v3.4 or v4.0.</td>
<td width="250" rowspan="3"><img width="250" src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_3_cdmam4.png"></td>
</tr>
<tr><td><i>Results table:</i></td><td>Table of gold disc diameters and threshold thickness (auto, predicted and fit to predicted).</td></tr>
<tr><td><i>Supplement table:</i></td><td>None</td></tr>
<tr><td><i>Results plot:</i></td><td>
Found disc at center and in correct corner<br>
Found discs corrected for nearest neighbours<br>
Detection matrix<br>
Detection matrix corners (option min or multiply)<br>
Detection matrix centers (option min or multiply)<br>
Detection matrix corrected/smoothed<br>
Fitted psychometric curves<br>
Threshold thickness
</td>
<td width="250" rowspan="2"><img width="250" src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_3_cdmam4_resimage.png"></td>
</tr>
<tr><td><i>Results image:</i></td><td>Processed image of selected cell in phantom. Visualization of wheter center and corner disc is found and if correct corner is found.</td></tr>
</table>

* Phantom v3.4 or v4.0 is detected based on grid direction in central part of phantom.
* Phantom outline is found from central average profiles (over 100 pixel rows/columns) detecting where pixel values differ more than 10% from the median.
* The user should verify the found grid before continuing to calculation (green crosses indicating center of cells).
  * Optionally define the rotation of the image.
  * v3.4 find the intersection points using a Hough transform for the central top/bottom of the phantom.
  * v4.0 find the grid from the line-peaks averaging over 1cm in horizontal/vertical direction
* Resolution is adjusted to 50&mu;m/pix.
* Expected positions of the five disc-positions (center and corners) are estimated for the full phantom based on the most visible cells.
* For each cell, center of cell is fine tuned using profiles normal to the grid-lines. Grid lines and what is outside the cell is masked.
* Detrend is performed using a 2d linear fit avoiding signal in center and corners. This avoid incorrect detection of corners at the image border where the signal might gradually decrease/increase.
* The masked and detrended image of each cell is averaged using a kernel with the size of the disc using fast fourier transform.
* A circular search ROI with user specified radius (default 3 pixels) is placed in the center and the four corner positions of the average sub-image. The lowest value within each corner ROI is set as the minimum value for the corner. The corner with the lowest minimum is set as the found corner and the center value is compared to the remaining values. If the center value is the lowest of the remaining, the center is regarded as found. Different options for handeling whether the central detection is given (ignore, per image or separate detection matrixes for corners and cells, setting the final detection matrix as the minimum values of the two).
* The processed cell (masked, detrended and averaged) can be viewed in the Result image. Select diameter/thickness to set which cell to view. Optionally double-click a cell. The selected cell is indicated with a blue crosshair instead of a green crosshair. The search ROI (yellow) and kernel (red/green) centered at the found minimum is displayed as annotation. A green kernel means the found corner is correct or the found center is lower than the remaining. A red corner kernel means the found corner is incorrect. A red center kernel means the found central minimum is not the lowest of the remaining minima.
* The True/False results for each image optionally (default) be corrected compared to the nearest neighbours.
  * A True with one or zero True neighbours is set to False. (If zero Trues when only 2 neighbours).
  * A False with three or four Trues is set to True. (If 2 Trues when only 2 neighbours).
* The found corners and centers and optionally corrected cells can be displayed from Results plot.
* When more than one image is loaded the results are combined to calculate a detection matrix. The minimum of this detection matrix will be corrected to 0.25 (if less) as random detection for one of the corners is 0.25.
* Optionally the detection matrix can be smoothed with a given sigma. Default is 0.75 (cells). This value seem to fit quite well with other compared softwares.
* For each disc diameter the detection matrix values (probabilities) per thickness is fit to a psychometric curve as defined in the European guidelines.
  * The same f value is used for all curves. This f value is found from the pre-fit for the three mid diameters (number 6, 8 and 10).
* The thickness where p = 0.625 is found for each diameter and these threshold values is converted to predicted human readout.
* The predicted human readout thresholds is fit to a third order polynomial and can be compared to achievable and acceptable values in the Threshold thickness plot.