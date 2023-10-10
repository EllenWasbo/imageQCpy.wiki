<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

In general the tests are compared to more manual methods if available. Also during coding the results step by step is compared to expected outcome. In the conversion process from IDL version of imageQC to python version the results were compared and, for some tests, improved in terms of robustness and automation options.

For some specific tests comparison to established methods were available and presented here.

## PET - recovery curves
For EARL accreditation image results are sent for validation of recovery coefficients. Personally I prefer validating the images before uploading the images to the accreditation portal and thus this is implemented in imageQC.<br>
The results from imageQC were compared to the results found in the online portal for our local PET scanner. SUVmean results were very similar (differences within 1-2%). SUVpeak results were also very similar for the smallest ROIs. For the larger ROIs SUVpeak differs more (3-11%). This can be explained by EARL taking SUVpeak from the VOI giving the highest uptake. imageQC is currently calculating SUVpeak from the 1cc centered at SUV max. For the larger spheres this is likely to cause differences. imageQC will be optimized in later versions to search the highest SUVpeak.
