<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

Constancy controls have a repetitive nature. The Automation-template option is created to facilitate an effective analysis to minimize time spent on repetitive tasks.

* [Set up standardized test protocols at you labs](#set-up-standardized-test-protocols-at-you-labs)
* [Importing new DICOM files from image pool](#import-incoming-dicom-files)
* [Creating automation templates for DICOM images](#creating-automation-templates-for-dicom-images)
* Creating automation templates for reading vendor report files
* [Running the templates](#running-the-templates)

## Set up standardized test protocols at you labs
For all our labs where we perform constancy testing we prefer a locally defined test protocol instead of a vendor specific test protocol (if not mandatory). The results from the vendor specific test protocol may be harder to auto-forward to a path and we are in general forced to collecting these files using a memory stick which is quite cumbersome if you have many labs. To our experience the locally defined test protocols in clinical mode also perform quicker and the technicians performing the tests in between patients are more familiar to the clinical mode/workflow.

How we did this in Stavanger:
We have a physics image server (type [Conquest DICOM server](https://ingenium.home.xs4all.nl/dicom.html)). All DICOM images for our constancy tests are sent to this image server which is set up to save these images based on DICOM header information (patient name in our case) to a specific path on that server. In the dicom.ini file we define
`ImportConverter0  = ifequal "%V0010,0010[0,11]","KONSTANSTEST"; {mkdir C:\conquestdicomserver\data\Konstanskontroller\%i\; save to C:\conquestdicomserver\data\Konstanskontroller\%i\%o.dcm;destroy;}`
We have also set up a batch script to auto-move from C: on this server to a network disk with our folder serving as our image pool of unsorted incoming images. The batch script (using [robocopy](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/robocopy)) is set to autorun using Windows Task Scheduler. 
* For those labs where the constancy testing are performed weekly/monthly we prefer to have the test-patient poping up in the work-list from RIS as a reminder for the technicians to perform the test during the day. We have one test-patient defined and a study code for constancy testing. We use the Sectra PACS system and this study code is used for auto-forwarding the images to our physics image server node.
* For other labs without RIS-connection or where the reminder is considered not needed we set up sending of the images directly to our physics image server node.
* For our Siemens gamma cameras with Auto QC we have tweeked the vendor specific protocol to send the images directly to our physics image server node.
* For our Siemens PET CT we collect the PDF reports using a memory stick from the daily tests approximately monthly and copy these files manually into the input folder of the automation template in imageQC.


## Import incoming DICOM files
To fully use the automation options of imageQC you should set up a service to have all your constancy images being sent to the same folder (the pool of incoming images). Read more about how we have done this at our hospital at the end of this chapter.

How we did this in Stavanger:
We have a Conquest DICOM server recieving the images from PACS and directly from 

## Creating automation templates for DICOM images

Automation templates can be defined
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/gears.png?raw=true" height="30px" /> from Settings - Automation
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/playGears.png?raw=true" height="30px" /> using [the Automation wizard](#the-automation-wizard)

### The automation wizard
The Automation wizard <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/playGears.png?raw=true" height="30px" /> can be found from the File menu or in upper left toolbar. The wizard will guide you through how to create an automation template for DICOM image based tests. To edit the template later you should use <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/gears.png?raw=true" height="30px" />Settings - Automation - Templates DICOM.

![image](https://user-images.githubusercontent.com/16964680/233825108-bd1e27be-596c-4247-a608-959f98cdaf6e.png)

## Running the templates
The automation templates can be run
* <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/play.png?raw=true" height="30px" /> [Run automation templates dialog](#run-automation-templates-dialog)
* from codeline (not fully implemented/tested yet)
### Run automation templates dialog
To run the automation templates from GUI you find the <img src="https://github.com/EllenWasbo/imageQCpy/blob/main/src/imageQC/icons/play.png?raw=true" height="30px" /> _Run automation templates_ button from the File menu or in upper left toolbar. A dialog will open and display all your defined automation templates (see screen shot below).
![image](https://user-images.githubusercontent.com/16964680/233825806-d14375f4-ea3d-488a-890d-eac82067fd63.png)

