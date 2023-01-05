<!-- WIKIDOC PDFONLY
<h2 class="breakbefore">###_WIKIDOC_TITLE_###</h2>
WIKIDOC PDFONLY -->

NB - in alpha version - keep backups of the files if you have put effort into it. I've seen issues saving empty files on changes, but have not succeeded reproduce the error to find a fix for it. 

In the Settings dialog window local settings (specific to user) and global settings available to multiple users can be viewed and edited.

## Local settings (User Preferences)
The main purpose of these settings is to give the system information about where to find the global settings = the config folder. The config folder can be shared between many users if located on a path available to all the users.
In addition the user preferences can set font size for GUI and an option to use dark mode.
Current annotation settings (font size, linewidth) will also be saved when the program is closed.
The settings is saved as user_perferences.yaml (can be read in any text editor) in C:\Users\username\AppData\Roaming\imageQC (or similar path - might differ from system to system) or at startup you can choose to save it to C:\temp\imageQC (if sharing computer with others and/or the username folder is deleted on log off).
If imageQC cannot find user preferences in AppData or Temp you will be asked to generate a new user preferences file and link to the config folder.

## Global settings (Config folder)
While editing the default settings, changes will be saved to .yaml files in the Config folder. If multiple users save to the same files they will be warned (hopefully...not fully tested with multiple users yet).

### DICOM tags

To make specific DICOM tags available in imageQC these need to be defined in Settings > DICOM tags. Any changes will be saved to tag_infos.yaml
Each tag is given a name (typically the keyword as specified for the tag - see [dicom.innolitics.com](https://dicom.innolitics.com/)).
If there are multiple definitions for the same tag name, imageQC will try the different definitions until a value is found. imageQC uses [pydicom](https://pydicom.github.io/) which need information on both the tag number and the sequence if the tag is within a sequence.
Some of the rows in DICOM tags are protected because imageQC rely on these to exist. If you edit the .yaml file in a text editor - be careful to remove tags with protected=True.

### Special tag patterns
Define which DICOM tags to display in file list (if list files as Format pattern), as annotations on images and in the list of DICOM header information at the bottom left panel.

### Tag patterns format
Save tag patterns optionally with formatting information to be reused for renaming files or exptracting tables of DICOM header data.

### Rename patterns
Save tag patterns to rename subfolders and files based on DICOM header data. See also the subprogram [Rename DICOM]()

### Tag pattens sort
Save tag patterns with a sort flag (ascending ar descending) to be reused for sorting images based on DICOM header data.

### Parameter sets / output

### QuickTest templates

### Automation

### Import settings

### Templates DICOM

### Templates vendor files
