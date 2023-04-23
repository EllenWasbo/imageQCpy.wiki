<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[code in scripts/read_vendor_QC_reports.py / gui in main window ui/ui_main_test_tabs_vendor.py]_

Some vendors offer specified QC tests where some report file are generated. These reports contain information that could be extracted to follow trends. 
Select "Read vendor file" next to the modality selector (top right corner of main window) and/or create automation templates to extract and append results to txt files that could be used to visualize trends (that visualization is not included in imageQC yet, use Excel or Power BI or.. whatever you like).

These are the current vendor specific files that imageQC can read:

* Siemens CT Constancy and Daily QC reports (pdf)
* Siemens PET-CT Daily QC (pdf)
* Reading and analysing energy spectrum curves exported from Siemens gamma camera to get energy resolution (not quite a vendor QC file, but this was regarded the best spot for this analysis).

Not fully tested yet / coming soonish:
* Siemens PET-MR Daily QC (xml)
* GE Xray QAP test (txt)

Planned for:
* GE mammography (txt)
* Philips MR ACR test (pdf)


