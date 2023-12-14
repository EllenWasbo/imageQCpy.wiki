<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[code in scripts/read_vendor_QC_reports.py / gui in main window ui/ui_main_test_tabs_vendor.py]_

Some vendors offer specified QC tests where some report file are generated. These reports contain information that could be extracted to follow trends. 
Select "Read vendor file" next to the modality selector (top right corner of main window) and/or create automation templates to extract and append results to txt files. Extracting such parameters is useful for studying trend lines. Use the dashboard <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/globe.png?raw=true" height="30px" /> option in imageQC to plot the trend lines or, if you prefer, use other softwares (e.g. Excel) to read these txt-files.

For reading PDF reports the python package pdfplumber is used to find text.

These are the current vendor specific files that imageQC can read:

* [Siemens CT Constancy and Daily QC reports (pdf)](#siemens-ct-reports)
* Siemens PET-CT Daily QC (pdf) + Siemens PET-MR Daily QC (xml)
* Reading and analysing energy spectrum curves exported from Siemens gamma camera to get energy resolution (not quite a vendor QC file, but this was regarded the best spot for this analysis).
* [Philips MR ACR test (pdf)](#philips-mr-acr-test)

Not fully tested yet / coming soonish:
* GE Xray QAP test (txt)

Planned for:
* GE mammography (txt)


## Siemens CT reports
These parameters are read from the reports:
* homogeneity
* HU in water
* noise
* slice thickness
* MTF

Tested on English and Norwegian files - please tell to include other languages - example files are needed. Reports from these CT models and software combinations are tested:
* DefinitionAS/Edge/Flash with VA48A
* Drive/Force with VB20A
* Intevo (see details below)

For Intevo, unlike the “standard” CTs, tests at different kVs and collimations are performed. In general imageQC will extract the results for 130 kV and full collimation. (Noise – two last tests, Homogeneity – test 3 and 6, MTF – 3 first tests).

The older Symbia has not been included due to time to end of life for this older machine. The IDL version can read these files.

## Philips MR ACR test (pdf)
The test is meant for the weekly reports, but may also read the same results from other types of reports if similar structured text. 
These parameters are read from the reports: date, test type (weekly or other), table position, center frequency, transmit gain, phantom size (geometric accuracy for Slice 5, top-bottom/left-right/Diag-UL/Diag-UR), high contrast horizontally/vertically 1mm and 0.9mm, low contrast # resolved for the slices.
