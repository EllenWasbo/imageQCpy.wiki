<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

## MTF from 2d line or edge
The 2d image of a slanted line or edge is used to calculate MTF for different modalities. 

## MTF from 3d line
To calculate MTF from a wire (in CT) or a capillary tube (SPECT) the following method is used:

- The images are sorted by z-position and the 3d ROI matrix is summed in x and y direction to form 2d matrixes.
- MTF is calculated for each of these 2d matrixes as discribed above.

