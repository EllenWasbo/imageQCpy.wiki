<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[code in ui/rename_dicom.py and uses RenamePatternWidget from ui/settings_dicom_tags.py]_ 

When exporting DICOM files from PACS or directly from the system, the file names tend to be cryptical. ImageQC offer the option to rename files (and folders of DICOM files) based on the DICOM header information.
The Rename DICOM module <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/rename_dicom.png?raw=true" height="30px" /> can be reached from the File menu or from the top toolbar. 

In addition to rename DICOM files the Rename DICOM module can also gather DICOM files <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/gather.png?raw=true" height="30px" />
from multiple subfolders or sort files into subfolders <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/split.png?raw=true" height="30px" /> based on matching parameters from the DICOM headers.

See example screenshot below for renaming Xray images by date, time, kVp and mAs.
<img src="https://user-images.githubusercontent.com/16964680/233841289-81d46da6-2d35-4cfa-a31c-0a6aa515330b.png" width="1200" />
