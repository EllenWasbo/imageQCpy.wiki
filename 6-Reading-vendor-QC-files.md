<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[code in scripts/read_vendor_QC_reports.py / gui in main window ui/ui_main_test_tabs_vendor.py]_

Some vendors offer specified QC tests where some report file are generated. These reports contain information that could be extracted to follow trends. 
Select "Read vendor file" next to the modality selector (top right corner of main window) .

For reading PDF reports the python package pdfplumber is used to find text.

These are the current vendor specific files that imageQC can read:

* CT
    - [Siemens CT Constancy and Daily QC reports (pdf)](#siemens-ct-reports)
    - QC report from Planmeca CBCT (html)
* Xray
    - GE Xray QAP test (txt)
* Mammo
    - [GE mammography QAP tests (txt)](#ge-mammography-qap-tests)
* NM
    - Reading and analysing energy spectrum curves exported from Siemens gamma camera to get energy resolution (not quite a vendor QC file, but this was regarded the best spot for this analysis).
* PET
    - Siemens PET-CT Daily QC (pdf) + specific for Vision (adding a few more parameters)
    - Siemens QualityGuard Report (pdf)
    - Siemens PET-MR Daily QC (xml)
* MR
    - [Philips MR ACR test (pdf)](#philips-mr-acr-test)

You may create automation templates to routinely extract data from repeated tests and append results to txt-files. Extracting such parameters is useful for studying trend lines. Use may use [imageQC_dash](https://github.com/EllenWasbo/imageQC_dash/wiki) to automatically plot these trend lines or, if you prefer, use other softwares (e.g. Excel) to read these txt-files.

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

## GE mammography QAP tests
For mammography units from GE, constancy tests are called QAP (Quality Assurance Procedures). There are multiple tests to perform and for each test a result file (txt file) is generated. These files can be exported as a collection of all result files generated since the equipment was new.
Single files can be opened in the main window selecting Mammo as modality and selecting "Read vendor file" (to the right of modality selection tool). Load one or more txt files from the same type of test.
ImageQC have the option to bulk read all exported files using automation templates to be able to display the results as trend lines. The automation templates can and should be auto-generated. The instructions to setup this can be found from the info-button in Settings - Automation - Templates vendor files, selecting Mammo as modality. Then the button "Auto generate Mammo QAP templates..." will appear together with the info-button. To run these templates, use the "Run automation templates" button to open the automation dialog. When a new file-export has been performed, one may import the new files (ignoring old files) using the "Import GE QAP files" button in the automation dialog. This button is activated when one of the automation templates for this test is selected.
