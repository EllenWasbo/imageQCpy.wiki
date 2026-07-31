<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

* [Homogeneity](#homogeneity)
* [Cross Calibration](#cross-calibration)
* [Recovery curve](#recovery-curve)
* [Spatial resolution](#spatial-resolution)

## Homogeneity
Different methods for homogeneity/uniformity:<br>
<ul>
<li><b>Pr image 5 ROIs</b> - Calculate average pixel value for each image in one central and four circular ROIs at 12, 15, 18 and 21 o'clock. 
Specify ROI radius and distance to the peripheral ROIs.</li>
<li><b>AAPM TG 126</b> - ROIs similar to the 5 ROIs method. Given in TG 126:
<ul>
<li>ROI radius 15 mm</li>
<li>ROI distance = phantom radius - (ROI radius  + 10mm) = (peripheral ROIs 1cm from phantom border)</li>
</ul>
Option to autoselect slices within the phantom based on the z-profile.<br>
Calculates integral uniformity for each slice and across slices (axial).<br>
</li>
<li><b>NEMA NU-2 1994 / IAEA 2009</b> - Based on NEMA NU-2 1994, as described in IAEA Quality Assurance for PET and PET/CT Systems (2009). 
Circular large ROI (17.5cm) with smaller 1x1 cm ROIs within. Calculate maximum non-uniformity and coefficient of variation pr slice and for the full volume.</li>
<li><b>EANM 2023</b> - Based on EANM guidelines for PET-CT and PET-MR routine quality control (Koole, 2023).
Circular ROI (default 17.5cm). Calculate difference from global average pr slice.</li>
</ul>
<table>
<tr>
<td width="150"><i>ROIs:</i></td><td width="600">One or five circular ROIs, depending on method. Option to auto detect center of phantom and select slices to include based on z-profile.</td>
<td width="250" rowspan="5">
<img width="250" src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_6_hom5.png"><br>
<img width="250" src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_6_hom1.png">
</td>
</tr>
<tr><td><i>Results table:</i></td><td>
<b>Pr image 5 ROIs</b>:<br>
* Average pixelvalue pr ROI and difference (%) from global average<br>
<b>AAPM TG 126</b>:<br>
* Max absolute integral uniformity within any slice<br>
* Max absolute integral uniformity (axial) within the 5 ROIs<br>
<b>NEMA NU-2 1994 / IAEA 2009</b>:<br>
* Max intra slice non-uniformity<br>
* Max CoV pr slice<br>
* Non-uniformity for the full volume<br>
* CoV for  the full volume<br>
<b>EANM 2023</b>:<br>
* Min and max difference of any slice from global average.
</td></tr>
<tr><td><i>Supplement table:</i></td><td>
<b>NEMA NU-2 1994 / IAEA 2009</b>:<br>
* Min/max/average total counts pr slice<br>
<b>EANM 2023</b>:<br>
* Same as for results table, but for standard deviation instead of average.
</td></tr>
<tr><td><i>Results plot:</i></td><td>
Pr slice results and visualization of auto-selected slices included.
</td></tr>
<tr><td><i>Results image:</i></td><td>None</td></tr>
</table>

## Cross Calibration
Use images of a water phantom filled with F18. The software will read the injected activity from the DICOM header together with the time of activity and scan start. Images will be sorted by slice position during calculation and autoselection of slizes is possible setting a percentage within FWHM of the z-profile (assuming images outside the phantom is included). The included slices are visualized in Results plot showing average Bq/ml within the ROI.
The Results table display the found values from DICOM header and calculated values as shown below.

<img alt="image" src="https://user-images.githubusercontent.com/16964680/234811758-f5aabee1-5d6e-4b15-ab7a-c7fe0154bf1c.png">

[Watch demo-video in imageQC channel on youtube.](https://www.youtube.com/watch?v=9ttQTeb4ygI?version=3&vq=hd1080)

## Recovery curve
The test is mimicing the EARL accreditation image quality test to validate results locally. The sphere ROIs are found automatically and which images to include for background is found automatically. A few background ROIs are added by default. The list of background ROI positions can be edited and expanded. Plots to compare against the EARL1 and 2 tolerances are provided for quick test of results before sending to EARL.
Read more about the validation of this test in [Appendix B](Appendix-B-_-Validation) 

To find the center of lung insert, all images are summed and the center of the lung insert is searched within 5 cm from the image center. The background ROI positions are relative to this center position.
Next, the average value for each slice within the first background ROI is calculated and this z-profile is used to find the outer boundary of the phantom and which images to include further. Percentage of images to include within the boundaries can be defined by the user. Then the maximum value for each slice is found. The slice with the highest maximum value and the surrounding slices is used further for the calculation of sphere-signals. Slices up to a distance equal to the largest sphere diameter are included.
The sphere included images are summed to locate/search for the spheres and their rotation. These slices are also smoothed with a kernel of 1cc to find the peak value for each sphere. An ROI is positioned for each sphere with radius equal to the defined diameter of each sphere. Maximum pixel-value and maximum peak-value is found for each ROI and the average of pixel values above the set threshold (default 50%) is calculated relative to the maximum pixel value of the sphere (background is subtracted).

[Watch demo-video in imageQC channel on youtube.](https://www.youtube.com/watch?v=FegMRxrDPRk?version=3&vq=hd1080)

Since version 3.2.3: Added option to use the single syringe method defined by EARL by 2026 and added CRC (Contrast Recovery Curve) as optional output in Results table and Results plot.

<img width="1200" src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_6_rec.png">

## Spatial resolution
Same options as for [SPECT](4_5-spect-tests)