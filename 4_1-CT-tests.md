<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

* [Homogeneity](#homogeneity)
* [Noise](#noise)
* [Slice thickness](#slice-thickness)
* [Modulation transfer function (MTF)](#mtf)
* [Task based transfer function (TTF)](#ttf)
* [CT number linearity](#ct-number-linearity)
* [HU in water](#hu-water)
* [Ring artifacts](#ring-artifacts)
* [Noise Power Spectrum (NPS)](#nps)
* [Dimensions](#dimensions)

## Homogeneity
<table>
<tr>
<td width="250"><b>ROIs:</b></td><td width="500">Circular ROIs at 12, 15, 18 and 21 o'clock.</td>
<td width="250" rowspan="5"><img width="250" src="https://user-images.githubusercontent.com/16964680/234792009-94c6e6be-cc13-4d2d-a2f9-3475254f371f.png"></td>
</tr>
<tr><td><b>Results table:</b></td><td>Average value for each ROI and difference from central ROI</td></tr>
<tr><td><b>Supplement table:</b></td><td>Standard deviation for each ROI</td></tr>
<tr><td><b>Results plot:</b></td><td>Difference from central ROI and tolerance of +/-4 HU.</td></tr>
<tr><td><b>Results image:</b></td><td>None</td></tr>
</table>

## Noise
<table>
<tr>
<td width="250"><b>ROIs:</b></td><td width="505">One circular ROI</td>
<td width="250" rowspan="5"><img width="250" alt="image" src="https://github.com/user-attachments/assets/f76dfeb9-02b5-412b-84ef-9f6c8cf3b2c0"></td>
</tr>
<tr><td><b>Results table:</b></td><td>Average value in ROI, standard deviation (noise), <br>difference from average noise, average noise</td></tr>
<tr><td><b>Supplement table:</b></td><td>None</td></tr>
<tr><td><b>Results plot:</b></td><td>None</td></tr>
<tr><td><b>Results image:</b></td><td>None</td></tr>
</table>

## Slice thickness
Different phantoms have either wired ramps or beaded ramps for measuring slice thickness. Wired ramps are for axial scans and beaded ramps for helical scans. Select ramp type according to your phantom or adjust the parameters (position of ramps and ramp angle).
<table>
<tr>
<td width="250"><b>ROIs:</b></td><td width="500">Two or four lines. Option to auto-center phantom.</td>
<td width="250" rowspan="5"><img width="250" src="https://user-images.githubusercontent.com/16964680/234792009-94c6e6be-cc13-4d2d-a2f9-3475254f371f.png"></td>
</tr>
<tr><td><b>Results table:</b></td><td>Average value for each ROI and difference from central ROI</td></tr>
<tr><td><b>Supplement table:</b></td><td>Standard deviation for each ROI</td></tr>
<tr><td><b>Results plot:</b></td><td>Difference from central ROI and tolerance of +/-4 HU.</td></tr>
<tr><td><b>Results image:</b></td><td>None</td></tr>
</table>

Please find the plot of the profiles used to calculate FWHM in the Results plot tab and use the plot for validating the results.
<table>
<tr>
<td><b>Axial slice thickness</b><br>
CTP401/CTP404, CTP682 and the Siemens CT phantom have 23deg wire ramps to measure slice thickness for axial sequences. CTP682 (CatPhan 700) have only two horisontal ramps.</td>
<td>
<img width="250" src="https://user-images.githubusercontent.com/16964680/234794592-571d6ccb-a2a4-4901-85e7-423e6bdd1ffe.png">
</td>
</tr>
<td><b>Helical slice thickness</b><br>
CatPhan module CTP591 and the GE CT phantom have beaded ramps to measure slice thickness for helical series. For the CatPhan module the distance to these beaded ramps are for now hard coded. Please tell if this is not correct for CTP682 (CatPhan 700) or others. For the GE phantom the beads are not beads but drilled holes so a lower density is expected. The distance can be user defined.</td>
<td><img width="250" src="https://user-images.githubusercontent.com/16964680/234796071-4bc2a079-906b-4a6d-9eb4-52052b968e8d.png"></td>
</tr>
</table>

## MTF
MTF can be calculated from bead, wire or circular edge. Read more about these methods in [Appendix C](Appendix-C-_-MTF-calculations)

Note that the position of the MTF-ROI may have an extra offset or the center of the ROI may be found from the maximum value in the image (useful for finding the bead/wire automatically).

If you are using the bead option with sharp kernels inspect the xy-profiles to check whether the image is generated with high enough HU-values. With sharp kernels and a maximum of 3071 HU (12 bit pixel representation) you might need to set the extended CT scale if possible. On Siemens scanners you might have to turn off iterative reconstruction to make it available.

## TTF
Calculate task based MTF (TTF) using the circular edge method for multiple cylindrical material inserts at once. Define the ROIs at materials similar to the CT number test.

## CT number linearity
Calculate mean value in user-defined ROIs. The material, size, position and density can be set by the user. The mean values are plotted against the user-defined density. The defined positions sets a search ROI and then the center of the cylinders is fine-tuned based on the sum of all (or selected) images. This fine-tuning can optionally be avoided. You can find predefined tables of ROIs for typical phantoms from the import button <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/import.png?raw=true" height="30px" />.

## HU water
For this test the avarage HU in a circular ROI in a water phantom can be found.

## Ring artifacts
This is an attempt to quantify ring artifacts by the largest difference from background of a radial profile. The user can set the start and stop distance from center for the radial profile. Center will always be image center as the ring artifacts will be related to the isocenter. The user can also set gaussian smoothing of the image before extracting the radial profile and/or gaussian smoothing of the radial profile before calculating the largest negative and positive differences from background. The background subtraction is performed by linear fit (trend removal) or subtracting the mean value.

## NPS
Noise Power Spectrum is calculated from ROIs at a given distance from center. See fx ICRU87 for more details on how this is calculated. The user can set the ROI size, number of ROIs and distance from center. The user can also add smoothing to the NPS curve (careful) and set the sampling frequncy of the curve. There is also an option to plot the average of NPS for all slices or to have the results slice by slice.

## Dimensions
CatPhan module CTP401 or CTP404 is used to measure the distance between the air and Teflon rods. The actual distance is 50mm. Also the diagonal distance is calculated (actual distance=sqrt(2*50mm^2)=70.71mm).
