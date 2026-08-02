<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

* [Homogeneity](#homogeneity)
* [Noise](#noise)
* [Modulation transfer function (MTF)](#mtf)
* [Noise Power Spectrum (NPS)](#nps)
* [Signal transfer properties (STP)](#stp) 
* [Variance image](#variance-image)
* [Focal spot size](#focal-spot-size)

## Homogeneity
Different methods for quantifying homogeneity are available. The different methods can be set from Method-dropdownlist. The methods use either five circular ROIs with different options for tabulated parameters or two different implementations of flat field tests. The first flatfield test use the same implementation as for [Mammography](#mammo-tests), the second have parameters from AAPM TG150 (2024) implemented. Both flatfield tests provide different visualizations in Result image.

For the flat field test based on AAPM TG150:
- Average and standard deviation are calculated for a continuous sliding ROI (using fast fourier transform). From this, maps of average, noise, SNR and variance pr ROI can be displayed. Global stastics are tabulated.
- Local uniformity/noise uniformity and SNR uniformity is calculated. The neighbour ROIs are found from half the ROI size away as the sliding window used to calculate the ROI maps causes the true neighbour ROIs to be averaged over close to the same values.
- Anomalous pixels are not clearly defined in TG150. In imageQC the anomalous pixels are defined as the pixels that differ from the average (within the surrounding ROI) by a user-defined number of standard deviations. The total anomalous pixels are counted, and also anomalous pixels pr ROI. No correction for the anomalous pixels are performed in the other calculations.

## Noise
A rectangle covering user specified % of the image to calculated mean and standard deviation (noise).

## MTF
MTF is calculated from slanted edge. Note that the position of the MTF-ROI may have an extra offset or you may apply auto dect edges (rectangular object expected). If needed, you may press the ... button to make available and adjust parameters for the auto detection. Also take a look at the variance and binary image in Result image. This will be available after MTF calculation (also if this fails).

To minimize effect of noise the LSF can be fitted to a double gaussian. The discrete MTF is still visualized to evaluate how well the fitting works. Also the tails of the LSF can be cut to reduce noise outside the edge in addition to set a narrow ROI width (slanted edge may restrict the narrowing of the ROI).

Using smoothed curves for the sorted pixel values (edge spread function ESF) and extracting from this the smoothed line spread function (LSF) will degrade the true LSF. But the smoothing is performed with at known filter and are corrected for in the final modulation transfer function (MTF).
<img width="1200" src="https://user-images.githubusercontent.com/16964680/234820594-71129e60-c02b-410d-8fc4-a4beae135589.png"><br>
Read more about these methods in [Appendix C](Appendix-C-_-MTF-calculations)

## NPS
Noise Power Spectrum is calculated from ROIs distributed on a quadratic area. The size of each ROI can be set and the total number of ROIs to analyse (setting the size of the quadratic area side length by number of ROIs).

<!-- WIKIDOC PDFONLY
<div class="breakbefore"> </div>
WIKIDOC PDFONLY -->
## STP
STP = Signal Transfer Properties. Use this test to control that pixel values are proportional to dose. Currently there are no option to linearize images (as we always manage to get linear images from the equipment we have). You might put the linearizition option on the wish-list by posting it as an [Issue](https://github.com/EllenWasbo/imageQCpy/issues).

## Variance image
Calculate a variance image to reveal artifacts in the image. Adjust the ROI size to find artifacts of different sizes. Note that the outer rim equal to the ROI size will be ignored, i.e. ignoring ROIs not fully inside the defined area (percentage of the full image dimensions). The variance image will be found in the Result image tab. Min, max and median variance are listed in the Results table.

Variance pr ROI map is available from test Homogeneity flatfield/Mammo, but the variance image differ in being calculated for one ROI per pixel. In the flatfield test, a variance image is calculated per ROI and averaged to find the variance pr ROI map as defined in [European guidelines for quality assurance in breast cancer screening and diagnosis - Fourth edition supplements (2013)](https://op.europa.eu/en/publication-detail/-/publication/4e74ee9b-df80-4c91-a5fb-85efb0fdda2b). This publication refer to papers, that describe a variance image, not an average variance pr ROI. 

## Focal spot size
_Since v3.1.3_

NB: With the current implementation, the input image should be raw or at least not inverted (higher transmission = higher pixel values). Use the 
<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/tool_invert.png" width="30" /> tool (parameter set toolbar) to invert the image if needed.
 
The focal spot size (FS) is calculated according to equation 8 in AAPM TG150:

$$ FS = \frac{1}{M-1} \left( \frac{\pi \theta_{spoke}}{180} \right) D^{IP}_{blur} $$

The magnification M is found from the ratio of star pattern size automatically found in the image relative to the true size of the star pattern defined by the user. $\theta_{spoke}$ is the angle of the lines of the star pattern as indicated on the object and defined by the user.
The blur diameter $D^{IP}_{blur}$ in x and y direction is found by taking the variance image of the star pattern using a 2mm ROI size. Where the star lines are blurred, the variance is lowest. The user define an angular segment to average over in x and y direction and the average radial profile of the variance image is extracted. This profile is limited to the 50th percentile and inverted such that the blurred regions are the profile maxima. The maxima are found using peak-analysis and the center of the peak is used to calculate the blur diameter. Result image show the variance map and Result plot display the radial profile for x and y direction together with the found blur radius. 

Verify that the blue dashed circle in the star pattern image fit the star pattern. Else the magnification factor or radial profile center might be incorrect. Consider increasing the search margin for the central dot marking.

If the last maxima in the profile is the only maximum of the profile, the magnification should be increased by increasing the source image distance relative to the source object distance. Maximum tolerance values for focal spot sizes can be found in table 9 in AAPM TG150.
<table>
<tr>
<td width="300">Star pattern with found pattern size (blue line)</td>
<td width="300">Variance map with found blur diameters</td>
<td width="300">Radial profile with found blur radius</td>
</tr>
<tr>
<td><img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/xray_foc_1.png" width="300" /></td>
<td><img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/xray_foc_2.png" width="300" /></td>
<td><img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/xray_foc_3.png" width="300" /></td>
</tr>
</table>