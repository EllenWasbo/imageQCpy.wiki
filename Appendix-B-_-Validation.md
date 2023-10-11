<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

One of the ambitions with imageQC is to provide the user with the options to validate the results. The user may inspect the pixel values in the image, setting window levels, zooming and plotting profiles. The user may also select different plots that visualize the calculation process. imageQC is provided with the warranty that the programmer has done her best to get everything correct, but no warranty that everything works correctly and without bugs. As a user you are strongly encouraged to report issues to help us all to get it right.

When adding or optimizing tests, litterature about the tests are studied to find the most accurate, robust, effective and userful methods. Optimization never ends, but if optimization result in changed output the users will be warned via the [commit messages](https://github.com/EllenWasbo/imageQCpy/blob/main/commit_messages.md) (as ~ release notes).

In general, validation of tests are performed by comparing the intermediate calculations to expected outcomes.

For some tests, more thoroughly validation have been performed as described below.

## MTF calculations
During the development of imageQC (IDL version) the MTF calculations were highly tested against simulated noisy images smoothed with known point spread functions to be able to test the results against the expected MTF curve. Robustness to real data were performed with available test data having different levels of noise and image sharpness and for different modalities. When converting these algorithms to Python, the IDL version served as a reference when calculating MTF from different types of images. Also, the gaussion method versus the discrete method will always serve as two comparable methods available to the user as curves to validate the results.

## NM uniformity with curvature correction (Siemens)
Intrinsic calibration at a short distance, as it is performed on Siemens gamma cameras, use curvature correction before calculating the uniformity. Save screen uniformity results calculated by the vendor software for two Siemens gamma cameras have been compared to the results calculated with imageQC (letting imageQC perform the curvature corrections). See results for three days of calibration below. All numbers show the same tendencies. Taking into account all the details in choises that can be made differently in the process of curvature correct, setting the UFOV and perform the corrections described in the NEMA protocol these differences has been regarded acceptable.
<img width="1000" src="https://github.com/EllenWasbo/imageQCpy/assets/16964680/2c5bf2ce-739f-4214-92ce-69f0ed384e8d" \>

## PET - recovery curves
For EARL accreditation image results are sent for validation of recovery coefficients. imageQC offer the option to validate the images before uploading the images to the accreditation portal. The results from imageQC were compared to the results found in the online portal for our local PET scanner. SUVmean results were very similar (differences within 1-2%). SUVpeak results were also very similar for the smallest ROIs. For the larger ROIs SUVpeak differs more (3-11%). This can be explained by EARL using a different SUVpeak definition (searching the sphere with 12mm diameter having the highest uptake). imageQC currently reads the average uptake in 1cc sphere (diameter 12.9mm) centered at the pixel with maximum SUV. This is likely to cause differences with imageQC having a lower SUVpeak seen in the figure below. imageQC will be optimized in later versions to use the same SUVpeak definition as EARL.
<img width="1000" src="https://github.com/EllenWasbo/imageQCpy/assets/16964680/024cfbb2-d995-44bd-9a32-a10fa55cd901" \)
