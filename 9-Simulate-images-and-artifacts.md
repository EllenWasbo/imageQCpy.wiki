<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[code in scripts/artifacts.py and ui/ui_dialogs.py]_

From the File menu: Add/manage simulated artifacts..-

Artifacts can be added to the currently active image or all loaded images. The artifacts will be applied for the different tests.
(Artifacts will be ignored for the projection tool.)

Image below with example of a circular artifact simulating an issue with a PMT for a gamma camera.
![image](https://github.com/EllenWasbo/imageQCpy/assets/16964680/2691a2ac-6072-4175-b3ba-9564cb7ef7a4)

Another example where the original signal of an image is set close to zero (multiplying twice with 0.001) and then adding two simulated line sources with different resolution. To view all added artifacts press the "View list..." button to see the parameters. Copying the text in this list to a Notepad and then copy the header (form x_offset ....) and the values to clipboard gives the opportunity to load these artifacts later.
![image](https://github.com/EllenWasbo/imageQCpy/assets/16964680/4a0a2aba-2cdf-45e2-865b-7ca6da688bac)