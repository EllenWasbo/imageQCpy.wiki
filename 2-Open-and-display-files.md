<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[code in ui_main.py, ui_main_left_side.py, open_multi.py, dicom_inspect.py, open_automation.py]_

* [Open files - the options](#open-files)
* [Advanced selection of files based on DICOM header](#advanced-selection-of-files-based-on-DICOM-header)
* [Postprocessing](#postprocessing)
* [Edit image display](#edit-image-display)
* [Edit DICOM header display](#edit-dicom-header-display)

## Open files
<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/open.png" height="30px" /> (Ctrl + O) <br>
Open file(s) from one folder. <br>
Default filter is DICOM files with the extension .dcm. Some DICOM files use the .ima extension or no extension at all. Change filter to '.ima' or 'All files' to be able to select other extensions used for DICOM files. <br>
Change the extension to .raw to try to read raw image> files (non-DICOM). For these, you might have to specify the expected image shape. Tested for Decotron/Canon conventional xray .raw images where filname contain info on expected image shape.

* You may also open DICOM images by drag and drop files onto the file list. (Might not work if you are not running as administrator.)
* Use the checkbox "Append" (top toolbar) to set whether the new files should be appended to the list of already opened images or replace them.
* imageQC will switch to the modality defined in the DICOM header of the first selected image. If the modality is type Xray, but with a slice thickness given in the DICOM header, CT modality is assumed (typically CBCT). If the modality is type NM with a slice thickness, SPECT is assumed.

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/openMulti.png" width="30px" /> Advanced selection of files from a folder that might have multiple subfolders containing DICOM images. Read more about this option [below](#advanced-selection-of-files-based-on-DICOM-header).
<br><br>
<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/tags.png" width="30px" /> (Ctrl + H) <br>
Read/inspect DICOM header to either dump the full header to text or for select tags and nested sequences. If the input file is an SR file, the button "Parse ContentSequence of SR file" will turn active to show a compressed text version of this ContentSequence. See also about [SR tests](4_8-SR-tests) for other options for SR files.
<br><br>
<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/play.png" width="30px" /> Open files by using automation-templates for effectively analysing images on a routine basis (constancy controls). Read more about this in [chapter about automation](8-Automation).

## Advanced selection of files based on DICOM header
Press <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/openMulti.png" width="30px" /> to display the dialog for openening DICOM images from multiple folders/subfolders. All images found within the selected folder will then be sorted into groups defined by the DICOM header tag pattern. 

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/open_multi.png" width="1000" />

The groups will be listed in the groups list and the images for the selected group will be listed in the image list. The images will be displayed in list by DICOM header information as defined per modality in Settings - DICOM tags - Special tag patterns - File_list_display (same as used in File list in main window if "Format pattern" is selected in the "List files as" dropdown menu).

Now select one or more groups and add images to the "images to open" list by using one of the selection patterns and press "Add images to list using pattern >>". You can also selecting the images manually and push with the >> button. The pattern with zpos can be used for tomographic images with z-position defined in the DICOM header.

The tag pattern for grouping images can be edited using non-modality spesific tags. To use modality specific tags, create the tag pattern in Settings (Tag pattern format) and import <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/import.png" width="30px" /> the tag pattern.

## Postprocessing
Images can be inverted, flipped or rotated using the postprocessing tool <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/tool_invert.png" height="30px" />. These settings can be saved together with the parameterset and is further used during the analysis (not only for the visual display).

<!-- WIKIDOC PDFONLY
<div class="breakbefore"> </div>
WIKIDOC PDFONLY -->

## Edit image display
<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/img_display.png" width="1200" />

### Edit window level
By default the window level is set to the window level settings defined in the DICOM header. The pixel value histogram will display the frequency of pixel values and can be used to limit the window level for optimal contrast using the sliders.
* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/minmax.png" height="30px" /> Set window level to min/max in image.
* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/minmax_center.png" height="30px" /> Set window level to min/max in the central part of the image. This is a quick way to find reasonable window level for many situations where very low or high pixel values at the outer part of the image. The central part = half the dimension in both directions.
* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/range.png" height="30px" /> Set window level to average +/- one stdev from the image.
* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/fileDCM.png" height="30px" /> Will set window level back to the window level settings defined in the DICOM header (if found).
* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/edit.png" height="30px" /> Open a dialog box to set window level by numbers.
* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/locked.png" height="30px" /> <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/unlocked.png" height="30px" /> As default the window level is updated for each image displayed. To keep (lock) the window level when selecting images, make sure to set the icon to locked.

To select a specific region of the image to set the window level above, use <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/rectangle.png" height="30px" /> from the toolbar above the image to define the region of interest.

<!-- WIKIDOC PDFONLY
<div class="breakbefore"> </div>
WIKIDOC PDFONLY -->

### Edit view
The first (left) toolbar above the image have standard buttons from the matplotlib library. Read more about these in [here](https://matplotlib.org/3.2.2/users/navigation_toolbar.html).
* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/refresh.png" height="30px" /> Force refresh of image if needed.
* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/colorbar.png" height="30px" /> Select colorbar for the image from a typical list. A longer list of colormaps can be found from the "Figure options" button in the left toolbar (tab "Images, etc.", Colormap).
* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/rectangle.png" height="30px" /> Activate this rectangle tool to define a rectangular part of the image for setting window level or when defining ROIs in test ROI or Num.
* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/projections.png" height="30px" /> Projections tool are made for tomographic images and generate intensity projections (average or maximum) from the images and if any results per image can be found in the results table, these can be displayed along with this AIP or MIP. Useful for displaying mAs or CTDI profile for CT images when studying behavior of automatic exposure control. Images will automatically be sorted by the z-position.

![image](https://github.com/EllenWasbo/imageQCpy/assets/16964680/c9ea6eaa-fb9d-4f46-9a39-fda846e60c01)

* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/profile.png" height="30px" /> Activate the profile tool to be able to draw a line in the image and the pixel value profile for this will pop up in a new window.
* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/sigma.png" height="30px" /> <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/xmean.png" height="30px" /> Activate this tool to display a sum or an average of the selected images.
* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/edit.png" height="30px" /> Edit annotations (font size, line thickness, turn on/off annotations, turn on/off axis).
* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/layout_maximg.png" height="30px" /> <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/layout_resetimg.png" height="30px" /> Set layout to maximize the image. Note also that all blue lines are dragable to adjust the size of different panels.

<!-- WIKIDOC PDFONLY
<div class="breakbefore"> </div>
WIKIDOC PDFONLY -->

## Edit DICOM header display
Some essential information from the DICOM header will always be read into memory (e.g. modality, frame number if multiframe, pixel size, image shape and more).

In Settings <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/gears.png" width="30px" /> under DICOM tags you can edit how imageQC interpret and use the DICOM tags. Read more about this in [Settings](3-Settings).

Images will be **annotated** with DICOM information if the Annotate tag pattern is set for the current modality. The Annotate tag pattern can be edited in Settings > Config folder > DICOM tags > Special tag patterns > DICOM_display. Changes to the pattern will have no effect on already loaded images.

To hide these annotations or change font size of the annotations, edit this with <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/edit.png" width="30px" /> in the right upper image toolbar. These settings are saved as your user preferences when you close the program.

The **file list** can display each image as file path or a combination of DICOM header information. Select "file path" or "Format Pattern" from the dropdown "List files as" in the top toolbar. The DICOM header information to display will be according to Settings > Config folder > DICOM tags > Special tag patterns > File_list_display. Changes to the pattern will have no effect on already loaded images.

In the lower left corner **DICOM header information** is displayed. Which information to display can be edited in Settings > Config folder > DICOM tags > Special tag patterns > DICOM_display. Changes to the pattern will have no effect on already loaded images. The default is all tags general to all modalities and tags for the given modality.

In the DICOM header information panel you can also find a toolbar with some options:

* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/tags.png" width="30px" /> View or explore the DICOM header.
* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/copy2clipboard.png" width="30px" /> Copy user specified DICOM header info pr image to table in clipboard (can be pasted to Excel). Use saved lists of DICOM header informations and formats (Settings > Config folder - DICOM tags > Tag patterns - format) or create and/or save new patterns.
* <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/fileCSV.png" width="30px" /> Same as above, but save to .csv file.
