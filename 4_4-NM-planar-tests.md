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
The correction will be performed by first fitting the image center (optional) to the maximum position using a polynomial fit to the sum of rows and sum of columns. Next all pixelvalues are sorted by distance to the center position and fit to eq. A6 of [Kappadath et al, Med Phys. 2009 Jun; 36(6): 1947–1955.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3966082/#x0) The first bracket of the equation is regarded as a fitted constant ignoring the actual value of attenuation and thickness of the detector. The output from the fitting process (center position and distance from source to image plane) can be found in the supplement table tab. These parameters can also be marked for output when using the QuickTest option making it available as a tracking parameter when doing constancy controls using Automation templates. The outer lower values are added with the fitted difference from the centervalue. Use the plot options "Curvature fit" or "Curvature correction check" to verify the fit. "Curvature fit" will display the sorted pixelvalues by distance to the center together with the fitted curve. "Curvature correction check" display the original and the curvature corrected x and y profiles (sum of the 10% central rows and columns). 

## SNI
Structured Noise Index (SNI) is a measure of structured noise calculated from NPS. The test is based on the works by [_Nelson et al., J Nucl Med 2014; 55:169-174_](https://www.ncbi.nlm.nih.gov/pubmed/24212975). Other options are also added to explore and maximize sensitivity for the test.

SNI is calculated for two large quadratic and six smaller quadratic ROIs defined in the paper by Nelson et al. There is also an option to set a grid of equally sized ROIs and SNI max, median and mean is calculated.

See also [this link about the SNI metric.](https://www.aapm.org/MedPhys30/articles/QCNuclearImaging.asp)

For Siemens equipment you might have point source images at short distance. ImageQC allow for a curvature correction before calculating using the same algorithm as described above for Uniformity, except that for Uniformity the correction is multiplicative and for SNI it is additive. The estimated quantum noise is simulated as poisson noise based on the varying counts in the image. An alternative to this simulated noise is to use a reference image to represent the expected noise. For Siemens calibration images the reference image option has to be used as the poisson noise based on counts do not correctly simulate this noise structure when corrections are turned off. If using AutoQC with the Co57 source you may use the provided reference images (one of our gamma cameras) found among the [test_inputs](https://github.com/EllenWasbo/imageQCpy/tree/main/tests/test_inputs/NM) as reference_Siem_Intrinsic_Calibration_AutoQC.dcm.

## Spatial resolution
The spatial resolution can be calulated from
* Point-source
* One line-source
* Two perpendicular point sources
* edge

For all methods except for the edge method, the centering of the ROI can be found automatically.
Read more about these methods in [Appendix C](Appendix-C-_-MTF-calculations)

## Scan speed / Whole body uniformity
Plot the longitudinal profile for a whole body scan with source attached to the detector. The profile can be averaged over a given width and gaussian filtered to remove noise.

Test descriptions:
 * [IAEA Human Health Series No.6](https://www.iaea.org/publications/8119/quality-assurance-for-spect-systems) Quality Assurance for SPECT Systems (2009), chapter 3.2.2 Test of scan speed
 * [Richtlijnendatabase - Whole Body Gamma Camera](https://richtlijnendatabase.nl/gerelateerde_documenten/f/17299/Whole%20Body%20Gamma%20Camera.pdf) - Test: Whole body uniformity

<!-- WIKIDOC PDFONLY
<div class="breakbefore"> </div>
WIKIDOC PDFONLY -->
## Bar phantom
<table><tr>
<td>
Calculate FWHM from the bar phantom.<br>
Based on [Hander et al. Med Phys 24(2) 1997; 327-334](https://pubmed.ncbi.nlm.nih.gov/9048375/)<br>
A phantom with four quadrants is assumed and the user give the bar width specifications in mm for the imaged phantom and the ROI size to use.
The software find which ROI have the widest to smallest bar widths (based on variance in the ROIs) and sort the results.
</td>
<td><img src="https://user-images.githubusercontent.com/16964680/234801443-2c32d5b1-cf62-4539-88b7-69749e3b5a59.png"></td>
</tr></table>

## Sweep AutoQC
This test takes the images aquired during the Extrinsic Sweep Verification test for Siemens gamma cameras during Monthly AutoQC. A line source sweeping over the detectors creating images with the line source at different positions. These images are summed to calculate extrinsic uniformity. In addition each image is evaluated to find the position of the line relative average position of the full line. Also the width (FWHM) of the imaged line is evaluated for each image. This forms 2d distributions of the position shifts and the FWHM. The maximum absolute position shift from the average line position and the integral uniformity of the 2d FWHM maps are quantified and can be found in the Supplement table. The purpose of these extra readings is to detect non-linearities and resolution changes for parts of the detectors or the full detector. 2d images of the different results are available in Results image tab.