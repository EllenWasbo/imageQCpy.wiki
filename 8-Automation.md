<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
_[code in scripts/automation.py, ui/open_automation.py (dialog for running automation) and ui/settings_automation.py for automation settings]_

Constancy controls have a repetitive nature. The Automation-template option is created to facilitate an effective analysis to minimize time spent on repetitive tasks. [Watch this video on the imageQC youtube channel to get an impression on how automation can be used.](https://youtu.be/ZFQDnkMCVf4?si=sU6-b0LWRIwf2aaa)

* [Set up standardized test protocols at you labs](#set-up-test-protocols)
* [Set up autoforwarding to an image server (optional)](#set-up-autoforwarding-to-an-image-server-optional)
* [Importing new DICOM files from image pool](#import-incoming-dicom-files)
* [Creating automation templates for DICOM images](#automation-templates-for-dicom-images)
* [Creating automation templates for reading vendor report files](#automation-templates-for-vendor-report-files)
* [Running the templates](#running-the-templates)
* [Watching trends with dashboard](#watching-trends-with-dashboard)
* [Generate printable report](#generate-printable-report)

## Set up test protocols
For all our labs where we perform constancy testing we prefer a locally defined test protocol instead of a vendor specific test protocol (if not mandatory). The results from the vendor specific test protocol (if any) may be harder to auto-forward to a path and we are in general forced to collecting these files using a memory stick which is quite cumbersome if you have many labs. To our experience the locally defined test protocols in clinical mode also perform quicker and the technicians performing the tests in between patients are more familiar to the clinical mode/workflow.

For those labs where the constancy testing are performed weekly/monthly we prefer to have the test-patient popping up in the work-list from RIS as a reminder for the technicians to perform the test during the day. We have one test-patient defined and a study code for constancy testing. 

## Set up autoforwarding to an image server (optional)
With many labs it will save you a lot of time if all constancy control images are automatically forwarded to one pool of images. The manual alternative is to manually download/collect all images to one image pool. imageQC will still sort the images into folders for you.

How we did this in Stavanger:

We have a physics image server (type [Conquest DICOM server](https://ingenium.home.xs4all.nl/dicom.html)). All DICOM images for our constancy tests are sent to this image server which is set up to save these images based on DICOM header information (patient name in our case) to a specific path on that server. In the dicom.ini file we define

`ImportConverter0  = ifequal "%V0010,0010[0,11]","KONSTANSTEST"; {mkdir C:\conquestdicomserver\data\Konstanskontroller\%i\; save to C:\conquestdicomserver\data\Konstanskontroller\%i\%o.dcm;destroy;}`

We have also set up a batch script to auto-move from C: on this server to a network disk with our folder serving as our image pool of unsorted incoming images. The batch script (using [robocopy](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/robocopy)) is set to autorun using Windows Task Scheduler. 
* For labs using a test-patient in RIS, we use the Sectra PACS system and the constancy study code is used for auto-forwarding the images to our physics image server node.
* For other labs without RIS-connection or where the reminder is considered not needed we set up sending of the images directly to our physics image server node.
* For our Siemens gamma cameras with Auto QC we have tweeked the vendor specific protocol to send the images directly to our physics image server node. To read results from the savescreens try the predefined templates [(watch demo on youtube)](https://youtu.be/RGqG9ZPWPKs). Station name is not within the DICOM header of the savescreens so it is recommended to use specific test-patient id or name when running these tests if you have more than one camera. Also use the tag ImageComments to sort the different types of savescreens.
* For our Siemens PET CT we collect the PDF reports using a memory stick from the daily tests approximately monthly (autoforward is not possible) and copy these files manually into the input folder of the automation template in imageQC.

## Import incoming DICOM files
When having set up the protocols and gathered images in the image pool as described above, imageQC comes into play to rename and sort those incoming images into the correct input paths defined for each automation template. The path to your image pool (and other general configurable settings for automatic import of DICOM images) is defined in Settings - Automation - Import settings.

The steps performed during the import process:
* All files recognized as DICOM in the image pool will be renamed according to the naming template defined in the import settings. This makes it easier to handle the files later - knowing a bit of the content, not just a long cryptic name.
* If you have set up auto delete rules (in the import settings) the files matching these rules will be deleted (the log will tell what was deleted).
* If the station name found in the DICOM header match an automation template and the input path for that template is set, the file will be moved to the input path of that automation template.
 * You may also add DICOM criteria other than the station name to specify more (fx if you have different tests performed at different frequencies at the same lab you could specify the protocol name or other DICOM tags specific for the test).
 * If you have set a rule to ignore files older than a specific number of days, files older than this will be left (renamed) in the image pool (setting needed as we tended to have images sent more than once if a new study was not created for each test date).

Specific comments on settings in Stavanger:
* SR files and Patient Protocol files with no value for the image analysis comes automatically with the auto-forward process fra Sectra PACS. So we have set up a auto delete rule deleting all files with Modality=SR and ProtocolName='Patient Protocol' (Siemens CT). Also from Siemens Auto QC we have the Collimator install images of no value. So we add a auto delete rule with ProtocolName='Collimator Install')

## Automation templates for DICOM images

Automation templates can be defined
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/gears.png?raw=true" height="30px" /> from Settings - Automation
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/playGears.png?raw=true" height="30px" /> using [the Automation wizard](#the-automation-wizard)

### The automation wizard
The Automation wizard <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/playGears.png?raw=true" height="30px" /> can be found from the File menu or in upper left toolbar. The wizard will guide you through the process of creating an automation template using. It is recommended to aquire a test set of images for your standardized protocol for your lab, open these images in imageQC. Decide which tests to perform and which parameters to use. Then start the wizard with these settings (or start te wizard before all is ready to get the hints on what is missing). To edit the template later you should use <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/gears.png?raw=true" height="30px" />Settings - Automation - Templates DICOM.

![image](https://user-images.githubusercontent.com/16964680/233825108-bd1e27be-596c-4247-a608-959f98cdaf6e.png)

## Automation templates for vendor report files
Automation templates for vendor specific report files can be defined from Settings - Automation - Templates vendor files. Read more about available vendor type files [here](https://github.com/EllenWasbo/imageQCpy/wiki/6-Reading-vendor-QC-files).

## Running the templates
The automation templates can be run
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/play.png?raw=true" height="30px" /> [Run automation templates dialog](#run-automation-templates-dialog)
* [from codeline](#run-automation-from-codeline)
### Run automation templates dialog
When the templates are run the script will:
* look for new files in the input path
* if automation template for DICOM files:
 * sort the files based on date and study uid
 * sort the files for one date/study uid based on the sorting pattern for the template (if specified)
 * run the QuickTest template on the files
 * append the output to the output file as a row for each date/study uid (if the output path is defined)

To run the automation templates from GUI you find the <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/play.png?raw=true" height="30px" /> _Run automation templates_ button from the File menu or in upper left toolbar. A dialog will open and display all your defined automation templates (see screen shot below). You may run all or selected templates and you may select a template to run the automation template in the main window for specified files. The idea is if you have results to look more closely to you may run the test for these images having all the visualization tools of the main window to troubleshoot.
<img width="1200" src="https://user-images.githubusercontent.com/16964680/233825806-d14375f4-ea3d-488a-890d-eac82067fd63.png">

### Run automation from codeline
To fully automate imageQC you may run imageQC from codeline and set up a batch file to run on scheduled time intervals. This should also work with the .exe version (though not fully tested with real data yet as exe is a bit cumbersome in my hospital). To run imageQC automation from codeline you will add some arguments to the startup command. Arguments to add:
* `-h`: to get help about the options available
* `-i`: to import new files from the image pool. By default the age restriction is kept as saved in settings. Optionally use -n NDAYS to override the number of days. -1 to use no restriction. See examples below.
* `-a {all,dicom,vendor} [mod mod/temp]`: to run the automation templates.

Examples:
* `python -m imageQC.imageQC -i` will import all new files from image pool with age restriction saved in settings.
* `python -m imageQC.imageQC -a all` will run all automation templates (Same as Run all in the GUI version)
* `python -m imageQC.imageQC -i -ndays 30` will import images acquired 30 days ago or less.
* `python -m imageQC.imageQC -i ndays -1 -a all` will import all new files from image pool without age restrictions and run all automation templates, both DICOM based and from vendor files
* `python -m imageQC.imageQC -i -a dicom CT Xray\lab1` will import all new files from image pool with age restriction saved in settings and run all automation DICOM based templates of modality CT + the template named lab1 in modality Xray
* `python -m imageQC.imageQC -a vendor PET` will skip import of new files and run all vendor templates with modality PET

## Watching trends with dashboard
The results generated in the output txt-files can be viewed as trendlines. imageQC offer an option to watch these trendlines using python dashboards. The dashboard and the plot options are [configurable from Settings.](https://github.com/EllenWasbo/imageQCpy/wiki/5-Settings#automation).

## Generate printable report
Templates for customized printable reports can be found from File menu - Generate HTML report <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/report.png?raw=true" height="30px" /> (or from the icon on the top toolbar of the main window).


