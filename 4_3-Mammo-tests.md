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

## Homogeneity
Homogeneity per pixel and pr ROIs are calculated according to the European guidelines (see above). Please find the different options to display in the Result image tab using the dropdown list. Also be aware that the window level of the image can be temporarly adjusted from the toolbar figure options (Images, etc. - set min and max and colormap).

For Siemens equipment one courner may be filled with a high value and for Hologic equiment an upper and lower rim may be filled with a high value. Use the option to mask pixels having maximum value.

Increasing the limit for ignoring an ROI based on masked pixels from 0 % will cause the statistics of the unmasked pixels to be calculated. This limit cannot be set higher than 95% (i.e. accepting calculation of ROI statistics with as little as 5% of unmasked pixels left in an ROI).

## Variance image
Similar to the same test in Xray mode, but with the option to mask pixels having the maximum value.

## ROI right/left
Place an ROI at specified distance (in mm) relative to left or right image border. Differs from the standard ROI test where ROIs are defined relative to center of image or a specified offset.

## Ghost
Three ROIs will be placed relative to the left or right image border according to the distances given in the ROI table. Calculations as described in the European guidelines (see above).

## MTF
Share algorithms with Xray MTF test except for frequencies tabulated are 1, 2, 3, 4, 5 cy/mm.

## NPS
Share algorithms with Xray NPS test.

## CDMAM
(Currently in a validation process. Included since version 3.1.3)