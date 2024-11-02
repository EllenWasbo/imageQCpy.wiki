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
<td width="250"><b>ROIs:</b></td><td width="500">Two, four or six lines depending on phantom type.<br> Option to auto-center phantom.</td>
<td width="250" rowspan="5"><img width="250" src="https://user-images.githubusercontent.com/16964680/234796071-4bc2a079-906b-4a6d-9eb4-52052b968e8d.png"></td>
</tr>
<tr><td><b>Results table:</b></td><td>Nominal slice thickness from DICOM header, <br>found slice thickness for each line, average and <br>difference from nominal.</td></tr>
<tr><td><b>Supplement table:</b></td><td>None</td></tr>
<tr><td><b>Results plot:</b></td><td>Line profiles and calculated parameters, envelope of profile if beaded ramps.</td></tr>
<tr><td><b>Results image:</b></td><td>None</td></tr>
</table>

## MTF
MTF in the xy-plane can be calculated from bead, wire or circular edge. For MTF in z-direction the options are wire (in ~x-direction) or edge oblique to the xy-plane. Read more about these methods in [Appendix C](Appendix-C-_-MTF-calculations)

<table>
<tr>
<td width="250"><b>ROIs:</b></td><td width="505">Depending on method</td>
<td width="250" rowspan="5"><img width="250" src="https://github.com/user-attachments/assets/5d9de686-92a5-485e-a364-164452038160">
</td>
</tr>
<tr><td><b>Results table:</b></td><td>MTF 50%, 10% and 2%.</td></tr>
<tr><td><b>Supplement table:</b></td><td>Gaussian fit parameters (see [Appendix C](Appendix-C-_-MTF-calculations))</td></tr>
<tr><td><b>Results plot:</b></td><td>Centered xy-profile, LSF, sorted pixel values, MTF (depending on method).</td></tr>
<tr><td><b>Results image:</b></td><td>None</td></tr>
</table>

Note that the position of the MTF-ROI may have an extra offset or the center of the ROI may be found from the maximum value in the image (useful for finding the bead/wire/teflon cylinder automatically).

If you are using the bead option with sharp kernels inspect the xy-profiles to check whether the image is generated with high enough HU-values. With sharp kernels and a maximum of 3071 HU (12 bit pixel representation) you might need to set the extended CT scale if possible. On Siemens scanners you might have to turn off iterative reconstruction to make it available.

## TTF
Calculate task based MTF (TTF) using the circular edge method for multiple cylindrical material inserts at once. Define the ROIs at materials similar to the CT number test.

<table>
<tr>
<td width="250"><b>ROIs:</b></td><td width="505">Circular pr user-defined material/position.</td>
<td width="250" rowspan="5"><img width="250" src="https://github.com/user-attachments/assets/e37b9b70-0de1-4108-ae3c-f9965fba862a">
</td>
</tr>
<tr><td><b>Results table:</b></td><td>MTF 50%, 10% and 2% and contrast pr ROI (material)</td></tr>
<tr><td><b>Supplement table:</b></td><td>Gaussian fit parameters pr ROI (material)</td></tr>
<tr><td><b>Results plot:</b></td><td>Similar to MTF pr ROI/material or all.</td></tr>
<tr><td><b>Results image:</b></td><td>None</td></tr>
</table>

## CT number linearity
<table>
<tr>
<td width="250"><b>ROIs:</b></td><td width="505">Circular pr user-defined material/position.<br>Large circle to search center of cylinder, and smaller circle to fetch average HU values.</td>
<td width="250" rowspan="5"><img width="250" src="https://github.com/user-attachments/assets/7733370d-aff2-476d-85a4-0465f40fbcce">
</td>
</tr>
<tr><td><b>Results table:</b></td><td>Average HU pr ROI</td></tr>
<tr><td><b>Supplement table:</b></td><td>R-squared, fitted intercept and slope for CT number linearity</td></tr>
<tr><td><b>Results plot:</b></td><td>CT number linearity or HU difference from set min/max (if expected min/max set in table).</td></tr>
<tr><td><b>Results image:</b></td><td>None</td></tr>
</table>
The material, size, position, density and tolerance min/max HU for each material can be set by the user. You can find predefined tables of ROIs for typical phantoms from the import button <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/import.png?raw=true" height="30px" />.

## HU water
For this test the avarage HU in a circular ROI in a water phantom can be found.
<table>
<tr>
<td width="250"><b>ROIs:</b></td><td width="505">One circular ROI</td>
<td width="250" rowspan="5"><img width="250" alt="image" src="https://github.com/user-attachments/assets/f76dfeb9-02b5-412b-84ef-9f6c8cf3b2c0"></td>
</tr>
<tr><td><b>Results table:</b></td><td>Average value in ROI, standard deviation (noise)</td></tr>
<tr><td><b>Supplement table:</b></td><td>None</td></tr>
<tr><td><b>Results plot:</b></td><td>Average HU versus z-position</td></tr>
<tr><td><b>Results image:</b></td><td>None</td></tr>
</table>

## Ring artifacts
This is an attempt to quantify ring artifacts by the largest difference from background of a radial profile. The user can set the start and stop distance from center for the radial profile. Center will always be image center as the ring artifacts will be related to the isocenter. The user can also set gaussian smoothing of the image before extracting the radial profile and/or gaussian smoothing of the radial profile before calculating the largest negative and positive differences from background. The background subtraction is performed by linear fit (trend removal) or subtracting the mean value.

<table>
<tr>
<td width="250"><b>ROIs:</b></td><td width="505">Outer and inner circular ROI</td>
<td width="250" rowspan="5"><img width="250" src="https://github.com/user-attachments/assets/5f929165-3f7f-4c24-9418-818d430e7d18"></td>
</tr>
<tr><td><b>Results table:</b></td><td>Min and max difference from radial trend</td></tr>
<tr><td><b>Supplement table:</b></td><td>None</td></tr>
<tr><td><b>Results plot:</b></td><td>Radial profile and mean or linear trend</td></tr>
<tr><td><b>Results image:</b></td><td>Masked (and optionally smoothed) image within outer/inner ROI.</td></tr>
</table>

## NPS
<table>
<tr>
<td width="250"><b>ROIs:</b></td><td width="505">Squared ROIs at user-defined distance from center.</td>
<td width="250" rowspan="5"><img width="250" src="https://github.com/user-attachments/assets/b0f1b018-b6f9-46c7-a21e-aa0e2ed7c066"></td>
</tr>
<tr><td><b>Results table:</b></td><td>Per image: Median frequency, AUC, average variance, average HU and standard deviation</td></tr>
<tr><td><b>Supplement table:</b></td><td>Same as results table averaged from all images.</td></tr>
<tr><td><b>Results plot:</b></td><td>NPS pr image and average.</td></tr>
<tr><td><b>Results image:</b></td><td>Average 2d NPS pr image</td></tr>
</table>

## Dimensions
CatPhan module CTP401 or CTP404 is used to measure the distance between the air and Teflon rods. The actual distance is 50mm. Also the diagonal distance is calculated (actual distance=sqrt(2*50mm^2)=70.71mm).

<table>
<tr>
<td width="250"><b>ROIs:</b></td><td width="505">Four circular ROIs defined for Catphan module CTP401/404</td>
<td width="250" rowspan="5"><img width="250" src="https://github.com/user-attachments/assets/56d8585c-618f-4b9a-984e-918be25ec095"></td>
</tr>
<tr><td><b>Results table:</b></td><td>Distances between rods and diagonals.</td></tr>
<tr><td><b>Supplement table:</b></td><td>Difference (in mm) from expected distances.</td></tr>
<tr><td><b>Results plot:</b></td><td>None</td></tr>
<tr><td><b>Results image:</b></td><td>None</td></tr>
</table>