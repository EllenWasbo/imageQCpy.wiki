<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

_[code in scripts/calculate_qc.py]_

* [Gaussian fit of (pre-filtered) LSF explained](#gaussian-fit-of-pre-filtered-lsf-explained)
* [MTF from point in 2d matrix](#mtf-from-point-in-2d-matrix)
* [MTF from 2d line or edge](#mtf-from-2d-line-or-edge)
* [MTF from 3d line](#mtf-from-3d-line)
* [MTF from 3d edge - z-resolution](#mtf-from-3d-edge)
* [MTF from circular edge](#mtf-from-circular-edge)

## Gaussian fit of (pre-filtered) LSF explained
When calculating MTF from LSF, noise in LSF lead to artifacts in MTF. Different approches to reduce noise is possible. In imageQC, two noise reduction strategies are used: fitting LSF to a single or double gaussian function (Gaussian MTF) or reducing the noise in the tails of LSF by cutting the tails and gradually fading the signal at the tails (Discrete MTF).  
For those situations where the LSF is found from the derivation of an edge spread function (ESF), noise can be severe and gaussian fit might struggle to get a good result. Thus, for these situations, imageQC will smooth the LSF by a known gaussian function before the gaussian fit process. This smoothing will affect the resulting MTF and have to be corrected for. The trick is that the smoothing is a convolution process, which is a multiplication in the Fourier domain and the resulting pre-filtered MTF can be corrected by dividing by the Fourier transform of the gaussian used to smooth LSF. Also, the Fourier of a gaussian function is another gaussian function, so all this can be performed parametrically. The parameters ($\sigma$ and A) for the gaussian(s) are available in the Supplement table. How to interpret and use these parameters are described below. Since version 3.1.3 also the prefiltered sigma is included. The LSF and MTF curves are already pre-calculated and exportable from the available Results plot tab, but if you would like to just save the parameters and generate those curves yourself outside imageQC, these parameters are sufficient to describe the curves.

This method is described for the double gaussian fit of CT circular edge in [_Rolstadaas L, Wasbø E, Variations in MTF and NPS between CT scanners with two different IR algorithms and detectors, Biomed. Phys. Eng. (2018) Express 4 025009_](http://iopscience.iop.org/article/10.1088/2057-1976/aa99ea/pdf) and the mathematics are repeated here:

A gaussian function $g(x)$ can be written as:
```math
g(x|\sigma, A) = A e^{-\frac{x^2}{2\sigma^2}}
```
and the fourier of a gaussian will be another gaussian where parameters ($\sigma$ and $A$) can be expressed by the parameters of the gaussian function to transform.
```math
F \left[ g(x|\sigma, A) \right] = \sigma  g(k|\frac{1}{\sigma}, A)
```

Smoothing LSF by a gaussian filter $g(x|\sigma_F, A_F)$ can be expressed as a convolution
```math
h(x) = LSF * g(x|\sigma_F, A_F)
```
The Fourier transform of the above convolution becomes a multiplication:
```math
H(k) = MTF \cdot F(k) = MTF \cdot \sigma_F g(k| \frac{1}{\sigma_F}, A_F)
```

$h(x)$ is fitted to a sum of two gaussians ($h_{fit} (x)$)
```math
h_{fit} (x) = g(x|\sigma_1, A_1) + g(x|\sigma_2, A_2)
```
To estimate MTF from $h_fit(x)$:
```math
MTF = \frac{H(k)}{F(k)} \approx \frac{H_{fit}(k)}{F(k)} = \frac{\sigma_1 g(k| \frac{1}{\sigma_1}, A_1) + \sigma_2 g(k| \frac{1}{\sigma_2}, A_2)}{\sigma_F g(k| \frac{1}{\sigma_F}, A_F)}
```

$h_{fit}$ (i.e. the pre-smoothed LSF, or LSF if $\sigma_F$ is zero) can thus be generated from the parameters $\sigma_1$, $\sigma_2$, $A_1$ and $A_2$.
The same parameters can be used, according to the equation above, to generate MTF. Just note that the frequencies (k), have to be multiplied by $2\pi$ due to the Fourier definition. Also, MTF should be normalized to 1 at k=0. I.e. in Excel(ish) and unnormalized:

```bash
MTF_uncorrected(k) = 
A1 * sigma1 * EXP(-0.5 * (k * 2 * PI() * sigma1) ^2) + A2 * sigma2 * EXP(-0.5 * (k * 2 * PI() * sigma2) ^2)

MTF_corrected(k) = MTF_uncorrected(k) / (AF * sigmaF * EXP(-0.5 * (k * 2 * PI() * sigmaF) ^2))
```

## MTF from point in 2d matrix
_[scripts/calculate_qc.py/def calculate_MTF_point]_

Imaging a small bead (CT) or point source (NM) can be used to calculate MTF or FWHM. These methods will have limited data resolution depending on exactly how the bead/point hits the pixels. Thus, the line/edge methods would provide more accurate and reproducable results.
* Background is subtracted by averaging an outer rim defined by the user. (If NM modality the background is assumed to be zero).
* LSF in x and y direction is found from summing the columns and rows of the ROI.
* Both discrete MTF and gaussian fit MTF is calculated. The gaussian fit better handles noise and can be used to parameterically describe the curve.
* For CT the gaussian fit use the sum of two gaussians allowing one of these amplitudes to be negative (edge enhancement). For NM and SPECT the gaussian fit use one one gaussian.
* For NM and SPECT the focus is on FWHM, not MTF. MTF can be plotted, but FWHM is listed in the results table as this is how spatial resolution normally is represented for these modalities.
* The gaussian fit parameters can be found from the supplement table.

## MTF from 2d line or edge
_[scripts/calculate_qc.py/def calculate_MTF_2d_line_edge]_

The 2d image of a slanted line or edge is used to calculate MTF for different modalities. The following steps are used:
* Find position of edge/line for each row in ROI. Linear fit these positions to find theoretical line/edge.
* Sort all pixels by distance to the linear fitted line.
* Resample to regular distance steps by binning sorted pixels (0.1 * original pixel size)
* Both a discrete MTF calculated from the line spread function and a gaussian MTF is calculated. The gaussian MTF will better handle noise, but at the risk of oversimplifying the shape of the MTF. The discrete MTF might be highly affected by noise.
* When the gaussian MTF is calculated from an edge (not line), LSF is prefiltered by a gaussian filter with sigma approx. 0.5 * original pixel size. This prefiltering is later corrected for when the guassian MTF is calculated. Details for this method is discribed in [L Rolstadaas and E Wasbø 2018 Biomed. Phys. Eng. Express 4 025009](https://iopscience.iop.org/article/10.1088/2057-1976/aa99ea/meta)
* For Xray the gaussian fit is performed using the sum of two positive gaussians, for NM one single gaussian.

## MTF from 3d line
_[scripts/calculate_qc.py/def calculate_MTF_3d_line]_

To calculate MTF (x/y) from a wire (in CT) or a line source (SPECT/PET) the following method is used:

* The images are sorted by z-position and the 3d ROI matrix is summed in x and y direction to form 2d matrixes.
* MTF is calculated for each of these 2d matrixes as discribed above. For CT the gaussian fit use the sum of two gaussians where one of these might have a negative amplitude (edge enhancement).
* For SPECT/PET the algorithm can be set to automatically select images to include or not by setting the allowed difference from the top 3 max values. Default is 10%. The line source max z-profile can be plotted.

To calculate MTF in z-direction from a wire (in CT) or a line source (SPECT/PET) the following method is used:

* The images are sorted by z-position and the 3d ROI matrix is summed as front projection to form a 2d matrix.
* MTF is calculated for this 2d matrix as discribed for a 2d line above. For CT the gaussian fit use the sum of two gaussians where one of these might have a negative amplitude (edge enhancement).
* For SPECT/PET the algorithm can handle one or two line sources. Plot "Line source max z-profile" display how the sources are identified.

## MTF from 3d edge
_[scripts/calculate_qc.py/def calculate_MTF_3d_z_edge]_

To find the z-resolution using a plane slightly oblique to the xy-plane the following steps are implemented:
* Find position of edge/line for each xy-position within the ROI. Fit these positions to a plane.
* Sort all pixels by distance to the fitted plane.
* and then the process is similar to the one described above for 2d edge.

## MTF from circular edge
_[scripts/calculate_qc.py/def calculate_MTF_circular_edge]_

The principle of MTF from slanted edge frequently used for xray images is used to obtain presampling by sorting the pixel values by its distance to the edge. The same presampling effect can be obtained from a circular edge by sorting the pixel values by distance to the center of the circle. For CT this is convenient as phantoms like CatPhan or the ACR phantom contain cylindrical sensitometric targets. Also, as described by [_Richard et al_](http://www.ncbi.nlm.nih.gov/pubmed/22830744), for iterative reconstruction the MTF is dependent on contrast and thus this technique can be used to explore this dependency.

_References:_
Principle based on:
* [_Baer R.L., The Circular-edge Spatial Frequency Response Test, SPIE Proc 5294 (2003)_](
http://www.kilopixel.net/publications/EI5294-11.pdf)

Read about others implementation of this principle for CT phantoms and iterative reconstructions:
* [_Rolstadaas L, Wasbø E, Variations in MTF and NPS between CT scanners with two different IR algorithms and detectors, Biomed. Phys. Eng. (2018) Express 4 025009_](http://iopscience.iop.org/article/10.1088/2057-1976/aa99ea/pdf)
* [_Richard et al, Towards task-based assessment of CT performance, Med Phys 39:7 (2012), pp4115-22_](http://www.ncbi.nlm.nih.gov/pubmed/22830744)
* [_Takenaga et al, MTF measurement of CT images by use of a circular edge method with a logistic curve-fitting technique, Radiol Phys Technol (2015) 8:53-59_](http://www.ncbi.nlm.nih.gov/pubmed/25142743)

To minimize noise in the MTF measurements from circular edge there are several options that all can be used alone or in combination in imageQC:
* [Sampling from more than one slice](#sampling-from-more-than-one-slice)
* [Curvefitting of a smoothed LSF and subsequent correction of this smoothing](#curvefitting-of-lsf)
* [Removing noise from the tails of LSF](#removing-noise-from-the-tails-of-lsf)

### Sampling from more than one slice
Data from all marked images or all images (if none marked) are sampled together. If you want MTF slice by slice you will need to repeat for each image and keep only one image marked at the time.

Be aware that a cylinder should be accurately aligned with the central axis when sampling from many images. A misalignement might blur the total MTF. Watch the overlayed x/y profiles to detect a skew.

### Curvefitting of LSF
The edge spread function (ESF) is temporarly smoothed by a gaussian smoothing filter (hardcoded at the moment with sigma equal to half the original pixelsize). Then the LSF will be fitted to a double gaussian (it is double to allow for edge enhancement). The MTF is calculated from the fourier transform of this double gaussian function and corrected by the fourier of the temporary smoothing filter. Compare the gaussian fit with the smoothed LSF to verify the fit (plotting LSF). Compare the gaussian MTF to the discrete MTF to verify the gaussian MTF. A difference might reflect a incorrect fit or a successful noise-reduction. Read more of this method in [_Rolstadaas L, Wasbø E, Biomed. Phys. Eng. (2018) Express 4 025009_](http://iopscience.iop.org/article/10.1088/2057-1976/aa99ea/pdf)

### Removing noise from the tails of LSF
To remove noise from the tails of the discrete LSF one can fade out and cut the curve. The curve starts to fade out a distance (A x FWHM) from the center of LSF and fades gradually off an additional distance (B x FWHM). A and B is set by the user.

### Warning
With a cylinder of air (or cylinder in air): Note that with a very noisy image and/or with edge enhancement you might get a cutoff in your signal for pixels supposed to have values lower than -1024. Watch the sorted pixel values to detect truncated signal (see illustration below) and don't use those results. The LSF will be asymmetric, though fitted to a symmetric double gaussian. The MTF will be underestimated. We tend to use the Teflon insert when checking the MTF routinely with this method.

In the figure below the sorted pixelvales are plotted for the air cylinder in Catphan imaged with thin slices and sharp filter. The image is noisy, but the noise is truncated in air for values lower than -1024 HU. The edge spread function is affected by this and the results should not be used.
<img width="1200" src="https://github.com/EllenWasbo/imageQCpy/assets/16964680/55ccbe32-2245-4e71-a368-9ea029f3563d">

