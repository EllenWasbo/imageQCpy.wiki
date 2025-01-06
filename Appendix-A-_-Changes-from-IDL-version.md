<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

Most of the user interface and functionalities are kept conceptually, but modernized with the options that Python give. Many new functionalities have been added and continue to be added.

[Configuration](#configuration)
[Changes that might affect your established output](#changes-that-might-affect-your-established-output)
* [CT - ring artifact](#ct---ring-artifact)
* [NM – SNI](#nm--sni)
* [NM – scan speed](#nm--scan-speed)
* [MR – PIU](#mr--piu)
* [QuickTest – filename](#quicktest--filename)
* [Reading PDF from vendor QC tests](#reading-pdf-from-vendor-qc-tests)

[Currently missing](#currently-missing)

## Configuration
The config.dat file from IDL can be imported into the python version.
The configuration is now saved as a set of YAML files in a configuration folder that can be shared between users with read/write access to this folder. Importing the config.dat file will convert this to the corresponding YAML files.

Parameter sets in the IDL version cover all test parameters for all modalities. The parameter sets are now split into modalities. So when importing from config.dat the modality specific parameters are split into different parameter sets. Probably you can delete some of these from some of the modalities.
QuickTest output templates are now located within the parameter set as output settings. The QuickTest Output templates from IDL without any link to a parameterset will be ignored (regareded as not used for automation at least).

Rename templates are also categorized into modalities (but if you would like to keep all under the default CT that will work too). You may move the templates to other modalities. Find the <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/move_to.png?raw=true" height="30px" /> button in the templates toolbar (Settings – Rename patterns).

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
