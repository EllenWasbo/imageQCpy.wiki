<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

* [Ring artifacts](#ring-artifacts)

* [Spatial resolution](#spatial-resolution)

## Spatial resolution
The spatial resolution can be calulated from
* Point-source
* Line-source
* Line source with sliding window
* z-resolution, line source(s)
* z-resolution, edge

With the point source one image only is considered. 

With the line source the software consider all images and exclude those with maximum value more than x % different from three highest max values found for all images. When using the sliding window method a user defined (odd) number of images is used to calculate the line source and listed per image (center image in each stack). Plot the 'Line source max z-profile' to see the images that were included. 

z-resolution can be calculated from a line source placed slightly oblique to the x-direction or from a plane slightly oblique to the xy-plane (i.e. from a cylinder with a small rotation).

Read more about these methods in [Appendix C](Appendix-C-_-MTF-calculations).
<img width="1200" alt="image" src="https://user-images.githubusercontent.com/16964680/234808701-9ca28a6d-e85f-43a3-807a-6ebab8cc2225.png">

## Ring artifacts
This is an attempt to quantify ring artifacts by the largest difference from background of a radial profile. In [IAEA, Quality Assurance for SPECT systems, 2009](https://www-pub.iaea.org/MTCD/Publications/PDF/Pub1394_web.pdf) it is proposed to estimate tomographic non-uniformity by the ‘contrast’ of a circular (ring) artefact with respect to the uniform background, for example, by plotting a profile and estimating the depth or height of the ‘notch’ created in the profile by the artefact. Instead of this proposed method imageQC proceed a little further by doing the same by plotting the summed radial profile.

The user can set the start and stop distance from center for the radial profile. Center will always be image center as the ring artifacts will be related to the isocenter. The user can also set gaussian smoothing of the image before extracting the radial profile and/or gaussian smoothing of the radial profile before calculating the largest negative and positive differences from background. The background subtraction is performed by linear fit (trend removal) or subtracting the mean value.
