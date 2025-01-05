<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[code in ui/generate_report.py]   (since version 3.1.3)_

The report generator to customize templates for printable reports can be found from File menu - Generate HTML report <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/report.png?raw=true" height="30px" />.

The purpose is to facilitate generating standardized pdf reports. Also, these templates offer a convenient method to display multiple images or result-images, side by side when looking for an overview or visualize differences.

The report is generated using html-codes which can be printed as pdf. You will not have to know html to create the report template as a number of elements is auto-generated. Also, a default html head with css (styling information) is included to give a pretty layout without any css competence.

Below is the first page of an example report together with the report generator. The first two template elements are default elements:
* a table at top with two cells, a header text to the left and an image to the right (you may for example change the header text and the img url to the url of your hospital logo)
* a text containing some imageQC specific hash-codes #TODAY and #USERNAME and #VERSION to generate a standardized text on when the report was generated, by whom and using which version om imageQC.

<img width="783" alt="image" src="https://github.com/user-attachments/assets/499914a8-2b18-4f67-8ba7-137e37c66f6e" />

The element with header "Acquisiton" is added as a element type _html_element_ with the imageQC specific hash-code to extract DICOM header information. The available DICOM elements to use in the report is the same as in the DICOM header display in the main window.

<img width="446" alt="image" src="https://github.com/user-attachments/assets/7865a5a4-d56d-4bad-a8fa-5e7f41bfafb5" />

Next, the element with header "Images" is a element type _image_ and takes all loaded images and display these with a given number of images pr row.

For the specific tests result table, plots and result images can be added to the report. The black header with the test name will automatically be added. While generating the report the active images and active test and view is updated to generate the views and copy these to the report. The visualization settings in main window is therefor the settings used for the report. (For plots and images the images will be added as base64 strings such that the report can be saved as one standalone file).

If using a QuickTest template with specified names for the images these specified names will be used in the report, else auto-generated image names will be used (img0, img1....).

The next image is another simple report sample where eight gamma camera images is sorted by frame (detector) and acquisition date to visualize a change in artefacts over time. The result image is displayed setting the width pr image to 12% to make sure eight images fit on one row. A note is also added using the add note tool for the element <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/file.png?raw=true" height="30px" />..

<img width="922" alt="image" src="https://github.com/user-attachments/assets/6115e607-50a9-4a2d-833e-411820c38751" />