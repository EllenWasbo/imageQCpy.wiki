<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

**imageQC_dash** is a Dash application, i.e. a web application with interactive data visualization. imageQC_dash can visualize results from constancy testing generated with automated analysis in imageQC. Details about this application can be found in the [GitHub Wiki for imageQC_dash](https://github.com/EllenWasbo/imageQC_dash/wiki).

Previously (until imageQCpy v3.2) the dash part was integrated / included in imageQC. From v3.2 it was continued as a standalone application to facilitate running the application on a server independent on running the full imageQC with its graphical userinterface. The application can be run locally on one computer or on a server available to many users. 

The example webpage below shows how the example dataset from [tests/data](https://github.com/EllenWasbo/imageQC_dash/tree/main/tests/data) displays when running imageQC_dash. The tests/data folder contain a config folder for imageQC and a results folder. You may run this example by defining the tests/data/config as the config folder for imageQC_dash using .env file. Read about this in chapter Getting started of the Wiki.

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/iQCdash_example.png" width="1200px"/>
