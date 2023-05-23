<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

[Improvements](#improvements)
* [User interface](#user-interface)
* [Automation](#automation)
* [Configuration](#configuration)
* [Renaming DICOM files](#renaming-dicom-files)
* [DICOM header display](#dicom-header-display)
* [DICOM test](#dicom-test)
* [ROI test](#roi-test)
* [Calculations](#calculations)

[Changes that might affect your established output](#changes-that-might-affect-your-established-output)
* [CT - ring artifact](#ct---ring-artifact)
* [NM – SNI](#nm--sni)
* [NM – scan speed](#nm--scan-speed)
* [MR – PIU](#mr--piu)
* [QuickTest – filename](#quicktest--filename)
* [Reading PDF from vendor QC tests](#reading-pdf-from-vendor-qc-tests)

[Currently missing](#currently-missing)

## Improvements
### User interface
Most of the user interface are kept conceptually, just modernized with the options that Python give.
Please not the blue lines which are sliders to click and drag different panels to enlarge or hide parts of the layout. Also find the reset button for the layout to get back to the original layout (from menu Layout or from the upper toolbar). Both the image panel and the Results panel have a enlarge <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/layout_maximg.png?raw=true" height="30px" />/resize <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/layout_resetimg.png?raw=true" height="30px" /> button on the upper left toolbar.

### Automation
The python version is prepped (but not fully tested yet) for running automation from codeline i.e. make possible to initiate image import and run automation-templates at a given time interval (like automation for real).
Added functionalities during import from image pool (Settings – Automation – Import settings):
-	Auto delete unnecessary incoming DICOM files based on given DICOM tag values
-	User definable renaming of the files (based on DICOM tags)
Added functionalities to automation templates:
-	Option to deactivate templates without deleting them.
-	Option to add more than one extra DICOM criteria (in addition to the StationName)

### Configuration
Most of the concept and GUI are kept and the config.dat file from IDL can be imported into the python version.
The configuration is no saved as a set of YAML files in a configuration folder that can be shared between users with read/write access to this folder. Trying to save to the same fil should result in a warning (multi-user not yet fully tested). Saving will not in general be blocked by other users like in the IDL version.

Parameter sets in the IDL version cover all test parameters for all modalities. The parameter sets are now split into modalities. So when importing from config.dat the modality specific parameters are split into different parameter sets. Probably you can delete some of these from some of the modalities.
QuickTest output templates are now located within the parameter set as output settings. The QuickTest Output templates from IDL without any link to a parameterset will be ignored (regareded as not used for automation at least).

Rename templates are also categorized into modalities (but if you would like to keep all under the default CT that will work too). You may move the templates to other modalities. Find the <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/move_to.png?raw=true" height="30px" /> button in the templates toolbar (Settings – Rename patterns).

### Renaming DICOM files
The Rename DICOM dialog is quite similar, but with a bit more flexible layout to edit the rename templates and with more DICOM tags to choose from by default. To group files into subfolders the subfolder pattern is now used for more flexibility (used to be SeriesUID only in IDL version).

### DICOM header display
For any DICOM file (also files without images e.g. RDSR files) the DICOM header can be read and displayed (File – Read DICOM header). Also the DICOM header display under the image are now user configurable (Settings - DICOM tags - Special tag patterns - DICOM_display).

### DICOM test
Each modality now have a test called DICOM which extract values from the DICOM header like in the IDL version, but which tags to extract can now be set by the user and saved along with the parameter set.

### ROI test
Now available for all modalities, extracting mean and standard deviation from the ROIs.

### Calculations
**Finding center of profile **- an algorithm that is used for quite a few tests. This algorithm is now less prone to noise (finding the largest group of values above the given threshold).

**CT - MTF from circular disc**
•	Now using a circular ROI = better avoiding details from other structures within unimportant part of ROI.
•	Finding optimized center based on heavily smoothed image = better especially on noisy data with low contrast

**MTF from bead / point source **- Background ROI now rim rather than neighbour square with same size.

## Changes that might affect your established output

### CT - ring artifact
Some changes to type of filtering. Will cause some changes to the results. Please establish new values for constancy testing.

### NM – SNI
The SNI (Structured Noise Index) calculations turned out to be incorrect in the IDL version (discovered as more of the calculation process is visualized). Changes were made on how to estimate quantum noise for curvature corrected image (Siemens AutoQC images with point source close to detector). Still not happy with this for calibration images as known visual artifacts are not detected. I will work further on this.

### NM – scan speed
Default settings wider ROI and median filter replaced with gaussian filter.

### MR – PIU
Supplement table: Pixel indexes now from upper left, not lower right.

### QuickTest – filename
To include filename in the QuickTest output is no longer an option (as it was quite a bad idea from start).

### Reading PDF from vendor QC tests
**Siemens PET (dailyQC)**
Reports from VG60A had Time Alignment Residual (mm) and Time Alignment Fit x/y (mm) included. These parameters no longer exist in reports from VG80B.
ImageQC v3+ now ignores these parameters from old files and replaces these three values with number of blocks out of range, noise, efficiency and image planes out of range efficiency. All other parameters are kept in place.

## Currently missing
The dialog to calculate task based MTF/NPS is currently missing in the python version. There are plans to include this option in the python version too, but not yet decided how (probably included as a test together with the other tests – might be less automatic, but more flexible and less hidden).
