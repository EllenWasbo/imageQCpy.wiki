<!-- WIKIDOC PDFONLY
<h2 class="breakbefore">###_WIKIDOC_TITLE_###</h2>
WIKIDOC PDFONLY -->

Some essential information from the DICOM header will always be read into memory (e.g. modality, frame number if multiframe, pixel size, image shape and more).

In Settings under DICOM tags you can edit how imageQC interpret and use the DICOM tags. Read more about this in Settings.

In the lower left corner DICOM header information is displayed (according to Settings > Config folder > DICOM tags > Special tag patterns > DICOM_display

Here are also a toolbar with some options:

![image](https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/tags.png?raw=true)
View the full DICOM header. (Currently not possible to search in text, but Ctrl+A to select all and copy to your favorite text editor).

![image](https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/copy2clipboard.png?raw=true)
!!Not implented yet!! Copy user specified DICOM header info pr image to table in clipboard (can be pasted to Excel). Use saved lists of DICOM header informations and formats (Settings > Config folder - DICOM tags > Tag patterns - format) or create and/or save new patterns.

![image](https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/fileCSV.png?raw=true)
!!Not implented yet!! Same as above, but save to .csv file.


