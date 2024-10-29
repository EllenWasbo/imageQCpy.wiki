<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[code in ui/open_multi.py]_

* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/open.png?raw=true" height="30px" /> The standard option to select file(s) from one folder. By default it will filter files with the extension .dcm, but change to 'All files' to be able to select other extensions used for DICOM files.

* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/openMulti.png?raw=true" width="30px" /> Advanced selection of files from a folder that might have multiple subfolders containing DICOM images. Read more about this option below.

* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/play.png?raw=true" width="30" /> Open files using automation-templates for effectively analysing images on a routine basis (constancy controls). Read more about this in [chapter about automation](8-Automation).

You can also open DICOM images by drag and drop files onto the file list. (Might not work if you are not running as administrator? At least it does not work on my hospital computer....)

Use the checkbox "Append" (top toolbar) to set whether the new files should be appended to the list of already opened images or replace them.

imageQC will switch to the modality defined in the DICOM header of the first selected image. If the modality is type Xray, but with a slice thickness given in the DICOM header, CT modality is assumed (typically CBCT). If the modality is type NM with a slice thickness, SPECT is assumed.

## Advanced selection of files based on DICOM header
Press <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/openMulti.png?raw=true" width="30px" /> to display the dialog for openening DICOM images from multiple folders/subfolders. All images found within the selected folder will then be sorted into groups defined by the DICOM header tag pattern. The groups will be listed in the groups list and the images for the selected group will be listed in the image list. The images will be displayed in list by DICOM header information as defined per modality in Settings - DICOM tags - Special tag patterns - File_list_display (same as used in File list in main window if "Format pattern" is selected in the "List files as" dropdown menu).

Now select one or more groups and add images to the "images to open" list by using one of the selection patterns and press "Add images to list using pattern >>". You can also selecting the images manually and push with the >> button. The pattern with zpos can be used for tomographic images with z-position defined in the DICOM header.

The tag pattern for grouping images can be edited using non-modality spesific tags. To use modality specific tags, create the tag pattern in Settings (Tag pattern format) and import <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/import.png?raw=true" width="30px" /> the tag pattern.

<img width="722" alt="image" src="https://github.com/user-attachments/assets/65f62e40-1b4b-40b4-96a5-5d8ca1ae2185">

