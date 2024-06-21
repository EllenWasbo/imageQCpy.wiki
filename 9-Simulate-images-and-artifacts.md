<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[code in scripts/artifacts.py and ui/ui_dialogs.py]_

From the File menu: Add/manage simulated artifacts..-

Artifacts can be added to the currently active image or all loaded images. The artifacts can be useful for testing aspect of specific tests and test settings. Artifacts and how these are applied to a set of images can be saved for reuse.

Artifacts can be generated as geometric shapes (circle/rectangle) with given value and with a given smoothing. The artifacts can be applied to the image by adding the value to the current pixel values or multiplying the image by the given value. One may also add noise as poisson noise based on the current pixel values. Multiple artifacts can be applied to the same image. For example one may first multiply the image by zero within a large rectangel and then add some value to a optionally smoothed shape, and then again apply noise and/or some extra geometrically shaped details.

Image below with example of a gamma camera image where the original pixel values are erased by multiplying with zero, then added value 1000 to the same area, adding poisson noise and adding circular artifact with smooth edges multiplying by value 0.92 (gradually closer to 1.0 at the border). This could simulate an issue with a PMT for the gamma camera.
![image](https://github.com/EllenWasbo/imageQCpy/assets/16964680/a89f8563-5a09-42e9-863e-4b9c075edff4)

Another example where the original signal of an image is set to zero and then adding two simulated line sources with different resolution (gaussian blur) and then added noise. (Note that the value 1 will always be added to the image before adding noise to avoid values too close to negative and NaN while generating the poisson noise.)

![image](https://github.com/EllenWasbo/imageQCpy/assets/16964680/58b99327-a119-4a7a-b4ed-8ca2c41532e1)

Giving no name to the artifacts will cause auto generated names. When editing the artifact settings, the name will be updated unless given a name that do not start with the geometric shape (circle, ring or rectangle). If given a specific name this will be kept when editing the settings unless the name is manually edited.

(Artifacts will be ignored for the projection tool.)