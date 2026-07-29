<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

With RDSR DICOM files the DCM test is available as for all modalities. This can be used to read general defined tags in the DICOM header. The irradiation event details is within a nested sequence (Content Sequence). Use the "Extract event details" test to read all or spesific details.

If no spesific details are set, all available details will be listed per loaded file. 

Use the <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/add.png" height="30px" />-button to be able to select from the available attributes (Code Meanings) for the events in the currently selected file. The format (number of characters or decimals) may also be specified for each attribute via the <img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/format.png" height="30px" />-button.

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_8_Eve_specify.png" width="750" />


The result table will then show the Code Meaning, the unit and the value for each event in the file.

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/4_8_results.png" width="750" />

