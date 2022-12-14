ImageQC - a tool for the medical physicist in Quality Control and inspection of images from medical imaging devices. Tests for CT, Xray, MR and nuclear medicine (planar, SPECT, PET) are implemented. Also, some vendor QC reports can be read to extract data of interest.

ImageQC was previously only available coded in IDL ([here is the IDL version](https://github.com/EllenWasbo/imageQC/wiki)), but from version 3 this software is converted and will continue using Python. Currently an alpha-version is available with some functions missing still and not fully validated. Get notified on new versions by sending me an e-mail (ellen.wasbo(-the-curly-a-)sus.no and I'll put you on the notify-list.

The ambitions for imageQC
* implement a wide specter of tests with flexible test parameters
* having flexible visualization options to facilitate troubleshooting
* options to save test-settings and output-settings to automate repetitive tasks (both fully automated and semi automated with options to manual input)
* tool to handle DICOM-related issues
 * rename DICOM-files based on header content
 * move DICOM-files into folders based on header content
 * move DICOM-files out of nested folders
* extract data from vendor QC reports (.pdf, .xml, .txt files)

Use the sidebar to navigate to the different wiki-pages or download the manual as pdf (not ready yet).
