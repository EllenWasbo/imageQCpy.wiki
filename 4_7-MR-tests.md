<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

* [Signal to Noise ratio (SNR)](#snr)
* [Percent Integral Uniformity (PIU)](#piu)
* [Ghosting](#ghosting)
* [Geometric Distortion](#geometric-distortion)
* [Slice thickness](#slice-thickness)
* [MTF](#mtf)

## SNR
The test of Signal noise ratio (SNR) is based on NEMA MS-1 2008. Method 1 and 4 is implemented where method 1 rely on the subtraction between two images.

Method 1 (subtraction image): SNR = S mean / [ stdev difference image / sqrt(2) ]<br>
Method 4 (noise from artifact free background): SNR = S mean / [ stdev background / 0.66 ]

The user may select 'Optimize center' to have center and size of phantom found from maximum x and y profiles.

Noise method 1: Difference images is calculated from image2 - image1, image4- image3 .. If some images are marked, only marked images are considered. If odd number of images, the last image will be ignored. 

## PIU
The test of Percent Integral Uniformity (PIU) is based on NEMA MS-3 2008. <br>
The user may select 'Optimize center' to have center and size of phantom found from maximum x and y profiles.<br>
Min and max in ROI will be displayed in the Results table and visualized as image annotations to show where the min and max are found.

## Ghosting
The test is based on ACR MR Quality Control Manual, 2015.<br>
Percent Signal Ghosting (PSG) = 100 * |(left + right) - (top + bottom)| / 2*center<br>
The user may select 'Optimize center' to have center and size of phantom found from maximum x and y profiles.

## Geometric Distortion
Test based on NEMA MS-2 2008<br>
Geometric distortion = 100 * ABS(measured width - true width) / true width<br>
This is measured at 0, 90, 45 and 135 degrees.<br>
The user may select 'Optimize center' to have center and size of phantom found from maximum x and y profiles.<br>
NB! The Slice with grid is not a good option for these measurements. (A test of geometric distortion using the grid is on the TODO list.)

## Slice thickness
Test based on NEMA MS-5 2018 and ACR MR Quality Control Manual, 2015. Two ROIs are defined, one upper and one lower.<br><br>
Slice thickness ACR = 1/10 * harmonic mean of FWHM upper and lower = 0.2 * upper * lower / (upper + lower)<br><br>
FWHM will be calculated for the averaged profile within each ROI, max is found from medianfiltered profile. Please find the profile plots in the Results plot tab to validate the results.
Center of phantom can be found automatically.
<img width="1200" src="https://user-images.githubusercontent.com/16964680/234818596-9f4dd646-17ea-448f-8910-b2c903725796.png">

<!-- WIKIDOC PDFONLY
<div class="breakbefore"> </div>
WIKIDOC PDFONLY -->
## MTF
For experimenting ....<br>
Calculate MTF for an edge (or four edges of a rectangle). Slightly tested on the PIQT phantom. Not sure if this is the right way to do this test for MR... Thoughts are welcome... 