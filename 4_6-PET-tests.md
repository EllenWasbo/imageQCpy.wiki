<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

* [Homogeneity](#homogeneity)
* [Cross Calibration](#cross-calibration)
* [Recovery curve](#recovery-curve)
* [Spatial resolution](#spatial-resolution)

## Homogeneity
Mean values are calculated for one central and four periferal circular ROIs at 12, 15, 18 and 21 o'clock. Also the difference in % from mean of means are calculated. ROI radius and positions can be edited. Please find the plot of % differences for each ROI in the Results plot tab.

## Cross Calibration
Use images of a water phantom filled with F18. The software will read the injected activity from the DICOM header together with the time of activity and scan start. Images will be sorted by slice position during calculation and autoselection of slizes is possible setting a percentage within FWHM of the z-profile (assuming images outside the phantom is included). The included slices are visualized in Results plot showing average Bq/ml within the ROI.
The Results table display the found values from DICOM header and calculated values as shown below.

<img alt="image" src="https://user-images.githubusercontent.com/16964680/234811758-f5aabee1-5d6e-4b15-ab7a-c7fe0154bf1c.png">

[Watch demo-video in imageQC channel on youtube.](https://www.youtube.com/watch?v=9ttQTeb4ygI?version=3&vq=hd1080)

## Recovery curve
The test is mimicing the EARL accreditation image quality test to validate results locally. The sphere ROIs are found automatically and which images to include for background is found automatically. A few background ROIs are added by default. The list of background ROI positions can be edited and expanded. Plots to compare against the EARL1 and 2 tolerances are provided for quick test of results before sending to EARL.
Read more about the validation of this test in [Appendix B](Appendix-B-_-Validation) 

[Watch demo-video in imageQC channel on youtube.](https://www.youtube.com/watch?v=FegMRxrDPRk?version=3&vq=hd1080)

## Spatial resolution
Same options as for [SPECT](4_5-spect-tests)