<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[code in ui/generate_report.py]   (since version 3.1.3)_

The report generator to customize templates for printable reports can be found from File menu - Generate HTML report <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/report.png" height="30px" />.

The purpose is to facilitate generating standardized pdf reports. Also, these templates offer a convenient method to display multiple images or result-images, side by side when looking for an overview or visualize differences.

The report is generated using html-codes which can be printed as pdf. You will not have to know how to write html to create the report template as a number of elements is auto-generated, but to force the layout you may benefit from html-knowledge. Also, a default html head with css (styling information) is included to give a pretty layout without any css competence.

NB - If the layout is lost when you go to Print to PDF: Make sure that the print (advanced) settings have the Background graphics checked.

These are the type of elements that can be added 
<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/add.png" height="30px" /> to the report:
<table style="margin-left: 50px;margin-right: 50px;border: 1px solid gray;">
<tr><td>html_element</td><td>Add html code or plain text with an optional header text.</td></tr>
<tr><td>html_table_row</td><td>Add a row to add elements side by side.</td></tr>
<tr><td>result_table</td><td>Add a result table (or supplement table) from one of the calculated tests.</td></tr>
<tr><td>result_plot</td><td>Add one of the available result plots for a given test.</td></tr>
<tr><td>result_image</td><td>Add one of the available result images for a given test</td></tr>
<tr><td>image</td><td>Add a display of all loaded input images.</td></tr>
</table>

While generating the report, the active image, active test and view is updated in the main window to generate the displays and copy these to the report. (Images and plots will be added as base64 strings such that the report can be saved as one standalone file). Note that you may configure default window levels and colormaps within the Parameterset. Go to Settings - Parameters sets - Result image display overrides (separate tab). 

A note (plain text or html code) can also be added before or after each element as a comment or extra information. Use the 
<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/file.png" height="30px" /> button.

Below is the first page of an example report together with the report generator. The first two template elements are default (editable) elements:
* the header and imageQC icon added as a table of two cells. Tip: change the img url to the url of your hospital logo.
* a right aligned text containing some imageQC specific hash-codes (#TODAY and #USERNAME and #VERSION) to add text indicating when the report was generated, by whom and using which version om imageQC.

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/5_rep_1.png" width="1200" />

The element with header "Acquisiton" is added as type _html_element_ with the imageQC specific hash-code to extract DICOM header information. The available DICOM elements to use in the report is the same as in the DICOM header display in the main window. A table of selected tags can be auto-created.

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/5_rep_2.png" width="700" />

Next, the element with header "Images" is a element type _image_ and takes all loaded images and display these with a given number of images pr row.

For the specific tests result table, plots and result images can be added to the report. The black header with the test name will automatically be added. 

If using a QuickTest template with specified names for the images these specified names will be used in the report, else auto-generated image names will be used (img0, img1....). In the example above the four input images are named using QuickTest template (rightclick the image to set the name).

The next image is another simple report sample where eight gamma camera images is sorted by frame (detector) and acquisition date to visualize a change in artefacts over time. The result image is displayed setting the width pr image to 12% to make sure eight images fit on one row. A note is also added using the add note tool for the element <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/file.png" height="30px" />.

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/5_rep_3.png" width="1200" />