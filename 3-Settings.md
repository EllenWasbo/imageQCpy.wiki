<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[gui code in folder config and for settings manager gui: ui/settings.. (many files) ]_

Open the Settings manager from the main menu (Settings) or from any of the <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/gears.png" width="30" /> buttons.

The Settings manager can be used to view and edit [local settings](#local-settings-user-preferences) (specific to user) and [global settings](#global-settings-config-folder)) (available to multiple users through a shared config folder).
[Watch startup demo-video in imageQC channel on youtube showing how local and global settings are saved.](https://youtu.be/7ZsV5jduXf8?si=Mu5v0PxWA1iOlCbI)

* [Local settings](#local-settings-user-preferences) - User Preferences
* [Global settings](#global-settings-config-folder) - config folder (Optionally shared)
  * [DICOM tags](#dicom-tags) and how these are read
    * [Special tag patterns](#special-tag-patterns) - for informative display
    * [Tag patterns format](#tag-patterns-format) - for formatting how tags are read and used
    * [Rename patterns](#rename-patterns) - for automatic renaming of files and folders
    * [Tag patterns sort](#tag-patterns-sort) - for sorting DICOM files
  * [Digit templates](#digit-templates) - for reading text in image (test Num)
  * [CT attenuation tables](#ct-attenuation-tables) - to estimate effective energy in CT test CT number
  * [Parameter sets / output](#parameter-sets-output) - for defining how to analyse and what to output as text
  * [QuickTest templates](#quicktest-templates) - for defining which test to apply on which image(s)
  * [Report templates](#report-templates) - templates for printable reports
  * [Automation](#automation) - combining the above for effective automation

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/3_settings_overview.png" width="1200" />

## Local settings (User Preferences)
The main purpose of the local settings is to give your current computer information about where to find the global settings = the config folder. The config folder can be shared between many users if located on a path available to all the users.<br>
<br>
In addition, the user preferences can set font size for the user interface. Current annotation settings (font size, linewidth) will also be saved when the program is closed, assuming this is the user preferred settings.<br>
<br>
The local settings is saved in a file called user_perferences.yaml (format can be opened in any text editor). The location of the file (path displayed in Settings manager - Local Settings) might differ from system to system or on your selections from the first time opening imageQC on the current computer.<br>
<br>
If imageQC cannot find user preferences in the expected locations you will be asked to generate a new user preferences file and option to link to the config folder.

## Global settings (Config folder)
While editing all other settings, changes will be saved to .yaml files in the Config folder. If multiple users, through Local Settings, have a link to the same Config Folder, they will work on the same files. If the users try to save to the same files at the same time they will be warned (hopefully... - not fully explored yet).<br>
<br>
If the config folder is located on sharepoint/Teams. See more about this under [Automation](#automation).

### DICOM tags

To make specific DICOM tags available in imageQC, these need to be defined in Settings > DICOM tags. Any changes will be saved to tag_infos.yaml
Each tag is given a name (typically the keyword as specified for the tag - see [dicom.innolitics.com](https://dicom.innolitics.com/)).
If there are multiple definitions for the same tag name, imageQC will try the different definitions until a value is found. imageQC uses [pydicom](https://pydicom.github.io/) which need information on both the tag number and the sequence if the tag is within a sequence.

[Watch demo-video in imageQC channel on youtube with tutorial on how to add tags.](https://youtu.be/0IfqDrGQg4Q?version=3&vq=hd1080)

Some of the rows in DICOM tags are protected because imageQC rely on these to exist. If you edit the .yaml file in a text editor - be careful not to remove tags with protected=True especially if that leaves no tag with that name.

### Special tag patterns
Define which DICOM tags to display in specific views. All tag patterns are defined per modality.<br>
<br>
**Annotate**<br>
Tags (if any) added to this tag pattern will be annotated to the image in the main window. You may turn on/off the annotation and set the font size of the annotation from the image toolbar (Edit annotations).<br>
<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/3_settings_special_tag_annotate.png" width="1000" /><br>
<br>
**DICOM_display**<br>
Tags added to this tag pattern will shown up in the list in the lower left corner of the main window when an image is displayed. The tags will be separated into a general attribute list and a modality specific list depending on whether it is defined as a general tag or modality specific tag in Settings - DICOM tags. The general tags are marked with blue color in the list from where the tags are selected. The default list of tags for DICOM_display is quite large. You may minimize and sort the list to have the most important parameters at top.<br>
<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/3_settings_special_tag_dicom_display.png" width="1000" /><br>
<br>
**File_list_display**<br>
Tags added to this tag pattern will define how the files are displayed as text in the file list. The "Format pattern" option has to be selected (default) in the "List files as" dropdown menu in the main toolbar.<br>
<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/3_settings_special_tag_filelist.png" width="1000" /><br>

### Tag patterns format
Save tag patterns optionally with formatting information to be reused for renaming files or extracting tables of DICOM header data.

### Rename patterns
Save tag patterns to rename subfolders and files based on DICOM header data. See also the subprogram [Rename DICOM](https://github.com/EllenWasbo/imageQCpy/wiki/7-Rename-DICOM-files)

### Tag pattens sort
Save tag patterns with a sort flag (ascending or descending) to be reused for sorting images based on DICOM header data.

### Digit templates
This is used for configuring a simple version of text recognition for the purpose of reading text from QC savescreens on Siemens gamma cameras. It might work for other pixelated fonts too. More complex text recognition methods could have been used, but so far the ones I have found involve more complicated imports and installations/configuration possibly not available to all depending on how strict your IT-department is. So for now I've kept this simple to fulfil the one known purpose.

[Watch demo-video in imageQC channel on youtube with tutorial on using such templates.](https://youtu.be/RGqG9ZPWPKs?si=ZeD3kwTyGCDCsl1s)

### CT attenuation tables
Add or edit the default named materials. For each named material to be used in estimation of effective energy in CT test - CT number, the mass density and the attenuation pr energy table has to be defined. A set of default values is set for materials used in Catphan. Densities and compound data were found from the Catphan 700 Product Guide. The attenuation was looked up using [NIST XCOM](https://physics.nist.gov/PhysRefData/Xcom/html/xcom1.html) extracting total attenuation with coherent scattering for energies in range 20 to 200 keV. keV resolution varies from 1 to 5 keV with 1 keV resolution between 40 and 90 keV. The data can be exported and edited. See details with instructions on how to prepare new or changed data in Settings.

### Parameter sets / output
Parameters for tests (e.g. ROI sizes, ROI positions, selected methods specific to each test) can be saved in parameter sets. 
Output settings are also saved together with these parameters. The output settings define general settings for copy tables in GUI to clipboard 
(e.g. decimal mark, include headers, transpose table). The output settings can also specify how to output when [QuickTest](4-Image-Tests#using-quicktest) option is used.
Since version 3.1.20, also default window level and colormap for the result images is possible to configure and save together with the parameterset. Find the tab "Result image display overrides".

[Watch demo-video in imageQC channel on youtube with tutorial on how to configure output from QuickTest.](https://youtu.be/uAvOPBkcsqQ?version=3&vq=hd1080)

### QuickTest templates
The QuickTest template define which tests to perform on a set of images - used for tests repeated periodically. All results are summed into one row
or one column to facilitate plotting of trends. Read more in [the chapter about image tests](4-Image-Tests#using-quicktest).

### Report templates
The Report templates are used to generate printable reports. These templates are created and edited using the report tool found from the File menu or the top main toolbar. In Settings, one can see the content, rename, delete and change order of templates. Read more in the [chapter about reporting](5-Generate-printable-HTML-report).

### Automation
Constancy testing generate frequent data in a repetitive manner. imageQC provide solutions to automate the analysis of these images/results, appending resulting values ([of your choice](https://www.youtube.com/watch?v=uAvOPBkcsqQ&list=PLCyCj08eh0OPyEv4qTap4mvoSbFvXGAhR&index=2)) into .txt files. imageQC just need you to provide the incoming images in a folder. imageQC will read the DICOM headers of those files, rename and move them according to what you have specified in your templates. Trendlines based on the resulting .txt files can be visualized using [imageQC_dash](https://github.com/EllenWasbo/imageQC_dash/wiki).
* <b><u>Regarding Sharepoint/OneDrive/Teams:</u></b> Typically one will share files using Sharepoint and Teams. Then the path to different files will be different from user to user. Please use the option in Teams "Add shortcut to OneDrive" and select saved paths for automation via your OneDrive. Then the paths will contain the text "C:/Users/_username_/OneDrive". On startup imageQC will identify these paths and temporarily change the username to the currently logged in user.
* <b><u>Import settings:</u></b> Specify the folder where incoming DICOM-files are gathered. Define how to rename the incoming DICOM files based on DICOM header. Optionally define DICOM parameters that will trigger deleting incoming files (e.g. SR files, Patient Protocol files). Define log options (append or overwrite). Define filter on old images (our autoforward function from PACS tend to send also old images from time to time).
* <b><u>Templates DICOM:</u></b> Define settings for how to recognize images for a specific test (e.g. station name or more if different test regimes at the same equipment) and where to put those files during import of incoming DICOM files. Define parameterset and QuickTest template to define how to analyse the images, where and how to output the results.
* <b><u>Templates vendor files:</u></b> These templates are meant for vendor-report inputs. Define where to find the reports, type of report and output path.
* <b><u>Dashboard settings (used by [imageQC_dash](https://github.com/EllenWasbo/imageQC_dash/wiki)):</u></b> Configure the url (host and port) for displaying trends from Automation results in dashboard. You may also configure displayed text and add your hospital logo. 
* <b><u>Limits and plot templates:</u></b> Configure tolerance limits and plot settings (for imageQC_dash) for the Automation results. Please generate some results before creating this template. The template reads the columns of the result file and give the option to define tolerance values for each of the columns. If tolerance limits are violated this will be stated in the Automation log and also appended to a warning file, if defined in the Automation template. The warnings sent to the warning file can be set to trigger an email notification using M365. See [Appendix D](https://github.com/EllenWasbo/imageQCpy/wiki/Appendix-D-_-Power-Automate-flow-from-email-when-warnings.txt-change) for an explanation on how to set up an Power Automate flow to achieve this. <br>
In addition to the tolerance limits, one may, for each column set the Y-range for the plots using imageQC_dash. Columns with comparable parameters may be grouped together in one plot. Columns may also be hidden from the dashboards.
