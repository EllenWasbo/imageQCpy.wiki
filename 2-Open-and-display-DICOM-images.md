<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[code in ui/open_multi.py]_

* [Open images - the options](#open-images)
* [Advanced selection of files based on DICOM header](#advanced-selection-of-files-based-on-DICOM-header)
* [Edit image display](#edit-image-display)
* [Edit DICOM header display](#edit-dicom-header-display)

## Open images
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/open.png?raw=true" height="30px" /> The standard option to select file(s) from one folder. By default it will filter files with the extension .dcm, but change to 'All files' to be able to select other extensions used for DICOM files.
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/openMulti.png?raw=true" width="30px" /> Advanced selection of files from a folder that might have multiple subfolders containing DICOM images. Read more about this option below.
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/play.png?raw=true" width="30px" /> Open files using automation-templates for effectively analysing images on a routine basis (constancy controls). Read more about this in [chapter about automation](8-Automation).

You can also open DICOM images by drag and drop files onto the file list. (Might not work if you are not running as administrator? At least it does not work on my hospital computer....)

Use the checkbox "Append" (top toolbar) to set whether the new files should be appended to the list of already opened images or replace them.

imageQC will switch to the modality defined in the DICOM header of the first selected image. If the modality is type Xray, but with a slice thickness given in the DICOM header, CT modality is assumed (typically CBCT). If the modality is type NM with a slice thickness, SPECT is assumed.

## Advanced selection of files based on DICOM header
Press <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/openMulti.png?raw=true" width="30px" /> to display the dialog for openening DICOM images from multiple folders/subfolders. All images found within the selected folder will then be sorted into groups defined by the DICOM header tag pattern. The groups will be listed in the groups list and the images for the selected group will be listed in the image list. The images will be displayed in list by DICOM header information as defined per modality in Settings - DICOM tags - Special tag patterns - File_list_display (same as used in File list in main window if "Format pattern" is selected in the "List files as" dropdown menu).

Now select one or more groups and add images to the "images to open" list by using one of the selection patterns and press "Add images to list using pattern >>". You can also selecting the images manually and push with the >> button. The pattern with zpos can be used for tomographic images with z-position defined in the DICOM header.

The tag pattern for grouping images can be edited using non-modality spesific tags. To use modality specific tags, create the tag pattern in Settings (Tag pattern format) and import <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/import.png?raw=true" width="30px" /> the tag pattern.

<img width="722" alt="image" src="https://github.com/user-attachments/assets/65f62e40-1b4b-40b4-96a5-5d8ca1ae2185">

## Edit image display
The images will be displayed using the matplotlib-package together with some standard tools from matplotlib (toolbar to the left) and with options specific to imageQC (toolbar to the right).
<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/img_display.png" width="1000" />

### Edit window level
By default the window level is set to the window level settings defined in the DICOM header. The pixel value histogram will display the frequency of pixel values and can be used to limit the window level for optimal contrast using the sliders.
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/minmax.png?raw=true" height="30px" /> Set window level to min/max in image.
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/minmax_center.png?raw=true" height="30px" /> Set window level to min/max in the central part of the image. This is a quick way to find reasonable window level for many situations where very low or high pixel values at the outer part of the image. The central part = half the dimension in both directions.
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/range.png?raw=true" height="30px" /> Set window level to average +/- one stdev from the image.
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/fileDCM.png?raw=true" height="30px" /> Will set window level back to the window level settings defined in the DICOM header (if found).
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/edit.png?raw=true" height="30px" /> Open a dialog box to set window level by numbers.
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/locked.png?raw=true" height="30px" /> <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/unlocked.png?raw=true" height="30px" /> As default the window level is updated for each image displayed. To keep (lock) the window level when selecting images, make sure to set the icon to locked.

To select a specific region of the image to set the window level above, use <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/rectangle.png?raw=true" height="30px" /> from the toolbar above the image to define the region of interest.

### Edit view
The first (left) toolbar above the image have standard buttons from the matplotlib library. Read more about these in [here](https://matplotlib.org/3.2.2/users/navigation_toolbar.html)

The second (right) toolbar:
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/refresh.png?raw=true" height="30px" /> Force refresh of image if needed.
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/colorbar.png?raw=true" height="30px" /> Select colorbar for the image from a typical list. A longer list of colormaps can be found from the "Figure options" button in the left toolbar (tab "Images, etc.", Colormap).
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/rectangle.png?raw=true" height="30px" /> Activate this rectangle tool to define a rectangular part of the image for setting window level or when defining ROIs in test ROI or Num.
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/projections.png?raw=true" height="30px" /> Projections tool are made for tomographic images and generate intensity projections (average or maximum) from the images and if any results per image can be found in the results table, these can be displayed along with this AIP or MIP. Useful for displaying mAs or CTDI profile for CT images when studying behavior of automatic exposure control. Images will automatically be sorted by the z-position.
![image](https://github.com/EllenWasbo/imageQCpy/assets/16964680/c9ea6eaa-fb9d-4f46-9a39-fda846e60c01)

* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/profile.png?raw=true" height="30px" /> Activate the profile tool to be able to draw a line in the image and the pixel value profile for this will pop up in a new window.
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/sigma.png?raw=true" height="30px" /> <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/xmean.png?raw=true" height="30px" /> Activate this tool to display a sum or an average of the selected images.
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/edit.png?raw=true" height="30px" /> Edit annotations (font size, line thickness, turn on/off annotations, turn on/off axis).
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/layout_maximg.png?raw=true" height="30px" /> <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/layout_resetimg.png?raw=true" height="30px" /> Set layout to maximize the image. Note also that all blue lines are dragable to adjust the size of different panels.

## Edit DICOM header display
Some essential information from the DICOM header will always be read into memory (e.g. modality, frame number if multiframe, pixel size, image shape and more).

In Settings <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/gears.png?raw=true" width="30px" /> under DICOM tags you can edit how imageQC interpret and use the DICOM tags. Read more about this in [Settings](3-Settings).

Images will be **annotated** with DICOM information if the Annotate tag pattern is set for the current modality. The Annotate tag pattern can be edited in Settings > Config folder > DICOM tags > Special tag patterns > DICOM_display. Changes to the pattern will have no effect on already loaded images.

To hide these annotations or change font size of the annotations,  edit this with <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/edit.png?raw=true" width="30px" /> in the right upper image toolbar. These settings are saved as your user preferences when you close the program.

The **file list** can display each image as file path or a combination of DICOM header information. Select "file path" or "Format Pattern" from the dropdown "List files as" in the top toolbar. The DICOM header information to display will be according to Settings > Config folder > DICOM tags > Special tag patterns > File_list_display. Changes to the pattern will have no effect on already loaded images.

In the lower left corner **DICOM header information** is displayed. Which information to display can be edited in Settings > Config folder > DICOM tags > Special tag patterns > DICOM_display. Changes to the pattern will have no effect on already loaded images. The default is all tags general to all modalities and tags for the given modality.

In the DICOM header information panel you can also find a toolbar with some options:

* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/tags.png?raw=true" width="30px" /> View the full DICOM header. (Currently not possible to search in text, but Ctrl+A to select all and copy to your favorite text editor).

* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/copy2clipboard.png?raw=true" width="30px" /> Copy user specified DICOM header info pr image to table in clipboard (can be pasted to Excel). Use saved lists of DICOM header informations and formats (Settings > Config folder - DICOM tags > Tag patterns - format) or create and/or save new patterns.

* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/fileCSV.png?raw=true" width="30px" /> Same as above, but save to .csv file.

