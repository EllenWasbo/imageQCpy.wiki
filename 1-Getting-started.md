<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

* [Release notes](#release-notes)
* [Download and run as exe](#run-imageqc-as-exe)
* [Download and run as python code](#run-imageqc-as-python)
  * [Create and activate a virtual environment](#create-and-activate-a-virtual-environment)
  * [Install imageQC and related packages in the virtual environment](#install-imageqc-and-related-packages-in-the-virtual-environment)
  * [Run ImageQC](#run-imageqc)

## Release notes

Changes to imageQCpy is logged in this document of [Commit messages](https://github.com/EllenWasbo/imageQCpy/blob/main/commit_messages.md).

## Run imageQC as .exe

It is recommended to run the Python version to better report errors, but if that is not an option or too unfamiliar to you, please feel free to use the exe version. The exe version will not be updated as frequently as the Python version so that would be another drawback to consider.
Download [last exe version = v3.2.11](https://www.dropbox.com/scl/fi/czahrmby2gkuekkcnrdeh/imageQC.zip?rlkey=0tof4iuk66a0muxpooi8wzs1k&st=387vfij9&dl=0), unzip and run imageQC.exe from the imageQC folder.

## Run imageQC as python
From [Code](https://github.com/EllenWasbo/imageQCpy) press the Code button and find the link to download the zip in the dropdown menu (or clone the repository if you are familiar with that).

imageQC require python version 3.11-3.13.

NB - I have experienced a slow startup of imageQC if the files are started from a network disc. Try copying the imageQCpy-main folder locally and run the program from there. The configuration settings may still be on a shared network disc.
To reduce the size of the folder you could delete the imageQCpy-main/tests folder with test images (which is ~50MB of the total of ~55MB).

### Create and activate a virtual environment
If using a Python (3.11-3.13) installation with **command window** (cmd.exe or similar):
* Navigate by cd to the folder where your have the downloaded imageQC-files.
* Create a virtual environment in this folder: ```python -m venv viQC```
* Activate the virtual environment with
  * Windows: ```viQC\Scripts\activate.bat```
  * macOS/Linux: ```source viQC/bin/activate```
* Navigate by cd to the folder above folder src (in the imageQC-folder)

If running Python via **Visual Studio Code** (with admin rights to create virtual environment):
* File - Open Folder ... and select the folder above the folder called "src"
* Ctrl + Shift + P and write "python crea" to find "Python: Create environment...". If missing you may hav to install Python extensions.
* Select Venv
* Select a compatible Python version (3.11-3.13) and OK. This will create a folder called .venv in your selected folder holding your virtual environment.
* `.venv\Scripts\activate` to activate the virtual environment

If using **PyCharm**: Start a project to activate a virtual environment.

If using **Anaconda** start the cmd.exe Prompt:
```bash
conda create --name viQC
conda activate viQC
cd <to the folder above folder src>
```
 
### Install imageQC and related packages in the virtual environment
Make sure that your virtual environment as active and the current path the folder above the src folder.
```bash
pip install -e .
```
### Run imageQC
Make sure that your virtual environment is active (by navigating to where you created your environment and using the same method of activating this environment as described above).
```bash
python -m imageQC.imageQC
```

### Update to newer versions
If no new packages is required for the new version simply replace the files in the folder (leave the .venv folder if using VS code).