<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[code in ui/generate_report.py]   (since version 3.1.3)_

The report generator to customize templates for printable reports can be found from File menu - Generate HTML report <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/report.png?raw=true" height="30px" />.

The purpose is to facilitate generating standardized pdf reports. Also, these templates offer a convenient method to display multiple images or result-images, side by side when looking for an overview or visualize differences.

The report is generated using html-codes which can be printed as pdf. You will not have to know how to write html to create the report template as a number of elements is auto-generated, but to force the layout you may benefit from html-knowledge. Also, a default html head with css (styling information) is included to give a pretty layout without any css competence.

These are the type of elements that can be added <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/add.png?raw=true" height="30px" /> to the report:
<table>
<tr><td>_html_element_</td><td>Add html code or plain text with an optional header text.</td></tr>
<tr><td>_html_table_row_</td><td>Add a row to add elements side by side.</td></tr>
<tr><td>_result_table_</td><td>Add a result table (or supplement table) from one of the calculated tests.</td></tr>
<tr><td>_result_plot_</td><td>Add one of the available result plots for a given test.</td></tr>
<tr><td>_result_image_</td><td>Add one of the available result images for a given test</td></tr>
<tr><td>_image_</td><td>Add a display of all loaded input images.</td></tr>
</table>

While generating the report, the active image, active test and view is updated in the main window to generate the displays and copy these to the report. (Images and plots will be added as base64 strings such that the report can be saved as one standalone file).

A note (plain text or html code) can also be added before or after each element as a comment or extra information. Use the <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/file.png?raw=true" height="30px" /> button.

Below is the first page of an example report together with the report generator. The first two template elements are default (editable) elements:
* the header and imageQC icon added as a table of two cells. Tip: change the img url to the url of your hospital logo.
* a right aligned text containing some imageQC specific hash-codes (#TODAY and #USERNAME and #VERSION) to add text indicating when the report was generated, by whom and using which version om imageQC.

<img width="1000" src="https://github-production-user-asset-6210df.s3.amazonaws.com/16964680/400202663-499914a8-2b18-4f67-8ba7-137e37c66f6e.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20250105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20250105T203702Z&X-Amz-Expires=300&X-Amz-Signature=fc424df45e7c442b55302033ef3a55f698246051e3f072061232a1f1e1fb07f5&X-Amz-SignedHeaders=host">

The element with header "Acquisiton" is added as type _html_element_ with the imageQC specific hash-code to extract DICOM header information. The available DICOM elements to use in the report is the same as in the DICOM header display in the main window. A table of selected tags can be auto-created.

<img width="446" alt="image" src="https://github-production-user-asset-6210df.s3.amazonaws.com/16964680/400204388-7865a5a4-d56d-4bad-a8fa-5e7f41bfafb5.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20250105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20250105T204001Z&X-Amz-Expires=300&X-Amz-Signature=37c60b06a6ef3b9b1f1ea10238da61542d8cb3a3607636584cf8ed1ebcff9542&X-Amz-SignedHeaders=host">

Next, the element with header "Images" is a element type _image_ and takes all loaded images and display these with a given number of images pr row.

For the specific tests result table, plots and result images can be added to the report. The black header with the test name will automatically be added. 

If using a QuickTest template with specified names for the images these specified names will be used in the report, else auto-generated image names will be used (img0, img1....). In the example above the four input images are named using QuickTest template (rightclick the image to set the name).

The next image is another simple report sample where eight gamma camera images is sorted by frame (detector) and acquisition date to visualize a change in artefacts over time. The result image is displayed setting the width pr image to 12% to make sure eight images fit on one row. A note is also added using the add note tool for the element <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/file.png?raw=true" height="30px" />..

<img width="1200" alt="image" src="https://github-production-user-asset-6210df.s3.amazonaws.com/16964680/400206124-6115e607-50a9-4a2d-833e-411820c38751.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20250105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20250105T204037Z&X-Amz-Expires=300&X-Amz-Signature=b9148b917151a02ada7b9fff39487730baf7fe6e3cc4c48e1d9c603c16d5ed73&X-Amz-SignedHeaders=host" />