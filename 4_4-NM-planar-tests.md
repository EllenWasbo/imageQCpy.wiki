<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

* [Uniformity](#uniformity)
* [Structured Noise Index (SNI)](#sni)
* [Spatial resolution](#spatial-resolution)
* [Scan speed / Whole body uniformity](#scan-speed--whole-body-uniformity)
* [Bar phantom](#bar-phantom)
* [Sweep AutoQC](#sweep-autoqc)

## Uniformity
Calculate uniformity according to NEMA NU-1 2007.

For Siemens equipment you might have point source images at short distance. ImageQC allow for a curvature correction before calculating the uniformity. 
The correction will be performed by first fitting the image center (optional) to the maximum position using a polynomial fit to the sum of rows and sum of columns. Next all pixelvalues are sorted by distance to the center position and fit to eq. A6 of [Kappadath et al, Med Phys. 2009 Jun; 36(6): 1947–1955.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3966082/#x0) The first bracket of the equation is regarded as a fitted constant ignoring the actual value of attenuation and thickness of the detector. The original image is flattened by multiplication with the normalized fitted matrix.  

<table
<tr>
<td width="150"><i>ROIs:</i></td><td width="600">UFOV and CFOV defined as dimensional fractions of the full (nonzero) image. Option to mask courners of UFOV.</td>
<td width="250" rowspan="5">
<img width="250" src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_4_unif.png"><br>
<img width="250" src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_4_corr.png">
</td>
</tr>
<tr><td><i>Results table:</i></td><td>Integral and differential uniformity for CFOV and UFOV.</td></tr>
<tr><td><i>Supplement table:</i></td><td>Fit postion and distance if curvature correction has been performed. Pixel size (combined pixels) used in the analysis and maximum counts in central pixel (after scaling).</td></tr>
<tr><td><i>Results plot:</i></td><td>Plot of result table values or option "Curvature correction check" will display the original and the curvature corrected x and y profiles (sum of the 10% central rows and columns).</td></tr>
<tr><td><i>Results image:</i></td><td>
Differential uniformity map<br>
Processed image (before uniformity calculation)<br>
Curvature corrected image<br>
Summed image (if option to sum images is set)
</td></tr>
</table>

## SNI
Structured Noise Index (SNI) is a measure of structured noise calculated from NPS. The test is based on the works by [_Nelson et al., J Nucl Med 2014; 55:169-174_](https://www.ncbi.nlm.nih.gov/pubmed/24212975). Other options are also added to explore and maximize sensitivity for the test.

SNI is calculated for two large quadratic and six smaller quadratic ROIs defined in the paper by Nelson et al. There is also an option to set a grid of equally sized ROIs and SNI max, median and mean is calculated.

See also [this link about the SNI metric.](https://www.aapm.org/MedPhys30/articles/QCNuclearImaging.asp)

For Siemens equipment you might have point source images at short distance. ImageQC allow for a curvature correction before calculating using the same algorithm as described above for Uniformity, except that for Uniformity the correction is multiplicative and for SNI it is additive. The estimated quantum noise is simulated as poisson noise based on the varying counts in the image. An alternative to this simulated noise is to use a reference image to represent the expected noise. For Siemens calibration images the reference image option has to be used as the poisson noise based on counts do not correctly simulate this noise structure when corrections are turned off. If using AutoQC with the Co-57 source you may use the provided reference images (one of our gamma cameras) found among the [test_inputs](https://github.com/EllenWasbo/imageQCpy/tree/main/tests/test_inputs/NM) as reference_Siem_Intrinsic_Calibration_AutoQC.dcm.

<table
<tr>
<td width="150"><i>ROIs:</i></td><td width="600">2 large ROIs and either 6 small ROIs or grid of small ROIs</td>
<td width="250" rowspan="5">
<img width="250" src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_4_sni.png"><br>
<img width="250" src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_4_sni_map.png">
</td>
</tr>
<tr><td><i>Results table:</i></td><td>SNI values for large and small ROIs</td></tr>
<tr><td><i>Supplement table:</i></td><td>Fit postion and distance if curvature correction has been performed. Which ROI (large and small) having the highest SNI value.</td></tr>
<tr><td><i>Results plot:</i></td><td>
SNI values pr ROI pr image or pr all images<br>
NPS curves from the calculations<br>
NPS filter(s)<br>
Curvature correction check if curvature correction applied.
</td></tr>
<tr><td><i>Results image:</i></td><td>
SNI values map<br>
2d NPS maps for selected ROI<br>
Curvature corrected image
</td></tr>
</table>

<!-- WIKIDOC PDFONLY
<div class="breakbefore"> </div>
WIKIDOC PDFONLY -->
## Spatial resolution
The spatial resolution can be calulated from
* Point-source
* One line-source
* Two perpendicular point sources
* edge

For all methods except for the edge method, the centering of the ROI can be found automatically.
Read more about these methods in [Appendix C](Appendix-C-_-MTF-calculations)
<table
<tr>
<td width="150"><i>ROIs:</i></td><td width="600">Depend on selected method</td>
<td width="250" rowspan="5"><img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_4_linesources.png">
</td>
</tr>
<tr><td><i>Results table:</i></td><td>FWHM and FWTM values</td></tr>
<tr><td><i>Supplement table:</i></td><td>Gaussin fit parameters</td></tr>
<tr><td><i>Results plot:</i></td><td>Line fit, sorted pixel values, LSF, MTF</td></tr>
<tr><td><i>Results image:</i></td><td>None</td></tr>
</table>

## Scan speed / Whole body uniformity
Plot the longitudinal profile for a whole body scan with source attached to the detector. The profile can be averaged over a given width and gaussian filtered to remove noise.

Test descriptions:
 * [IAEA Human Health Series No.6](https://www.iaea.org/publications/8119/quality-assurance-for-spect-systems) Quality Assurance for SPECT Systems (2009), chapter 3.2.2 Test of scan speed
 * [Richtlijnendatabase - Whole Body Gamma Camera](https://richtlijnendatabase.nl/gerelateerde_documenten/f/17299/Whole%20Body%20Gamma%20Camera.pdf) - Test: Whole body uniformity

## Bar phantom
Calculate FWHM from the bar phantom.<br>
Based on [Hander et al. Med Phys 24(2) 1997; 327-334](https://pubmed.ncbi.nlm.nih.gov/9048375/)<br>
A phantom with four quadrants is assumed and the user give the bar width specifications in mm for the imaged phantom and the ROI size to use.
The software find which ROI have the widest to smallest bar widths (based on variance in the ROIs) and sort the results.

<table
<tr>
<td width="150"><i>ROIs:</i></td><td width="600">Circular ROIs in each quadrant</td>
<td width="250" rowspan="5"><img src="https://user-images.githubusercontent.com/16964680/234801443-2c32d5b1-cf62-4539-88b7-69749e3b5a59.png">
</td>
</tr>
<tr><td><i>Results table:</i></td><td>MTF and FWHM for each quadrant</td></tr>
<tr><td><i>Supplement table:</i></td><td>None</td></tr>
<tr><td><i>Results plot:</i></td><td>None</td></tr>
<tr><td><i>Results image:</i></td><td>None</td></tr>
</table>

## Sweep AutoQC
The projection images from Extrinsic Sweep Verification test (Siemens gamma camera, Auto QC) can be used to evaluate linearity and resolution differences in addition to extrinsic uniformity.

FWHM and center position for the line sources are calculated for each row in each image (within UFOV). An average of 7 rows is used for the calculations. The center positions are compared to the average center position found per image (i.e. per source position).

The calculated values are presented as 2d maps where the values are given in millimeters.

Also, the sum of all images (except for the first image for both detectors where source is in central position) is calculated to find the uniformity metrics according to NEMA.

<table
<tr>
<td width="150"><i>ROIs:</i></td><td width="600">UFOV (90 % of detector dimensions) and CFOV (75 %)</td>
<td width="250" rowspan="5"><img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_4_sweep.png">
</td>
</tr>
<tr><td><i>Results table:</i></td><td>Integral and differential uniformity for CFOV and UFOV</td></tr>
<tr><td><i>Supplement table:</i></td><td>
Median FWHM (mm) pr detector<br>
Integral uniformity in UFOV and CFOV for the FWHM map<br>
Maximum offset (mm) from average line position from offset map pr detector and ROI
</td></tr>
<tr><td><i>Results plot:</i></td><td>None</td></tr>
<tr><td><i>Results image:</i></td><td>All calculated maps</td></tr>
</table>